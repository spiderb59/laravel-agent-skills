---
name: laravel-queues-and-jobs
description: >-
  Enforces reliable queued jobs and scheduled tasks in Laravel: idempotent
  ShouldQueue jobs dispatched after commit, scalar/DTO payloads without ambient
  request or locale state, ShouldBeUnique locks, explicit backoff and failed()
  diagnostics, Bus::batch() fan-out, code-owned Scheduler commands,
  transition-only external alerts, and cheap HEAD pre-checks. Use when writing
  queued jobs, batches, listeners, or scheduled Artisan commands. Triggers on
  ShouldQueue, background jobs, queue retries, Bus::batch, Laravel scheduler, or
  health-check/polling jobs.
---

# Queued Jobs, Batches & Scheduled Work

Assume every queued job will run **at least twice** and in an isolated worker process with no HTTP session, no ambient user locale, and stale data by the time it starts.

## Core Rules

### 1. Implement `ShouldQueue` & `ShouldDispatchAfterCommit`
- **Rule**: Async jobs implement `ShouldQueue`, and jobs dispatched alongside database writes also implement `ShouldDispatchAfterCommit`.
- **Why**: Fast Redis/Horizon workers frequently pick up a dispatched job milliseconds *before* the enclosing HTTP request's `DB::transaction()` commits, crashing with `ModelNotFoundException` or processing state that subsequently rolls back.

### 2. Jobs Are Idempotent or Do Not Exist
- **Rule**: Guard every job's side effect so re-running the exact same payload after a timeout, retry, or deploy restart is a safe no-op (verify current model status under `lockForUpdate()`, check a unique processing record, or pass deterministic `Idempotency-Key` headers downstream).
- **Why**: Queue brokers guarantee at-least-once delivery, never exactly-once execution.

### 3. Serialize Scalar IDs & Plain Data — Never Ambient Request/Locale State
- **Rule**: Pass integer/UUID primary keys and small primitive values or `readonly` DTOs into job constructors. **Never** pass `Request`, huge Eloquent `Collection` graphs, closures holding services, or rely on ambient `Auth::user()` / `app()->getLocale()`. Re-query fresh models inside `handle()`, exit cleanly if the target row was deleted, and set explicit locale context when formatting output.
- **Why**: Serializing loaded Eloquent models bloats Redis payloads and freezes stale column values from minutes earlier (or crashes via `SerializesModels` if a relation changed).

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

### 4. Unique Locks, Progressive Backoff & Actionable `failed()` Handlers
- **Rule**:
  - Use `ShouldBeUnique` (with bounded `$uniqueFor`) to coalesce duplicate enqueues, or `WithoutOverlapping($key)` middleware when sequential execution per tenant/entity is required.
  - Define explicit `$tries`, `$timeout`, `$backoff` (progressive array `[15, 60, 300]`), and a `failed(?Throwable $exception): void` hook that marks the domain record failed and logs entity identifiers.
- **Why**: Default `0`-second retries slam degraded downstream APIs instantly, and missing `failed()` hooks leave UI spinners stuck in `"Processing..."` forever.

### 5. Use `Bus::batch()` for Fan-Out Workloads
- **Rule**: Dispatch large multi-record workloads as chunked `Bus::batch()` jobs rather than iterating 50,000 items inside one monolithic job that exceeds worker `$timeout`.
- **Why**: Batches distribute work across parallel workers, isolate individual item failures, and expose completion progress (`$batch->progress()`).

### 6. Code-Owned Scheduler, Transition-Only Alerts & Cheap Pre-Checks
- **Rule**:
  - Register all recurring work in `routes/console.php` via `Schedule::command(...)` backed by dedicated Artisan commands (`->onOneServer()->withoutOverlapping()`).
  - Fire external operator/user notifications **only on state transitions** (`healthy → degraded`, `degraded → healthy`, `pending → failed`), never on every scheduled run.
  - In polling, feed-sync, or endpoint-monitor jobs, perform a cheap pre-check (`Http::head()`, `ETag` / `If-Modified-Since`, or local timestamp guard) before fetching or parsing full payloads.
- **Why**: Alerting on every 5-minute cron failure causes alert fatigue within an hour, and downloading unchanged multi-megabyte feeds every minute wastes bandwidth and memory.

## Anti-Patterns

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

## Verification Checklist

- [ ] Queued jobs implement `ShouldQueue` (plus `ShouldDispatchAfterCommit` when dispatched near DB writes).
- [ ] Re-running `handle()` twice with the same constructor arguments produces zero duplicate charges, emails, or rows.
- [ ] Constructor properties contain only scalar IDs or small immutable values — never `Request`, `Collection` of models, or ambient locale assumptions.
- [ ] Every job specifies explicit `$tries`, `$timeout`, `$backoff`, and a `failed()` recovery/logging method.
- [ ] Recurring tasks run as scheduled Artisan commands with `onOneServer()` / `withoutOverlapping()`, fire external notifications strictly on status transitions, and use cheap `HEAD`/conditional checks before heavy fetches.
