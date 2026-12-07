---
name: laravel-queues-and-jobs
description: >-
  Laravel における信頼性の高いキュージョブと定期処理を強制する。コミット後にディスパッチ
  される冪等な ShouldQueue ジョブ、リクエストやロケール状態を含まないスカラー/DTO ペイ
  ロード、ShouldBeUnique ロック、明示的なバックオフと failed() 診断、Bus::batch() ファン
  アウト、コード管理の Scheduler コマンド、状態遷移時のみの外部通知、および安価な HEAD
  事前チェックを扱う。キュージョブ、バッチ、Listener、定期実行 Artisan コマンドの記述時に
  使用する。ShouldQueue、バックグラウンドジョブ、キューリトライ、Bus::batch、Laravel
  Scheduler、ヘルスチェック・ポーリングジョブ時に発動する。
---

# キュージョブ・バッチ・定期実行ジョブ

すべてのキュージョブは HTTP セッションも操作ユーザーのロケールも持たない独立したワーカープロセスで、起動時点では古いデータになりうる状態で**最低 2 回**実行されるものと想定して設計する。

## 基本ルール

### 1. `ShouldQueue` と `ShouldDispatchAfterCommit` を実装する
- **ルール**: 非同期ジョブは `ShouldQueue` を実装し、DB 書き込みに伴ってディスパッチされるジョブには `ShouldDispatchAfterCommit` も実装する。
- **理由**: 高速な Redis/Horizon ワーカーは呼び出し元 HTTP リクエストの `DB::transaction()` がコミットされる数ミリ秒*前*にジョブを拾うことが多く、`ModelNotFoundException` でクラッシュしたり後にロールバックされる状態を処理してしまったりするため。

### 2. ジョブは冪等でなければならない
- **ルール**: タイムアウト、リトライ、デプロイ再起動後にまったく同じペイロードが再実行されても安全なノーオペレーションになるようすべての副作用を保護する（`lockForUpdate()` 下で現在のモデル状態を確認する、一意な処理済みレコードを確認する、下流へ決定的な `Idempotency-Key` ヘッダを渡す）。
- **理由**: キューブローカーが保証するのは少なくとも 1 回の配信（at-least-once）であり、厳密に 1 回の実行ではないため。

### 3. スカラー ID とプレーンデータのみをシリアライズし、リクエスト・ロケール状態に依存しない
- **ルール**: ジョブコンストラクタには整数/UUID 主キーと小さなプリミティブ値、または `readonly` DTO のみを渡す。`Request`、巨大な Eloquent `Collection` グラフ、Service を保持したクロージャを**決して**渡さず、暗黙の `Auth::user()` や `app()->getLocale()` にも依存しない。`handle()` 内で最新のモデルを再取得し、対象行が削除済みであれば静かに終了し、出力整形時は明示的にロケールを設定する。
- **理由**: ロード済み Eloquent モデルをシリアライズすると Redis ペイロードが肥大化し、数分前の古いカラム値を凍結してしまう（あるいはリレーション変更時に `SerializesModels` がクラッシュする）ため。

```php
<?php

declare(strict_types=1);

namespace App\Jobs;

use App\Enums\ExportStatus;
use App\Models\ReportExport;
use App\Services\Reports\CsvExportGenerator;
use Illuminate\Contracts\Queue\ShouldBeUnique;
use Illuminate\Contracts\Queue\ShouldDispatchAfterCommit;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;
use Throwable;

final class GenerateReportExportJob implements ShouldBeUnique, ShouldDispatchAfterCommit, ShouldQueue
{
    use Queueable;

    public int $tries = 3;

    public int $maxExceptions = 2;

    public int $timeout = 120;

    public int $uniqueFor = 600;

    /**
     * @var list<int>
     */
    public array $backoff = [15, 60, 300];

    public function __construct(
        public readonly int $reportExportId,
    ) {}

    public function uniqueId(): string
    {
        return "report-export-{$this->reportExportId}";
    }

    public function handle(CsvExportGenerator $generator): void
    {
        $export = ReportExport::query()->find($this->reportExportId);
        if ($export === null || $export->status === ExportStatus::Completed) {
            return;
        }

        $path = $generator->generate($export);

        DB::transaction(function () use ($export, $path): void {
            $locked = ReportExport::query()->lockForUpdate()->find($export->id);
            if ($locked === null || $locked->status === ExportStatus::Completed) {
                return;
            }

            $locked->update([
                'status' => ExportStatus::Completed,
                'storage_path' => $path,
                'completed_at' => now(),
            ]);
        });
    }

    public function failed(?Throwable $exception): void
    {
        ReportExport::query()
            ->whereKey($this->reportExportId)
            ->where('status', '!=', ExportStatus::Completed)
            ->update(['status' => ExportStatus::Failed]);

        Log::error('Report export job exhausted retries.', [
            'report_export_id' => $this->reportExportId,
            'error' => $exception?->getMessage(),
        ]);
    }
}
```

