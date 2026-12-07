---
name: laravel-enums-and-states
description: >-
  Enforces backed string enums and lightweight state transitions in Laravel:
  HasLabel contracts, shared values()/labels() helpers, match-based
  canTransitionTo() guards, casts() model binding, Rule::enum() and tryFrom()
  input safety, locked state transitions, and plain string migration columns
  instead of native DB ENUMs. Use when modeling statuses, types, roles, or
  lifecycle state machines. Triggers on status columns, state transitions, PHP
  enums, order/payment/booking lifecycles, or spatie/laravel-model-states.
---

# Backed Enums & State Transitions

Model finite domain sets and lifecycle statuses with `string`-backed PHP enums, exhaustive `match` transition guards, plain `string` database columns, and row-locked Action transitions.

## Core Rules

### 1. `string`-Backed Enums with `HasLabel` & Shared Helpers
- **Rule**: Declare domain enums as `string`-backed (`enum OrderStatus: string`), implement a small `HasLabel` interface (`label(): string`), and share `values()` / `labels()` helpers via a trait. Cast enum columns inside the model's `casts()` method.
- **Why**: String backing produces readable database rows, stable JSON payloads, and self-documenting logs without magic integer lookup tables.

```php
<?php

declare(strict_types=1);

namespace App\Contracts;

interface HasLabel
{
    public function label(): string;
}
```

```php
<?php

declare(strict_types=1);

namespace App\Enums\Concerns;

trait InteractsWithBackedEnum
{
    /**
     * @return list<string>
     */
    public static function values(): array
    {
        return array_map(
            static fn (self $case): string => (string) $case->value,
            self::cases(),
        );
    }

    /**
     * @return array<string, string>
     */
    public static function labels(): array
    {
        $map = [];
        foreach (self::cases() as $case) {
            $map[(string) $case->value] = $case->label();
        }

        return $map;
    }
}
```

### 2. Behavior & `canTransitionTo()` via Exhaustive `match ($this)`
- **Rule**: Place state predicates and `canTransitionTo(self $target): bool` directly on the enum using exhaustive `match ($this)` blocks (no `default` fallback on `self`).
- **Why**: Centralizes allowed transitions in one pure, unit-testable function and forces a compile/static-analysis review whenever a new case is added.

```php
<?php

declare(strict_types=1);

namespace App\Enums;

use App\Contracts\HasLabel;
use App\Enums\Concerns\InteractsWithBackedEnum;

enum OrderStatus: string implements HasLabel
{
    use InteractsWithBackedEnum;

    case Pending = 'pending';
    case Paid = 'paid';
    case Shipped = 'shipped';
    case Delivered = 'delivered';
    case Cancelled = 'cancelled';

    public function label(): string
    {
        return match ($this) {
            self::Pending => 'Pending Payment',
            self::Paid => 'Paid',
            self::Shipped => 'Shipped',
            self::Delivered => 'Delivered',
            self::Cancelled => 'Cancelled',
        };
    }

    public function canTransitionTo(self $next): bool
    {
        return match ($this) {
            self::Pending => in_array($next, [self::Paid, self::Cancelled], true),
            self::Paid => in_array($next, [self::Shipped, self::Cancelled], true),
            self::Shipped => $next === self::Delivered,
            self::Delivered, self::Cancelled => false,
        };
    }
}
```

### 3. Migrations Use `string` Columns — Never Database `ENUM`
- **Rule**: Store enum attributes in plain `string` columns with an explicit PHP enum default (`$table->string('status', 32)->default(OrderStatus::Pending->value)->index()`). **Never** use `$table->enum(...)`.
- **Why**: Native DB `ENUM` columns trigger table rebuilds or `ALTER TYPE` headaches when cases change, drift across environments, and behave inconsistently on SQLite in tests.

```php
Schema::create('orders', function (Blueprint $table): void {
    $table->id();
    $table->string('status', 32)->default(OrderStatus::Pending->value)->index();
    $table->timestamps();
});
```

### 4. Boundary Validation, `tryFrom()`, and Route Binding
- **Rule**:
  - Validate allowed subset cases in `FormRequest` with `Rule::enum(OrderStatus::class)->only([...])` or `->except([...])`, then read via `$this->enum('status', OrderStatus::class)`.
  - **Never** call `Enum::from($input)` on unvalidated external strings (an unknown value throws `ValueError` and returns `500`); use `tryFrom()` and reject `null` with `422`.
  - Type-hint backed enums directly on route signatures (`Route::get('/orders/status/{status}', ...)`) so Laravel automatically returns `404` for invalid segments.
- **Why**: Keeps invalid client enum strings safely in the `4xx` validation/routing layer instead of crashing into error monitoring as `500` exceptions.

### 5. Plain Enum vs. `spatie/laravel-model-states`
- **Default**: Plain PHP enum + `canTransitionTo()` guard inside an Action handles ~90% of application state lifecycles.
- **When to adopt `spatie/laravel-model-states`**: Only when individual transitions carry complex per-transition constructor dependencies/payloads or polymorphic state behavior outgrows a single readable `match`.

### 6. Execute Transitions Under Lock & Fire After-Commit Events
- **Rule**: Read and validate the current status inside `DB::transaction()` under `lockForUpdate()` (or execute an atomic `where('status', $expected)->update(...)` and verify `1` row affected). Emit downstream side effects via `ShouldDispatchAfterCommit` events.
- **Why**: Without row locking or conditional updates, two concurrent webhook deliveries or double-clicked requests both observe `Pending`, pass `canTransitionTo(Paid)`, and trigger fulfillment twice.

```php
return DB::transaction(function () use ($orderId, $target): Order {
    $order = Order::query()->lockForUpdate()->findOrFail($orderId);

    if (! $order->status->canTransitionTo($target)) {
        throw ValidationException::withMessages([
            'status' => ["Cannot transition order from {$order->status->value} to {$target->value}."],
        ]);
    }

    $order->update(['status' => $target]);
    OrderStatusChanged::dispatch($order->id, $target);

    return $order;
});
```

## Anti-Patterns

```php
// BAD: Native DB ENUM column, raw Enum::from() on request input, unlocked status check
Schema::create('orders', function (Blueprint $table): void {
    $table->enum('status', ['pending', 'paid', 'shipped']);
});

public function updateStatus(Request $request, Order $order)
{
    $next = OrderStatus::from($request->input('status'));
    if ($order->status !== OrderStatus::Cancelled) {
        $order->update(['status' => $next]);
    }
}
```

- `$table->enum()` locks future case additions behind schema DDL alters.
- `OrderStatus::from()` throws an unhandled `500 ValueError` on arbitrary strings.
- Negative `!== Cancelled` check permits illegal backward transitions (`Delivered → Pending`) and races under concurrent requests.

## Verification Checklist

- [ ] Every status/category enum is `string`-backed, implements `label()`, and uses exhaustive `match ($this)` without catch-all `default` branches that hide new cases.
- [ ] Eloquent models cast enum columns inside `protected function casts(): array`.
- [ ] Migrations declare `string` columns with `->default(Case::Default->value)` and zero `$table->enum()` calls.
- [ ] Request boundaries use `Rule::enum()` + `$request->enum()` or `tryFrom()`; `Enum::from()` is never called on unvalidated input.
- [ ] State transitions run inside a transaction with `lockForUpdate()` or an atomic `where('status', $current)` update, dispatching side effects after commit.
