---
name: laravel-migrations
description: >-
  Enforces safe, reversible, production-grade database migrations in Laravel:
  immutable merged migrations, working down() rollbacks, separating schema DDL
  from data backfills, string columns instead of native DB ENUMs, deliberate
  foreign key and composite index design, app-owned defaults, and lock-impact
  notes for large tables. Use when creating, reviewing, or modifying database
  migrations and schema changes. Triggers on new tables, adding/dropping
  columns, indexes, foreign keys, data backfills, or zero-downtime alters.
---

# Database Migrations & Schema Evolution

Treat migrations as an append-only, replayable ledger of production schema transitions where locking, rollback safety, and query indexing are designed upfront.

## Core Rules

### 1. Merged Migrations Are Immutable
- **Rule**: Once a migration has been merged into the default branch or executed in any shared environment, **never** edit or rename it. Write a new forward migration to alter columns, indexes, or constraints.
- **Why**: Deployed environments track executed filenames in the `migrations` table and will never re-run an edited file, leaving staging/production schemas silently diverged from fresh test databases.

### 2. Every Migration Must Have a Working `down()`
- **Rule**: Implement an accurate `down()` method that reverses `up()` cleanly (drop foreign keys before dropping columns or tables; restore dropped columns with compatible nullable definitions). Verify rollback with `php artisan migrate:rollback --step=1` during development.
- **Why**: An empty or broken `down()` blocks emergency release rollbacks and breaks local branch switching when testing schema variants.

```php
<?php

declare(strict_types=1);

use App\Enums\SubscriptionStatus;
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('subscriptions', function (Blueprint $table): void {
            $table->id();
            $table->foreignId('organization_id')->constrained()->cascadeOnDelete();
            $table->string('plan_code', 64);
            $table->string('status', 32)->default(SubscriptionStatus::Trialing->value);
            $table->timestamp('renews_at')->nullable();
            $table->timestamps();

            $table->index(['organization_id', 'status']);
            $table->index(['status', 'renews_at']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('subscriptions');
    }
};
```

### 3. Separate Schema DDL From Data Backfills
- **Rule**: Never mix `Schema::table()` DDL alterations and data-backfill updates in the same migration file. Never import or call `App\Models\*` Eloquent classes inside migrations — if a small deterministic backfill migration is unavoidable, query via `DB::table()` with `orderBy('id')->chunkById(...)`, or provide an idempotent Artisan backfill command for large datasets.
- **Why**: Eloquent models evolve (new scopes, renamed columns, boot observers) and crash historical migrations months later when bootstrapping fresh CI databases; PostgreSQL also aborts an entire transactional migration if DDL and row updates conflict.

### 4. Plain `string` Columns for Enum-Like Attributes
- **Rule**: Use `$table->string('status', 32)->default(Status::Initial->value)` for status, role, and category fields — **never** `$table->enum(...)`.
- **Why**: Database-level `ENUM` types require DDL alters (and often table locks) whenever a business case is added or retired, and behave differently across MySQL, PostgreSQL, and SQLite.

### 5. Design Indexes Around Real `WHERE`, `JOIN`, and `ORDER BY` Paths
- **Rule**:
  - Declare foreign key constraints explicitly (`foreignId('user_id')->constrained()`). Decide cascade behavior deliberately (`restrictOnDelete()` for financial/audit records, `cascadeOnDelete()` for strictly owned child rows, `nullOnDelete()` for optional actor references).
  - Add composite indexes ordered by equality predicates first and range/sort columns last (e.g., `['organization_id', 'status', 'created_at']` for tenant status feeds sorted by creation time).
- **Why**: Unindexed foreign keys cause full-table scans on joins and parent deletes; misordered composite indexes cannot satisfy downstream `ORDER BY` clauses without filesorts.

### 6. Keep Evolving Domain Defaults in Application Code
- **Rule**: Set changing business defaults (trial durations, fee tiers, quota limits) in Actions, DTOs, or Enums rather than burying magic numbers in database column `DEFAULT` clauses. Reserve DB column defaults for structural primitives (`false` boolean flags, `0` integer counters, initial lifecycle status strings).
- **Why**: Hidden SQL defaults force schema migrations for purely policy-level product adjustments and cause rows inserted from different paths to diverge silently.

### 7. One Concern per Timestamped Migration & Large-Table Lock Notes
- **Rule**: Name every migration `<verb>_<target>_table.php` (`create_shipments_table`, `add_tracking_number_to_shipments_table`) and scope each file to one cohesive table or feature concern. When altering high-row-count production tables, document lock and zero-downtime strategy directly in a header comment and split destructive changes into **expand → backfill → switch → contract** releases (adding nullable columns first, backfilling in batches, then enforcing `NOT NULL` or dropping legacy columns in a subsequent deploy).
- **Why**: Adding a `NOT NULL` column with a table-rewriting default or building a blocking index on tens of millions of rows can lock writes and take down production traffic during deploy.

## Anti-Patterns

```php
// BAD: Schema DDL + Eloquent model query in one migration, native enum, missing FK constraint & down()
return new class extends Migration
{
    public function up(): void
    {
        Schema::table('orders', function (Blueprint $table): void {
            $table->unsignedBigInteger('warehouse_id')->nullable();
            $table->enum('fulfillment_state', ['queued', 'packed']);
        });

        \App\Models\Order::all()->each(function ($order): void {
            $order->update(['warehouse_id' => 1]);
        });
    }

    public function down(): void {}
};
```

- `\App\Models\Order::all()` loads the entire table into PHP memory and breaks as soon as `Order` adds a global scope or new cast in future commits.
- `warehouse_id` lacks a foreign key constraint and index.
- `$table->enum(...)` calcifies state values in SQL, and the empty `down()` makes rollback a no-op that lies to Laravel's migration tracker.

## Verification Checklist

- [ ] No already-merged migration file was modified or renamed.
- [ ] Every new migration defines a functional `down()` tested with `migrate:rollback` -> `migrate`.
- [ ] Schema changes and data backfills live in separate files, and zero `App\Models\*` classes are referenced inside `database/migrations/`.
- [ ] Zero `$table->enum()` columns exist; enum-backed fields use bounded `string` columns.
- [ ] Every foreign key has an explicit `constrained()` policy (`restrictOnDelete` / `cascadeOnDelete` / `nullOnDelete`), and filtered/sorted query columns have matching single or composite indexes.
- [ ] Alterations on large existing tables follow expand/contract safety and include lock-impact notes.
