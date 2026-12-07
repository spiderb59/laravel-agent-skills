---
name: laravel-scheduling
description: >-
  Laravel における信頼性の高いタスクスケジューリングを強制する。コードベースでの
  スケジュール定義（routes/console.php）、1 エントリにつき 1 つの単一責務 Artisan
  コマンド、onOneServer() と withoutOverlapping() によるクラスタ安全性、
  runInBackground()、明示的タイムゾーン、エントリごとの死活監視 Ping と失敗フック、
  単一 cron 行または監視下での schedule:work、および運用者の情報源としての
  schedule:list を扱う。定期処理やスケジュールタスクの追加・レビュー・デバッグ時に
  使用する。Schedule::command、routes/console.php、cron ジョブ、schedule:run、
  schedule:work、schedule:list、定期実行、重複実行防止時に発動する。
---

# タスクスケジューリング

スケジュールはコードである。定期処理がリポジトリに定義され、PR でレビューされ、`php artisan schedule:list` に表示されていなければ、それは存在しないのと同じである。

## 基本ルール

### 1. スケジュールをコードとして定義する
- **ルール**: すべての定期タスクを `routes/console.php`（旧バージョンでは Console Kernel）に登録する。サーバー個別のシステム cron、ホスティング管理画面の cron 設定、手動実行に頼ってはならない。
- **理由**: 1 台のサーバー上にしか存在しない cron 設定は再デプロイで消滅し、レビューもできず、ステージングと本番の間で静かに食い違うため。

### 2. 1 エントリ = 1 つの単一責務 Artisan コマンド
- **ルール**: スケジュールエントリは 1 つのことだけを行う 1 つの Artisan コマンドを呼び出す。コマンドがテスト可能な単位であり、スケジュール行は設定である。数秒以上かかりうる処理はコマンドからキュージョブへディスパッチする（`laravel-queues-and-jobs` を参照）。
- **理由**: クロージャや複数ステップをインライン記述したスケジュールブロックは、障害対応時の手動再実行や単体テストができないため。

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Jobs\ExpireStaleReservationsJob;
use Illuminate\Console\Command;

final class ExpireStaleReservationsCommand extends Command
{
    protected $signature = 'reservations:expire-stale';

    protected $description = 'Queue the job that releases reservations unpaid after their hold window.';

    public function handle(): int
    {
        ExpireStaleReservationsJob::dispatch();

        $this->info('Queued stale reservation expiry.');

        return self::SUCCESS;
    }
}
```

### 3. クラスタ実行エントリを安全にする
- **ルール**: 1 ティックにつき厳密に 1 回だけ実行すべき処理には `->onOneServer()`（Redis 等の共有キャッシュドライバが必要）と、クラッシュした実行がロックを永久に握り続けないよう明示的な有効期限付きの `->withoutOverlapping($expiresAfterMinutes)` を付与する。残りのスケジュールを遅延させてはならないエントリには `->runInBackground()` を使用する。
- **理由**: アプリレプリカが 3 台あり `onOneServer()` がなければ毎ティック 3 回実行され、重複防止に有効期限がなければプロセス強制終了の 1 回で誰かが手動でキャッシュロックを消すまでタスクが永久に停止するため。

### 4. タイムゾーンを明示的に設定する
- **ルール**: 時刻指定エントリには `->timezone('Asia/Tokyo')`（意図する業務タイムゾーン）を宣言する。サーバーのローカル時刻や `app.timezone` がたまたま一致していることに依存してはならない。
- **理由**: インフラのリージョン移動やコンテナイメージのデフォルトタイムゾーン変更時に、`dailyAt('09:00')` の実行時刻が数時間ずれるため。

### 5. すべての本番エントリが自身の死活を報告する
- **ルール**: 重要なエントリには外部デッドマンズスイッチ監視への `->pingBefore()` / `->pingOnSuccess()`（または `->thenPing()`）を付与し、失敗時に人間へ通知する `->onFailure()` を設定する。監視レイヤーの全体像は `laravel-logging-and-watchdog` を参照。
- **理由**: 停止したスケジューラはエラーログを一切出さない。Ping の到着を待ち受ける外部監視だけが「沈黙」を検知できるため。

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Schedule;

Schedule::command('reservations:expire-stale')
    ->everyFiveMinutes()
    ->onOneServer()
    ->withoutOverlapping(10)
    ->runInBackground()
    ->pingOnSuccess((string) config('services.monitoring.reservations_ping_url'))
    ->onFailure(static function (): void {
        Log::error('Scheduled command failed.', ['command' => 'reservations:expire-stale']);
    });

Schedule::command('reports:send-daily-digest')
    ->dailyAt('09:00')
    ->timezone('Asia/Tokyo')
    ->onOneServer()
    ->withoutOverlapping(30);
```

### 6. 本番環境ではスケジューラを厳密に 1 つの方法でのみ起動する
- **ルール**: 単一の cron 行 `* * * * * cd /path/to/app && php artisan schedule:run >> /dev/null 2>&1` を使うか、監視された常駐プロセス（再起動ポリシー付きの専用コンテナ）として `php artisan schedule:work` を実行する。タスクごとのシステム cron は決して追加しない。
- **理由**: 2 つの仕組みを併用するとエントリが二重実行され、監視なしの `schedule:work` は最初の致命的エラーで静かに死亡するため。

## 運用ランブック

- `php artisan schedule:list` は登録済みのすべてのエントリと次回実行予定時刻を表示する。これが信頼できる唯一の情報源であり、毎デプロイ後に期待値と照合する。
- `php artisan schedule:test` は障害調査時に任意のエントリをオンデマンド実行できる。
- スケジューラを疑う前に単体コマンドを手動実行（`php artisan reservations:expire-stale`）して切り分ける。
- エントリの発火が止まった場合は、スケジューラプロセス／cron の生存、`onOneServer()` が依存するキャッシュストアの疎通、期限切れになっていない残留 `withoutOverlapping` ロックの有無を順に確認する。

## アンチパターン

```php
// BAD: inline closure, no overlap protection, no timezone, no health signal.
Schedule::call(function (): void {
    foreach (Reservation::all() as $reservation) {
        if ($reservation->expires_at->isPast()) {
            $reservation->delete();
        }
    }
})->dailyAt('02:00');
```

- ループがテーブル全行をメモリへ読み込み、スケジューラプロセス内で実行され、名前を指定してテストや手動実行もできない。
- 3 レプリカ構成では 3 回実行され、長時間実行で次回と重複し、停止しても一切アラートが鳴らない。

## 検証チェックリスト

- [ ] すべての定期タスクが `routes/console.php` に定義され、`php artisan schedule:list` に表示されている。
- [ ] 各エントリが 1 つの単一責務 Artisan コマンドを呼び出し、重い処理はキュージョブへディスパッチされている。
- [ ] 1 回のみ実行すべきエントリに `onOneServer()` と明示的期限付きの `withoutOverlapping()` が設定されている。
- [ ] 時刻指定エントリに `->timezone(...)` が明示されている。
- [ ] 重要エントリが外部監視へ Ping を送り、`onFailure` フックを定義している。
- [ ] 本番環境が単一の `schedule:run` cron 行または単一の監視付き `schedule:work` プロセスのみを実行している。
