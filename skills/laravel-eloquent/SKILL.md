---
name: laravel-eloquent
description: >-
  Enforces Eloquent ORM performance, strictness, and query discipline in
  Laravel: Model::shouldBeStrict(), eager loading to eliminate N+1 queries,
  narrow column selection, casts() method typing, local scopes over global
  scopes, zero queries in Blade or JsonResource, chunkById()/lazyById(), cursor
  pagination, Action-owned transactions, and strict factories. Use when writing
  models, relationships, queries, resources, factories, or seeders. Triggers on
  Eloquent models, N+1 fixes, scopes, casts, batch queries, or pagination.
---

# Eloquent ORM & Query Discipline

Treat N+1 queries, unguarded lazy loads, and silent attribute drops as runtime defects caught automatically in development rather than code-review nitpicks.

## Core Rules

### 1. Enable Eloquent Strict Mode Outside Production
- **Rule**: Call `Model::shouldBeStrict(! $this->app->isProduction());` inside `AppServiceProvider::boot()`.
- **Why**: Automatically activates `preventLazyLoading()`, `preventSilentlyDiscardingAttributes()`, and `preventAccessingMissingAttributes()`, catching N+1 loads, unfillable mass-assignment typos, and missing `select()` columns during local development and tests.

```php
<?php

declare(strict_types=1);

namespace App\Providers;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\ServiceProvider;

final class AppServiceProvider extends ServiceProvider
{
    public function boot(): void
    {
        Model::shouldBeStrict(! $this->app->isProduction());
    }
}
```

### 2. Eager Load Every Accessed Relation & Narrow Hot-Path Columns
- **Rule**: Eager load every relationship (`with()`, `withCount()`, `withExists()`) touched by a view, `JsonResource`, or export. On high-volume queries, select only the columns required — always retaining the primary key and foreign keys needed by eager-loaded relations (`with('customer:id,name,email')`).
- **Why**: Lazy loading inside a 50-item paginated resource fires 51 round-trips; `SELECT *` across wide `TEXT`/`JSON` columns wastes memory and disables covering-index scans.

### 3. Type Attributes via `casts()` & Return Typed `Relation` Objects
- **Rule**: Declare casts inside `protected function casts(): array` (prefer `immutable_datetime` over mutable `datetime`, plus backed enums and custom `Castable` value objects). Type-hint relationship return types (`BelongsTo`, `HasMany`, `BelongsToMany`) and document generics (`@return HasMany<InvoiceLine, $this>`). Pass models or relation objects across domain code — never pass loose arrays of raw integer IDs around to represent relationships.
- **Why**: `immutable_datetime` prevents subtle mutation bugs when adjusting dates in calculations, and typed `Relation` methods preserve PHPStan/Larastan inference across chained queries.

```php
<?php

declare(strict_types=1);

namespace App\Models;

use App\Enums\InvoiceStatus;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;

final class Invoice extends Model
{
    protected $fillable = [
        'customer_id',
        'number',
        'status',
        'subtotal_cents',
        'due_at',
        'paid_at',
    ];

    /**
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'status' => InvoiceStatus::class,
            'subtotal_cents' => 'integer',
            'due_at' => 'immutable_datetime',
            'paid_at' => 'immutable_datetime',
        ];
    }

    /**
     * @return BelongsTo<Customer, $this>
     */
    public function customer(): BelongsTo
    {
        return $this->belongsTo(Customer::class);
    }

    /**
     * @return HasMany<InvoiceLine, $this>
     */
    public function lines(): HasMany
    {
        return $this->hasMany(InvoiceLine::class);
    }
}
```

*(Version gate — Laravel 13+)*: Projects targeting Laravel 13+ may replace property boilerplate with `#[Fillable([...])]`, `#[Hidden([...])]`, `#[ScopedBy(...)]`, and `#[ObservedBy(...)]`, keeping `casts()` for expressive method-based casts.

### 4. Local Scopes for Reusable Constraints; Global Scopes Almost Never
- **Rule**: Package reusable filters as local scopes (`#[Scope]` methods on Laravel 12+ or `scopeOverdue(Builder $query)`) or dedicated custom Eloquent `Builder` classes. Avoid global scopes except for non-negotiable multi-tenant isolation boundaries.
- **Why**: Global scopes silently alter background jobs, CLI reports, uniqueness checks, and admin screens, forcing fragile `withoutGlobalScopes()` calls everywhere.

### 5. Zero Queries in Blade Views or `JsonResource::toArray()`
- **Rule**: Never execute query builder methods (`->count()`, `->where()->get()`, `Model::find()`) inside Blade templates or API resources. Inside `JsonResource`, guard optional relations with `$this->whenLoaded('customer')` and aggregates with `$this->whenCounted('lines')`.
- **Why**: Hiding queries in presentation templates bypasses controller query budgets and makes N+1 regressions invisible until data volume grows.

### 6. `chunkById()` / `lazyById()` for Batches; `cursorPaginate()` at Scale
- **Rule**: Process large result sets with `lazyById()` or `chunkById()` — **never** plain offset `chunk()` when updating columns filtered by the query's `WHERE` clause. Use `cursorPaginate()` on deep or high-traffic API feeds.
- **Why**: Mutating a filtered column (e.g., `where('notified_at', null)`) during offset `chunk()` shifts SQL offsets mid-flight and silently skips half the matching rows.

### 7. Action-Level Transactions & Strict Factories
- **Rule**: Wrap multi-write Eloquent flows inside `DB::transaction()` at the Action boundary. Mirror strictness rules in factories and seeders using explicit states (`Invoice::factory()->paid()->for($customer)->has(InvoiceLine::factory()->count(3))`) rather than mutating unfillable attributes.
- **Why**: Partial writes without an enclosing transaction leave orphaned rows on validation or database failures halfway through an operation.

## Anti-Patterns

```php
// BAD: Offset chunk() while mutating filtered column, plus N+1 query inside loop
Invoice::query()
    ->whereNull('reminded_at')
    ->chunk(200, function ($invoices): void {
        foreach ($invoices as $invoice) {
            SendReminderJob::dispatch($invoice->id, $invoice->customer->email);
            $invoice->update(['reminded_at' => now()]);
        }
    });
```

- Updating `reminded_at` shrinks the `whereNull('reminded_at')` result set while offset `chunk()` advances `OFFSET 200`, skipping 200 eligible invoices per page.
- `$invoice->customer->email` executes 200 extra `SELECT` queries per chunk because `customer` was not eager-loaded.

```php
// GOOD: Eager load required columns and iterate by primary-key cursor via lazyById()
Invoice::query()
    ->select(['id', 'customer_id', 'reminded_at'])
    ->with('customer:id,email')
    ->whereNull('reminded_at')
    ->lazyById(200)
    ->each(function (Invoice $invoice): void {
        SendReminderJob::dispatch($invoice->id, $invoice->customer->email);
        $invoice->update(['reminded_at' => now()]);
    });
```

## Verification Checklist

- [ ] `Model::shouldBeStrict(! $this->app->isProduction())` is active and passes across tests.
- [ ] Every relation read by a Blade view, `JsonResource`, or loop is eager-loaded (`with` / `withCount`), and resources wrap optional relations in `whenLoaded()`.
- [ ] Models define casts via `protected function casts(): array` (`immutable_datetime` for timestamps) and declare explicit return types on every relationship method.
- [ ] Batch jobs mutating filtered rows use `chunkById()` or `lazyById()`, never offset `chunk()`.
- [ ] Multi-model writes execute inside a `DB::transaction()` owned by the calling Action.
