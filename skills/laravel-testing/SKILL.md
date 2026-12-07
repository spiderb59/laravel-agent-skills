---
name: laravel-testing
description: >-
  Enforces automated testing architecture and execution in Laravel with Pest:
  feature-first HTTP/Action tests, strictly framework-free unit tests,
  Http::preventStrayRequests(), Pest Arch presets and layer assertions, Model
  Factories over manual fixture arrays, datasets for validation/enum/permission
  matrices, parallel execution, and mandatory test-run reporting. Use when
  writing, refactoring, or running tests. Triggers on Pest tests, feature vs
  unit tests, architecture tests, factories, datasets, or test suite setup.
---

# Automated Testing With Pest

Tests are executed, never merely written or described. A code change whose test command has not been run with its output reported is unfinished.

## Core Rules

### 1. Pest Default: Feature Tests First, Framework-Free Unit Tests Only
- **Rule**:
  - Use **Pest** as the default test runner for new suites.
  - Default to **Feature tests** (`tests/Feature`, backed by `LazilyRefreshDatabase`) exercising the real HTTP → FormRequest → DTO → Action → Database/Queue/Event slice.
  - Keep **Unit tests** (`tests/Unit`) **100% framework-free**: no `Tests\TestCase` container boot, no Eloquent queries, and **never** `RefreshDatabase`. Reserve `tests/Unit` for pure value objects, calculators, parsers, and enum `canTransitionTo()` graphs. Any test touching the database or container belongs in `tests/Feature`.
- **Why**: Booting Laravel and SQLite inside `tests/Unit` destroys the millisecond feedback loop of pure unit tests while still skipping real HTTP/middleware wiring.

### 2. Block Stray Network Calls & Freeze Time Deterministically
- **Rule**: Enable `Http::preventStrayRequests()` globally in `tests/Pest.php` (or `TestCase::setUp()`). Use `$this->freezeTime()` or `travelTo()` whenever asserting expiry windows, trial periods, or scheduled timestamps.
- **Why**: Unmocked third-party HTTP calls pass locally against sandbox keys and fail — or charge live vendor endpoints — inside CI runners.

```php
<?php

declare(strict_types=1);

use Illuminate\Foundation\Testing\LazilyRefreshDatabase;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

pest()->extend(TestCase::class)
    ->use(LazilyRefreshDatabase::class)
    ->beforeEach(function (): void {
        Http::preventStrayRequests();
    })
    ->in('Feature');
```

### 3. Enforce Layer Boundaries With Pest Architecture Tests (`tests/Arch.php`)
- **Rule**: Enable Pest's built-in presets (`php()`, `security()`) and encode enforceable project structural rules in `tests/Arch.php`. Start strictly with rules that **pass today** (ratcheting new folders first on legacy apps) — an architecture test file the team deletes or skips protects nothing.
- **Why**: Automated architecture assertions catch `dd()`, `env()`, direct controller `DB::` queries, mutable DTOs, and synchronous jobs in under one second before code review even begins.

```php
<?php

declare(strict_types=1);

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Support\Facades\DB;

arch()->preset()->php();
arch()->preset()->security();

arch('controllers never touch Models or the DB facade directly')
    ->expect('App\Http\Controllers')
    ->not->toUse([
        DB::class,
        'App\Models',
    ]);

arch('actions are final and invokable')
    ->expect('App\Actions')
    ->toBeClasses()
    ->toBeFinal()
    ->toBeInvokable();

arch('DTOs are final and readonly')
    ->expect('App\Data')
    ->toBeClasses()
    ->toBeFinal()
    ->toBeReadonly();

arch('jobs are queued asynchronously')
    ->expect('App\Jobs')
    ->toBeClasses()
    ->toImplement(ShouldQueue::class);
```

*(Note: If your project uses Eloquent route-model binding signatures on controllers, scope the controller rule to forbid `Illuminate\Support\Facades\DB` and `Illuminate\Database\Eloquent\Builder` while allowing model type-hints, or bind route keys via `FormRequest`/DTO resolution.)*

### 4. Factories Always; Pest Datasets for Combinatorial Matrices
- **Rule**:
  - Construct persisted state exclusively through Model Factories with named state methods (`Subscription::factory()->pastDue()->for($organization)->create()`) — never hand-build raw `Model::create([...])` attribute arrays across tests.
  - Use Pest `datasets` (`->with([...])`) to test validation rules, enum transition tables, defensive-sync 4-case matrices, and role-permission matrices cleanly.
- **Why**: Hand-built `Model::create()` arrays break across 80 test files every time a required column is added to a table, while datasets test 12 edge cases in 15 readable lines.

```php
it('rejects invalid order quantity inputs', function (mixed $invalidQuantity): void {
    $user = User::factory()->create();
    $product = Product::factory()->create();

    $this->actingAs($user)
        ->postJson('/api/v1/orders', [
            'product_id' => $product->id,
            'quantity' => $invalidQuantity,
        ])
        ->assertUnprocessable()
        ->assertJsonValidationErrors(['quantity']);
})->with([
    'zero' => 0,
    'negative' => -3,
    'above cap' => 10_001,
    'non-numeric' => 'twelve',
]);
```

### 5. Parallel-Safe Isolation & Mandatory Test Execution
- **Rule**: Keep every test safe for `php artisan test --parallel` (`Storage::fake('private')`, unique factory attributes via `fake()->unique()`, zero shared static mutable state). Always execute `php artisan test --parallel` (or targeted file runs followed by the suite) and report exact pass/fail counts before declaring work complete.
- **Why**: Parallel execution cuts multi-minute CI runs down to seconds, exposing hidden filesystem or cache collisions immediately.

## Anti-Patterns

```php
// BAD: "Unit" test booting RefreshDatabase, manual Model::create array, no HTTP/Authz coverage
namespace Tests\Unit;

class OrderTest extends \Tests\TestCase
{
    use \Illuminate\Foundation\Testing\RefreshDatabase;

    public function test_order(): void
    {
        $order = Order::create(['user_id' => 1, 'total_cents' => 500, 'status' => 'pending']);
        $this->assertNotNull($order->id);
    }
}
```

- Lives in `Tests\Unit` despite booting the entire framework and running migrations.
- Hardcodes `'user_id' => 1` (fails under foreign-key constraints or parallel runs) and asserts nothing beyond Eloquent's own `INSERT` behavior.

## Verification Checklist

- [ ] `tests/Unit` files do not extend `Tests\TestCase` or use `RefreshDatabase` / `LazilyRefreshDatabase`.
- [ ] `Http::preventStrayRequests()` is active across all Feature tests.
- [ ] `tests/Arch.php` runs green and enforces controller, Action, DTO, and Job structural invariants.
- [ ] Test records are built with Model Factories and matrix edges use Pest `datasets`.
- [ ] `php artisan test --parallel` (or `vendor/bin/pest --parallel`) was actually executed and its console result reported.
