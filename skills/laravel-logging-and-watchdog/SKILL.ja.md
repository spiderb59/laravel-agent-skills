---
name: laravel-logging-and-watchdog
description: >-
  コンテナファーストな Laravel ロギングと外部死活監視（ウォッチドッグ）を強制する。
  Docker 向け stderr ログ出力、HTTP・キュー・スケジューラ共通の単一ストリーム、意味の
  あるログレベルと構造化コンテキスト、ログへの機密情報や PII 非出力、単一箇所での例外
  ログ記録、さらに状態遷移時のみアラートを発火する 3 層ウォッチドッグ（HEALTHCHECK 接続
  ヘルスエンドポイント、スケジューラのデッドマンズスイッチ Ping、キューハートビート）を
  扱う。ログ設定、ログレベル、ヘルスチェック、死活監視、スケジューラやキューワーカーの
  停止検知時に使用する。LOG_CHANNEL、stderr ログ、Log::withContext、Docker logs、/up
  ヘルスエンドポイント、HEALTHCHECK、デッドマンズスイッチ、キューハートビート時に発動する。
---

# ロギングとウォッチドッグ

ログはプラットフォームが収集するイベントストリームである。システムは自身の死を報告できないため、死活（Liveness）は監視対象プロセスの外側にある仕組みへ証明しなければならない。

## ロギング

### 1. コンテナは stderr へログを出力する
- **ルール**: Docker 等のコンテナ基盤では `LOG_CHANNEL=stderr`（`php://stderr` への Monolog `StreamHandler`）を設定する。アプリはコンテナ内でログファイルの書き込み・ローテーション・管理を一切行わない。ファイルチャネル（`single`、`daily`）はローカル開発専用である。
- **理由**: コンテナ内のログファイルは再起動で消失し書き込み可能レイヤーを圧迫する一方、stderr は追加設定なしでプラットフォーム側に収集されるため。

```php
// config/logging.php (channel excerpt)
'stderr' => [
    'driver' => 'monolog',
    'level' => env('LOG_LEVEL', 'info'),
    'handler' => Monolog\Handler\StreamHandler::class,
    'handler_with' => ['stream' => 'php://stderr'],
    'formatter' => env('LOG_STDERR_FORMATTER'),
    'processors' => [Monolog\Processor\PsrLogMessageProcessor::class],
],
```

### 2. システム全体で 1 本のストリームを使う
- **ルール**: HTTP ワーカー、キューワーカー、スケジューラがすべて同じチャネル設定を使い、1 回の `docker logs` でシステム全体のイベントが時系列で並ぶようにする。複数出力先が必要な場合は環境関心事ごとに `stack` チャネルを定義する。
- **理由**: 失敗した注文を 3 つの別々のログファイルから追うには、障害対応中に手動でタイムスタンプを突き合わせる羽目になるため。

### 3. 構造化コンテキストと意味のあるログレベル
- **ルール**: ログイベントには散文ではなく識別子と状態（`order_id`、ジョブ名、状態遷移）を持たせる。リクエストやジョブ全体で共有する値は `Log::withContext([...])` を使い、イベント固有データはコンテキスト配列へ渡す。ログ集約基盤が読む場合は JSON フォーマッタへ切り替える。ログレベルは意味を持って使い分ける:
  - `error`: 人間が対応する必要がある可能性がある事象。
  - `warning`: 劣化したが処理・回復できた事象。
  - `info`: ライフサイクルの状態遷移のみ。
  - ホットパスに `debug` や `info` のノイズを入れない。
- **理由**: 自然文のログ行は注文 ID でフィルタできず、処理済み条件で埋め尽くされた `error` レベルは全員に無視されるようになるため。

```php
Log::withContext(['order_id' => $order->id]);

Log::info('Order status changed.', [
    'from' => $previous->value,
    'to' => $order->status->value,
]);
```

### 4. シークレットや PII をログに出さず、例外は 1 度だけ記録する
- **ルール**: トークン、API キー、`Authorization` や `Cookie` ヘッダ、リクエストペイロード全体、個人情報を決してログに出力せず呼び出し元でマスキングする。例外はそれをハンドリングする境界で **1 度だけ**記録し、通過するすべての層で重複ログを出さない。
- **理由**: ログは集約基盤へコピーされシークレット更新後も長く保持されるため、また 1 つの失敗を 5 層でログ出力すると 5 件の別インシデントに見えるため。

