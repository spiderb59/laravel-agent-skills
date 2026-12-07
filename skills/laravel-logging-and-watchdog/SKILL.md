---
name: laravel-logging-and-watchdog
description: >-
  Enforces container-first Laravel logging and external liveness monitoring:
  stderr logging for Docker, one shared stream for HTTP, queue, and scheduler,
  structured context with meaningful levels, no secrets or PII in logs, single
  exception logging, plus a three-layer watchdog (health endpoint wired to
  HEALTHCHECK, scheduler dead-man's-switch pings, queue heartbeat) that alerts
  on state transitions. Use when configuring logging, log levels, health
  checks, uptime monitoring, or detecting a dead scheduler or queue worker.
  Triggers on LOG_CHANNEL, stderr logging, Log::withContext, Docker logs, /up
  health endpoint, HEALTHCHECK, dead-man's switch, queue heartbeat, or
  monitoring alerts.
---

# Logging & Watchdog

Logs are an event stream the platform collects. A system cannot report its own death, so liveness must be proven to something outside the process being watched.

## Logging

### 1. Containers Log to stderr
- **Rule**: In Docker and other container platforms set `LOG_CHANNEL=stderr` (Monolog `StreamHandler` on `php://stderr`). The app never writes, rotates, or manages log files inside a container. File channels (`single`, `daily`) are for local development only.
- **Why**: Log files inside a container vanish on restart and fill the writable layer, while stderr is collected by the platform with no extra setup.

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

### 2. One Stream for the Whole System
- **Rule**: HTTP workers, queue workers, and the scheduler all use the same channel configuration so one `docker logs` view shows every component in time order. Use a `stack` channel when more than one destination is needed, defined per environment concern.
- **Why**: Debugging a failed order across three separate log files means manually merging timestamps during an incident.

### 3. Structured Context, Meaningful Levels
- **Rule**: Log events carry identifiers and state, not prose: `order_id`, job name, state transition. Use `Log::withContext([...])` for values shared by a whole request or job, and a context array for event-specific data. Switch to JSON formatting when a log aggregator consumes the stream. Levels mean something:
  - `error`: a human may need to act.
  - `warning`: degraded but handled.
  - `info`: lifecycle transitions only.
  - No `debug` or `info` noise in hot paths.
- **Why**: Free-text lines cannot be filtered by order, and an `error` level crowded with handled conditions trains everyone to ignore it.

```php
Log::withContext(['order_id' => $order->id]);

Log::info('Order status changed.', [
    'from' => $previous->value,
    'to' => $order->status->value,
]);
```

### 4. Never Log Secrets or PII; Log Exceptions Once
- **Rule**: Never log tokens, API keys, `Authorization` or `Cookie` headers, full request payloads, or personal data; redact at the call site. Log an exception once, at the boundary that handles it, never at every layer it crosses.
- **Why**: Logs are copied to aggregators and retained long after the secret is rotated, and one failure logged at five layers looks like five incidents.

## Watchdog

### 5. Prove Liveness From Outside
Build three layers; each answers a different failure.

1. **Health endpoint**: use Laravel's `/up` or a custom check that verifies database, cache, and queue connectivity. Wire it to the container `HEALTHCHECK` and the platform's restart policy.
2. **Dead-man's switch**: the scheduler pings an external monitor after each critical run (`pingOnSuccess`; see `laravel-scheduling`). If pings stop, the external monitor raises the alert. The app cannot alert about its own silence.
3. **Queue heartbeat**: a tiny scheduled job writes a timestamp to the cache; the health check fails when the stamp is stale, proving workers are actually consuming.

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

### 6. Check Freshness and Transitions, Not Raw Counts
- **Rule**: The watchdog measures how recently something happened and alerts on state change (alive to dead, dead to alive), never on every failing check. Raw counts such as queue length are context, not the alarm.
- **Why**: A check that pages on every failing probe produces dozens of alerts for one outage, and a depth threshold fires on healthy bursts while missing a worker that stopped.

## Anti-Patterns

```php
// BAD: file log in a container, prose message, secret in context, logged at every layer.
Log::channel('single')->error("Payment failed for user {$user->email}: ".$e->getMessage(), [
    'headers' => request()->headers->all(),
    'api_key' => config('services.gateway.secret'),
]);
throw $e;
```

- The file vanishes with the container, the email is PII, and the context leaks the `Authorization` header and the gateway secret.
- Rethrowing after logging makes the outer handler log the same failure again.

## Verification Checklist

- [ ] Container deployments set `LOG_CHANNEL=stderr`; no log files are written inside the container.
- [ ] HTTP, queue worker, and scheduler processes write to the same stream.
- [ ] Log events carry ids and state via `Log::withContext` or context arrays, with correct levels.
- [ ] No secrets, tokens, request payloads, or PII appear in any log call; each exception is logged once.
- [ ] A health endpoint is wired to the container `HEALTHCHECK` and restart policy.
- [ ] Critical scheduled commands ping an external dead-man's-switch monitor.
- [ ] A queue heartbeat stamp is checked for freshness, and alerts fire on state change only.