### 4. ユニークロック・段階的バックオフ・実行可能な `failed()` ハンドラ
- **ルール**:
  - 重複エンキューの統合には期限付き（`$uniqueFor`）の `ShouldBeUnique` を、テナント・エンティティ単位の逐次実行が必要な場合は `WithoutOverlapping($key)` ミドルウェアを使用する。
  - 明示的な `$tries`、`$timeout`、`$backoff`（段階的配列 `[15, 60, 300]`）、およびドメインレコードを失敗状態へ更新してエンティティ識別子をログに記録する `failed(?Throwable $exception): void` フックを定義する。
- **理由**: デフォルトの `0` 秒リトライは劣化した下流 API を即座に叩き潰し、`failed()` フックの欠如は UI スピナーを永遠に `"Processing..."` のまま固まらせるため。

### 5. ファンアウト処理には `Bus::batch()` を使用する
- **ルール**: 大量レコードの一括処理は、ワーカーの `$timeout` を超過する巨大な単一ジョブ内で 50,000 件をループするのではなく、チャンク分割した `Bus::batch()` ジョブとしてディスパッチする。
- **理由**: バッチ化により並列ワーカーへ負荷を分散し、個別アイテムの失敗を隔離し、進捗率（`$batch->progress()`）を可視化できるため。

### 6. コード管理 Scheduler・状態遷移時のみのアラート・安価な事前チェック
- **ルール**:
  - すべての定期処理は専用 Artisan コマンドを `routes/console.php` の `Schedule::command(...)` へ登録する（`->onOneServer()->withoutOverlapping()`）。
  - 運用者・ユーザー向けの外部通知は**状態遷移時のみ**（`healthy → degraded`、`degraded → healthy`、`pending → failed`）発火し、定期実行のたびに送らない。
  - ポーリング、フィード同期、エンドポイント監視ジョブでは、全ペイロードを取得・パースする前に安価な事前チェック（`Http::head()`、`ETag` / `If-Modified-Since`、またはローカルタイムスタンプ確認）を実施する。
- **理由**: 5 分ごとの cron 失敗で毎回通知すると 1 時間以内にアラート疲れが起き、変化のない数 MB のフィードを毎分ダウンロードすると帯域とメモリを浪費するため。

## アンチパターン

```php
// BAD: Passes full Request & loaded Collection, no backoff/timeout, alerts Slack on every single cron run
final class CheckEndpointJob implements ShouldQueue
{
    public function __construct(public Collection $monitors, public string $locale) {}

    public function handle(): void
    {
        foreach ($this->monitors as $monitor) {
            $body = Http::get($monitor->url)->body();
            if ($body === '') {
                Notification::route('slack', config('services.slack.webhook'))
                    ->notify(new MonitorDownAlert($monitor));
            }
        }
    }
}
```

## 検証チェックリスト

- [ ] キュージョブが `ShouldQueue`（DB 書き込み付近でのディスパッチ時は `ShouldDispatchAfterCommit` も）を実装している。
- [ ] 同一のコンストラクタ引数で `handle()` を 2 回実行しても重複課金・重複メール・重複行が一切発生しない。
- [ ] コンストラクタプロパティがスカラー ID または小さな不変値のみで構成されており、`Request`、モデル `Collection`、暗黙ロケール前提を含んでいない。
- [ ] すべてのジョブが明示的な `$tries`、`$timeout`、`$backoff`、および `failed()` リカバリ・ログメソッドを定義している。
- [ ] 定期タスクが `onOneServer()` / `withoutOverlapping()` 付きのスケジュール済み Artisan コマンドとして実行され、状態遷移時のみ外部通知を発火し、重い取得前に安価な `HEAD`・条件付きチェックを行っている。
