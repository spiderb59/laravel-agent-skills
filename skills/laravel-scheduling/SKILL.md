---
name: laravel-scheduling
description: >-
  Enforces reliable Laravel task scheduling: schedule defined in code
  (routes/console.php), one single-purpose Artisan command per entry, cluster
  safety with onOneServer() and withoutOverlapping(), runInBackground(),
  explicit timezones, per-entry health pings and failure hooks, a single cron
  line or supervised schedule:work, and schedule:list as the operator's source
  of truth. Use when adding, reviewing, or debugging scheduled or recurring
  work. Triggers on Schedule::command, routes/console.php, cron jobs,
  schedule:run, schedule:work, schedule:list, recurring tasks, or overlapping
  scheduled runs.
---

# Task Scheduling

The schedule is code. If a recurring task is not defined in the repository, reviewed in a PR, and visible in `php artisan schedule:list`, it does not exist.

## Core Rules

### 1. Define the Schedule in Code
- **Rule**: Register every recurring task in `routes/console.php` (or the console kernel on older versions). Never rely on per-task system crons, hosting-panel cron entries, or manual runs.
- **Why**: A cron entry that lives only on one server disappears on redeploy, cannot be reviewed, and silently differs between staging and production.

### 2. One Entry = One Single-Purpose Artisan Command
- **Rule**: Each scheduled entry calls one Artisan command that does one thing. The command is the testable unit; the schedule line is configuration. Work that can take longer than a few seconds is dispatched by the command to a queued job (see `laravel-queues-and-jobs`).
- **Why**: Closures and multi-step inline schedule blocks cannot be run by hand during an incident or tested in isolation.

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

### 3. Make Cluster-Run Entries Safe
- **Rule**: Anything that must run exactly once per tick uses `->onOneServer()` (requires a shared cache driver such as Redis) and `->withoutOverlapping($expiresAfterMinutes)` with an explicit expiry so a crashed run cannot hold the lock forever. Use `->runInBackground()` on entries that must not delay the rest of the schedule.
- **Why**: With three app replicas and no `onOneServer()`, every tick runs three times; without an overlap expiry, one killed process blocks the task until someone clears the cache lock by hand.

### 4. Set Timezones Explicitly
- **Rule**: Time-of-day entries declare `->timezone('Asia/Tokyo')` (or the business zone they mean). Never depend on the server's local time or on `app.timezone` happening to match.
- **Why**: A `dailyAt('09:00')` entry shifts by hours when infrastructure moves regions or a container image changes its default zone.

### 5. Every Production Entry Reports Its Own Health
- **Rule**: Attach `->pingBefore()` / `->pingOnSuccess()` (or `->thenPing()`) to an external dead-man's-switch monitor for critical entries, and `->onFailure()` to notify a human. See `laravel-logging-and-watchdog` for the monitoring layers.
- **Why**: A scheduler that stops running produces no errors at all. Only an external monitor expecting a ping can notice silence.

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

### 6. Run the Scheduler Exactly One Way in Production
- **Rule**: Use one cron line, `* * * * * cd /path/to/app && php artisan schedule:run >> /dev/null 2>&1`, or run `php artisan schedule:work` as a supervised long-lived process (a dedicated container with a restart policy). Never add per-task system crons.
- **Why**: Two mechanisms double-run entries, and unsupervised `schedule:work` dies silently on the first fatal error.

## Operator Runbook

- `php artisan schedule:list` shows every registered entry with its next due time. It is the source of truth; compare it with expectations after every deploy.
- `php artisan schedule:test` runs a chosen entry on demand for incident debugging.
- Run a single command by hand (`php artisan reservations:expire-stale`) before blaming the scheduler.
- If entries stop firing, check in order: the scheduler process or cron is alive, the cache store backing `onOneServer()` is reachable, and a stale `withoutOverlapping` lock has not outlived its expiry.

## Anti-Patterns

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

- The loop loads the whole table into memory, runs in the scheduler process, and cannot be invoked or tested by name.
- Three replicas run it three times, a long run overlaps the next, and nothing alerts when it stops.

## Verification Checklist

- [ ] Every recurring task appears in `php artisan schedule:list`, defined in `routes/console.php`.
- [ ] Each entry calls one single-purpose Artisan command; long work is dispatched to a queued job.
- [ ] Once-only entries use `onOneServer()` and `withoutOverlapping()` with an explicit expiry.
- [ ] Time-sensitive entries set `->timezone(...)` explicitly.
- [ ] Critical entries ping an external monitor and define an `onFailure` hook.
- [ ] Production runs exactly one `schedule:run` cron line or one supervised `schedule:work` process.
