# High-Signal PHPDoc Discipline

In PHP 8.3+ codebases, native parameter, property, constant, and return types carry runtime-enforced truth. **Write PHPDoc only where native PHP syntax cannot express the type.**

## 1. Where PHPDoc Earns Its Place

### A. Generics (`Collection`, `Relation`, `@template`)
PHP does not yet check generic type parameters natively at runtime; Larastan relies on PHPDoc generics to type-check chained collection callbacks and relationship queries:

```php
use Illuminate\Database\Eloquent\Collection as EloquentCollection;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Support\Collection;

/**
 * @return BelongsTo<Organization, $this>
 */
public function organization(): BelongsTo
{
    return $this->belongsTo(Organization::class);
}

/**
 * @return HasMany<OrderLine, $this>
 */
public function lines(): HasMany
{
    return $this->hasMany(OrderLine::class);
}

/**
 * @param  EloquentCollection<int, OrderLine>  $lines
 * @return Collection<string, positive-int>
 */
public function quantitiesBySku(EloquentCollection $lines): Collection
{
    return $lines->groupBy('sku')->map(
        static fn (EloquentCollection $group): int => max(1, (int) $group->sum('quantity'))
    );
}
```

Use `@template` when writing reusable pipeline, lock, or query wrappers so callers preserve exact return types without casting:

```php
/**
 * @template TReturn
 *
 * @param  callable(): TReturn  $callback
 * @return TReturn
 */
public function runWithTenantLock(int $organizationId, callable $callback): mixed
{
    return Cache::lock("tenant-write:{$organizationId}", 10)->block(5, $callback);
}
```

### B. Structured Array Shapes & Refined Scalar Types
Whenever an associative array is unavoidable (e.g., `FormRequest::rules()`, JSON webhook payloads before DTO hydration, `JsonResource::toArray()`), declare its exact shape or list semantics rather than bare `array`:

```php
/**
 * @param  array{
 *     event_id: non-empty-string,
 *     amount_cents: non-negative-int,
 *     metadata?: array<string, scalar>
 * }  $payload
 * @return list<non-empty-string>
 */
```

### C. Generated Model Properties & Mixins
Keep Eloquent column types discoverable via `_ide_helper_models.php` (`barryvdh/laravel-ide-helper` run in non-modifying `--nowrite` mode) or accurate class-level `@property` / `@property-read` tags, and add `/** @mixin Order */` on `OrderResource` so `$this->status` resolves cleanly in PHPStan.

### D. Narrowing With `assert()` Over Blind `@var`
When narrowing a type that static analysis cannot deduce (such as `$request->route('order')`), prefer a runtime `assert($order instanceof Order)` over an unchecked `/** @var Order $order */` comment:

```php
$order = $this->route('order');
assert($order instanceof Order);
```

`assert()` narrows the type for PHPStan **and** fails loudly in development/testing if a route parameter is ever renamed from `{order}` to `{orderId}`.

## 2. What to Delete Immediately

### Redundant Docblocks That Restate Native Types
Delete docblocks that add zero information beyond the PHP signature:

```php
// NOISE — delete the entire docblock
/**
 * Calculate the shipping fee.
 *
 * @param  Order  $order
 * @param  bool  $express
 * @return int
 */
public function calculateFee(Order $order, bool $express): int
```

### Stale Docblocks (Actively Dangerous)
**A stale docblock is worse than no docblock at all.** PHPStan trusts explicit `@return`, `@param`, and `@var` overrides over its own AST inference. If a method is refactored to return `?User` or `Collection<int, InvoiceSummaryData>` while an old `@return Collection<int, Invoice>` docblock remains above it, PHPStan believes the lie — letting callers invoke non-existent `Invoice` methods that crash in production. Whenever you change a method signature or variable assignment, update or delete its docblock in the exact same edit.
