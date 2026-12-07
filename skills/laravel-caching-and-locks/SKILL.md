---
name: laravel-caching-and-locks
description: >-
  Enforces safe caching and distributed atomic locking in Laravel: caching
  primitives/arrays/DTOs instead of live Eloquent models, versioned tenant-aware
  keys with explicit TTLs, Cache::flexible() stampede protection, and atomic
  Cache::lock() mutual exclusion with guaranteed release. Use when caching
  queries or computed views, invalidating cached state, preventing cache
  stampedes, or coordinating concurrent mutations. Triggers on Cache::remember,
  Cache::flexible, Cache::lock, Redis caching, race conditions, or cache
  invalidation.
---

# Caching Strategy & Atomic Distributed Locks

Cache compact immutable representations with deterministic invalidation, and use atomic distributed locks — never `Cache::has()` checks — to coordinate concurrent work.

## Core Rules

### 1. Never Serialize Live Eloquent Models Into Cache
- **Rule**: Store plain arrays, scalars, or `final readonly` DTOs in cache (or cache an array of primary-key IDs and re-query fresh models when needed). **Never** pass an Eloquent `Model` or `Eloquent\Collection` directly as a cached value.
- **Why**: Serialized Eloquent models carry hidden connection metadata and loaded relation graphs, bloat Redis memory, serve stale column values after partial updates, and throw `ErrorException` / unserialization errors across deployments when model properties or casts change.

```php
<?php

declare(strict_types=1);

namespace App\Data\Catalog;

final readonly class PlanSummaryData
{
    public function __construct(
        public string $code,
        public string $name,
        public int $monthlyPriceCents,
    ) {}
}
```

### 2. Versioned, Tenant-Scoped Keys With Explicit TTLs
- **Rule**: Centralize cache key generation in dedicated helper methods or query classes incorporating namespace, schema version, and tenant/user scope (`"org:{$organizationId}:dashboard-stats:v1"`). Always supply an explicit TTL (`now()->addMinutes(15)` or seconds). Do **not** use `Cache::forever()` unless paired with an explicit, tested write-side `Cache::forget()` inside `DB::afterCommit()`.
- **Why**: Unscoped keys leak data across tenants; unversioned keys break during zero-downtime deploys when old and new workers read incompatible shapes; TTL-less keys turn transient bugs into permanent corruption.

### 3. Prevent Hot-Key Stampedes With `Cache::flexible()`
- **Rule**: On high-concurrency shared reads backed by expensive queries or external APIs, use `Cache::flexible($key, [freshSeconds, staleSeconds], fn () => ...)` (Laravel 11.23+ / 12–13) instead of `Cache::remember()`.
- **Why**: When a popular `Cache::remember()` key expires under load, hundreds of simultaneous requests miss the cache at once and stampede the database with identical slow queries; `Cache::flexible()` serves slightly stale data immediately while refreshing once after the response is sent.

```php
/** @var list<PlanSummaryData> $plans */
$plans = Cache::flexible(
    key: 'catalog:active-plans:v1',
    ttl: [300, 900],
    callback: static fn (): array => Plan::query()
        ->where('is_active', true)
        ->orderBy('sort_order')
        ->get(['code', 'name', 'monthly_price_cents'])
        ->map(static fn (Plan $plan): PlanSummaryData => new PlanSummaryData(
            code: $plan->code,
            name: $plan->name,
            monthlyPriceCents: $plan->monthly_price_cents,
        ))
        ->all(),
);
```

### 4. Eliminate Check-Then-Act Races With Atomic `Cache::lock()`
- **Rule**: Guard concurrent non-DB or cross-request critical sections (voucher claims, OAuth token refreshes, external sync triggers, duplicate submission guards) with `Cache::lock($name, $ttlSeconds)->block($waitSeconds, fn () => ...)`. If acquiring a lock manually via `$lock->get()`, **always** wrap execution in `try { ... } finally { $lock->release(); }`. Never simulate a lock with `Cache::has()` + `Cache::put()`.
- **Why**: Two requests calling `Cache::has('refreshing')` within the same millisecond both receive `false` and execute the critical section concurrently; passing a closure to `block()` or `get()` guarantees owner-token verification and automatic release on exceptions.

```php
<?php

declare(strict_types=1);

namespace App\Actions\Promotion;

use App\Models\Coupon;
use App\Models\User;
use Illuminate\Contracts\Cache\LockTimeoutException;
use Illuminate\Support\Facades\Cache;
use Illuminate\Validation\ValidationException;

final readonly class RedeemSingleUseCouponAction
{
    public function __invoke(User $user, string $normalizedCode): void
    {
        try {
            Cache::lock("coupon-redeem:{$normalizedCode}", seconds: 10)
                ->block(seconds: 3, callback: function () use ($user, $normalizedCode): void {
                    $coupon = Coupon::query()->where('code', $normalizedCode)->firstOrFail();

                    if ($coupon->redeemed_at !== null) {
                        throw ValidationException::withMessages([
                            'code' => ['This coupon has already been redeemed.'],
                        ]);
                    }

                    $coupon->update([
                        'redeemed_by_id' => $user->id,
                        'redeemed_at' => now(),
                    ]);
                });
        } catch (LockTimeoutException) {
            throw ValidationException::withMessages([
                'code' => ['Coupon redemption is currently busy. Please try again.'],
            ]);
        }
    }
}
```

### 5. Invalidate Cache Only After Database Commit
- **Rule**: Trigger `Cache::forget()` (or cache tag flushes on Redis/Memcached) inside `DB::afterCommit()` or from a `ShouldDispatchAfterCommit` listener — never mid-transaction before commit.
- **Why**: Forgetting a key before `COMMIT` lets a concurrent reader miss the cache, re-read the **old** uncommitted database row, and repopulate the cache with stale data for the full TTL.

## Anti-Patterns

```php
// BAD: Caches full Eloquent models forever without tenant scope, plus racy Cache::has() pseudo-lock
if (! Cache::has('syncing')) {
    Cache::put('syncing', true, 60);
    $projects = Project::with('tasks.comments')->get();
    Cache::forever('projects', $projects);
    Cache::forget('syncing');
}
```

- `'projects'` lacks tenant/user scoping and a schema version suffix, serving Tenant A's loaded models to Tenant B.
- If `Project::with(...)->get()` throws, `Cache::forget('syncing')` never runs, and `Cache::has('syncing')` still allows concurrent entry before `Cache::put()`.

## Verification Checklist

- [ ] Cached payloads consist strictly of scalars, plain arrays, or `readonly` DTOs — never Eloquent `Model` instances.
- [ ] Every cache key includes explicit domain scope (e.g., tenant/user ID when non-global) and a version suffix (`:v1`), paired with a bounded TTL.
- [ ] Shared high-traffic computed caches use `Cache::flexible()` where slight staleness during background refresh is acceptable.
- [ ] Write-side `Cache::forget()` invalidations execute inside `DB::afterCommit()`.
- [ ] Mutual exclusion uses `Cache::lock(...)->block(...)` (or `try / finally` around `$lock->release()`), never `Cache::has()` + `Cache::put()`.
