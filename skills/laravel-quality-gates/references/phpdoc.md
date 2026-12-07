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

### C. Resource `@mixin` Annotations
Add `/** @mixin Order */` on `OrderResource` (when delegating properties directly to an underlying Eloquent model) so `$this->status` and eager-loaded relation properties resolve cleanly in PHPStan without duplicating column annotations on the resource.

### D. Narrowing With `assert()` Over Blind `@var`
When narrowing a type that static analysis cannot deduce (such as `$request->route('order')`), prefer a runtime `assert($order instanceof Order)` over an unchecked `/** @var Order $order */` comment:

```php
$order = $this->route('order');
assert($order instanceof Order);
```

`assert()` narrows the type for PHPStan **and** fails loudly in development/testing if a route parameter is ever renamed from `{order}` to `{orderId}`.

## 2. Models: Generated Docblocks via IDE Helper

The **one** place large generated docblocks are **correct** in a PHP 8.3+ Laravel codebase is on **Eloquent models**, because columns, casts, dynamic relations, and local scopes live in database schemas and magic `__get` / `__call` dispatch rather than native PHP properties.

### Standard Tooling (`require-dev` Only)
Install `barryvdh/laravel-ide-helper` strictly in `require-dev` — the package is development/CI metadata tooling and must **never** be referenced from production runtime code paths:

```bash
composer require --dev barryvdh/laravel-ide-helper
php artisan ide-helper:models --write --reset
```

Running `ide-helper:models --write` inspects the live database schema, `casts()`, relationship return types, and `scope*` methods, writing `@property`, `@property-read`, and `@method` annotations directly onto each model class for PHPStan/Larastan and IDEs.

### Non-Negotiable Rules for Model Docblocks
1. **Commit the generated docblocks to git**: Reviewers and CI static analysis run against the committed model files without needing a live database connection just to parse types.
2. **Regenerate after every migration or model edit**: Wire generation into a single `composer.json` script (or `Makefile` target) so keeping annotations current takes one command:
   ```json
   "scripts": {
       "ide-helper": [
           "@php artisan ide-helper:models --write --reset"
       ]
   }
   ```
3. **Never hand-edit inside the generated block**: Any manual tweak inside `@property` / `@method` lines will be overwritten on the next run (or drift silently if `--reset` is skipped). Place human architectural notes in the summary paragraph **above** the generated tags, and fix wrong property types at their real source (migration column nullability, `casts()`, or `Relation` return types).
4. **A stale generated block is worse than none**: Because Larastan and PHPStan trust explicit `@property` declarations on models, forgetting to regenerate after dropping or making a column nullable hides real `null` dereferences and missing-column bugs. CI may enforce freshness by running `php artisan ide-helper:models --write --reset && git diff --exit-code app/Models` after test migrations on a clean checkout.
5. **Other IDE Helper generators**:
   - `php artisan ide-helper:generate` (facade/global helper stub file) is optional (typically gitignored if used locally).
   - `php artisan ide-helper:meta` (`.phpstorm.meta.php` container map) is needed only when a codebase binds many custom string keys into the service container.

## 3. What to Delete Immediately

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