## ウォッチドッグ

### 5. 外部から Liveness を証明する
異なる障害モードに答える 3 つの層を構築する。

1. **ヘルスエンドポイント**: Laravel の `/up`、または DB・キャッシュ・キュー疎通を検証するカスタムチェックを用意し、コンテナの `HEALTHCHECK` およびプラットフォームの再起動ポリシーへ接続する。
2. **デッドマンズスイッチ**: スケジューラが重要な実行ごとに外部監視へ Ping を送る（`pingOnSuccess`、`laravel-scheduling` を参照）。Ping が途絶えれば外部監視がアラートを上げる。アプリ自身の沈黙をアプリが通知することはできない。
3. **キューハートビート**: 小さなスケジュール済みジョブがキャッシュへタイムスタンプを書き込み、そのスタンプが古くなったらヘルスチェックを失敗させることで、ワーカーが実際にジョブを消費していることを証明する。

```php
<?php

declare(strict_types=1);

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Support\Facades\Cache;

final class StampQueueHeartbeatJob implements ShouldQueue
{
    use Queueable;

    public function handle(): void
    {
        Cache::put('watchdog:queue-heartbeat', now()->getTimestamp(), now()->addHour());
    }
}
```

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Health;

use Illuminate\Http\JsonResponse;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;

final class ReadinessController
{
    private const int MAX_HEARTBEAT_AGE_SECONDS = 180;

    public function __invoke(): JsonResponse
    {
        $stamp = Cache::get('watchdog:queue-heartbeat');
        $queueFresh = is_int($stamp) && (now()->getTimestamp() - $stamp) <= self::MAX_HEARTBEAT_AGE_SECONDS;

        try {
            DB::connection()->getPdo();
            $databaseUp = true;
        } catch (\Throwable) {
            $databaseUp = false;
        }

        $healthy = $databaseUp && $queueFresh;

        return response()->json(
            ['database' => $databaseUp, 'queue' => $queueFresh],
            $healthy ? 200 : 503,
        );
    }
}
```

### 6. 生の件数ではなく「鮮度」と「状態遷移」を監視する
- **ルール**: ウォッチドッグは「直近いつ成功したか（鮮度）」を計測し、状態変化時（生存→死亡、死亡→生存）にのみアラートを発火する。失敗プローブのたびに通知してはならない。キュー長などの生の件数はアラーム発火条件ではなく参考コンテキストとする。
- **理由**: 失敗チェックごとにページャーを鳴らすと 1 回の障害で何十通ものアラートが飛び、キュー長しきい値による監視は健全なバースト時に誤報を出しつつワーカー停止を見逃すため。

## アンチパターン

```php
// BAD: file log in a container, prose message, secret in context, logged at every layer.
Log::channel('single')->error("Payment failed for user {$user->email}: ".$e->getMessage(), [
    'headers' => request()->headers->all(),
    'api_key' => config('services.gateway.secret'),
]);
throw $e;
```

- ファイルはコンテナとともに消え、メールアドレスは PII であり、コンテキストが `Authorization` ヘッダとゲートウェイシークレットを漏洩している。
- ログ出力後にそのまま再送出（`throw $e;`）しているため、外側の例外ハンドラも同じ失敗を二重にログ記録してしまう。

## 検証チェックリスト

- [ ] コンテナ環境で `LOG_CHANNEL=stderr` が設定され、コンテナ内にログファイルが書き込まれていない。
- [ ] HTTP、キューワーカー、スケジューラの各プロセスが同じストリームへ出力している。
- [ ] ログイベントが適切なレベルで `Log::withContext` またはコンテキスト配列により ID と状態を保持している。
- [ ] シークレット、トークン、リクエストペイロード全体、PII がログ呼び出しに含まれず、例外が 1 箇所でのみ記録されている。
- [ ] ヘルスエンドポイントがコンテナの `HEALTHCHECK` と再起動ポリシーに接続されている。
- [ ] 重要なスケジュール済みコマンドが外部デッドマンズスイッチ監視へ Ping を送っている。
- [ ] キューハートビートのスタンプ鮮度が検証され、アラートが状態変化時にのみ発火している。
