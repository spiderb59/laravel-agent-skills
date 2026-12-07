---
name: laravel-models-and-relationships
description: >-
  Enforces Eloquent model anatomy, member ordering, and relationship design in
  Laravel: strict class section order (IDE-helper docblock, traits, $fillable,
  casts(), relationships, local scopes, small helpers), typed singular/plural
  Relation methods without business logic, custom Pivot models via ->using(),
  withDefault() and Through-relation discipline, Concerns traits, and observer
  boundaries. Use when creating, refactoring, or reviewing Eloquent models,
  relationships, pivot tables, model traits, or observers. Triggers on Eloquent
  model structure, BelongsTo/HasMany/BelongsToMany, custom Pivot models,
  hasManyThrough, model traits, or model observers.
---

# Eloquent Model Anatomy & Relationship Discipline

Keep Eloquent models predictable data-and-relationship definitions — never dumping grounds for cross-aggregate transactions, outbound HTTP calls, or transactional emails.

## Core Rules

### 1. Strict Top-to-Bottom Model Section Order
- **Rule**: Declare every Eloquent model's contents in this exact top-to-bottom sequence, with nothing else added by default:
  1. **Class docblock** — human class summary (if any) followed by the committed `barryvdh/laravel-ide-helper` block; see [Model PHPDoc via IDE Helper](../laravel-quality-gates/references/phpdoc.md#2-models-generated-docblocks-via-ide-helper).
  2. **Used traits** — `HasFactory`, `SoftDeletes`, and cohesive `App\Models\Concerns\*` traits.
  3. **`$fillable`** — explicit mass-assignment whitelist.
  4. **`casts()`** — `protected function casts(): array`.
  5. **Relationships** — typed `Relation` methods.
  6. **Local scopes** — reusable query filters.
  7. **Small single-model helpers** — pure predicates or formatting helpers (`isOverdue(): bool`).
- **Why**: Uniform ordering lets any developer or agent scan a 300-line model and locate casts, relations, or scopes immediately without hunting past ad-hoc methods.

### 2. Multi-Model Writes & Side Effects Belong in Actions, Never Models
- **Rule**: Any behavior that mutates another aggregate, opens `DB::transaction()`, dispatches mail/notifications, or calls an external API lives in an **Action** (`laravel-architecture`), never on a model method. Model helpers read only `$this`'s own attributes or perform trivial single-column state checks.
- **Why**: Hiding mail sends, gateway calls, or cross-table writes inside `$order->complete()` turns innocent factory setups and data migrations into live side-effect triggers.

### 3. Typed, Pure Relationship Methods With Singular/Plural Naming
- **Rule**:
  - Every relationship declares an explicit native return type (`BelongsTo`, `HasOne`, `HasMany`, `BelongsToMany`, `MorphTo`, `MorphMany`, `HasOneThrough`, `HasManyThrough`) plus generic PHPDoc (`@return HasMany<OrderLine, $this>`).
  - Name to-one relations **singular** (`author()`, `organization()`, `latestInvoice()`) and to-many relations **plural** (`lines()`, `tags()`, `auditEntries()`).
  - Keep method bodies strictly to the relation factory call plus static schema/ordering constraints (`->orderBy('position')`, `->withTimestamps()`) — **never** read `auth()`, `request()`, session state, or branch on runtime business rules inside a relationship definition.
- **Why**: Relationship methods must work identically in HTTP requests, queue workers, Artisan commands, and eager-loading closures where `auth()->user()` and `request()` are `null`.

```php
<?php

declare(strict_types=1);

namespace App\Models;

use App\Enums\ProjectStatus;
use App\Models\Concerns\HasArchivableScope;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;
use Illuminate\Database\Eloquent\Relations\HasMany;

/**
 * Customer delivery workspace owned by a single organization.
 *
 * @property int $id
 * @property int $organization_id
 * @property int|null $lead_user_id
 * @property string $name
 * @property ProjectStatus $status
 * @property \Carbon\CarbonImmutable|null $archived_at
 * @property-read Organization $organization
 * @property-read User $lead
 * @property-read \Illuminate\Database\Eloquent\Collection<int, Task> $tasks
 * @method static Builder<static> active()
 */
final class Project extends Model
{
    use HasArchivableScope;
    use HasFactory;

    protected $fillable = [
        'organization_id',
        'lead_user_id',
        'name',
        'status',
        'archived_at',
    ];

    /**
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'status' => ProjectStatus::class,
            'archived_at' => 'immutable_datetime',
        ];
    }

    /**
     * @return BelongsTo<Organization, $this>
     */
    public function organization(): BelongsTo
    {
        return $this->belongsTo(Organization::class);
    }

    /**
     * @return BelongsTo<User, $this>
     */
    public function lead(): BelongsTo
    {
        return $this->belongsTo(User::class, 'lead_user_id')->withDefault([
            'name' => 'Unassigned',
        ]);
    }

    /**
     * @return HasMany<Task, $this>
     */
    public function tasks(): HasMany
    {
        return $this->hasMany(Task::class)->orderBy('position');
    }

    /**
     * @return BelongsToMany<User, $this, ProjectMembership>
     */
    public function members(): BelongsToMany
    {
        return $this->belongsToMany(User::class, 'project_memberships')
            ->using(ProjectMembership::class)
            ->withPivot(['role', 'joined_at'])
            ->withTimestamps();
    }

    /**
     * @param  Builder<self>  $query
     * @return Builder<self>
     */
    public function scopeActive(Builder $query): Builder
    {
        return $query->where('status', ProjectStatus::Active)->whereNull('archived_at');
    }

    public function isArchived(): bool
    {
        return $this->archived_at !== null;
    }
}
```

### 4. Custom `Pivot` Models Whenever a Join Table Has Attributes or Lifecycle
- **Rule**: Reserve bare `belongsToMany()` for pure two-key join tables (`post_tag`). As soon as a join table carries domain columns (`role`, `quantity_allocated`, `joined_at`), casts, or lifecycle hooks, define a dedicated model extending `Illuminate\Database\Eloquent\Relations\Pivot` and wire it via `->using(ProjectMembership::class)->withPivot([...])`.
- **Why**: Without a typed `Pivot` class, `$user->pivot->role` returns raw uncast strings and domain invariants on memberships scatter as untyped `syncWithPivotValues()` arrays.

### 5. `withDefault()` & `Through` Relationships Only Where Honest
- **Rule**:
  - Add `->withDefault([...])` on optional `belongsTo` relations rendered directly in presentation views so templates avoid null-chains, **never** on relations whose nullability controls authorization or billing logic.
  - Use `hasOneThrough` / `hasManyThrough` only when the intermediate table is the genuine relational path (`Organization -> Project -> Task`) — never as a workaround for a missing direct foreign key when child ownership can move independently of the intermediate model.
- **Why**: `withDefault()` returns an unsaved ghost `Model` instance (`$project->lead->exists === false`), which silently corrupts checks shaped like `if ($project->lead)` instead of `if ($project->lead_user_id !== null)`.

### 6. Split Large Models With Cohesive `Concerns` Traits
- **Rule**: When a model accumulates orthogonal capabilities (media attachments, full-text search, audit activity, status scopes), extract one trait per cohesive concern under `App\Models\Concerns\*`. Traits may encapsulate state/scopes on the model, **never** hidden container calls (`app(SomeService::class)`); see [Architectural Patterns — Traits](../laravel-architecture/references/patterns.md#3-traits).
- **Why**: Keeps models readable while obeying the rule that anything requiring an injected service belongs in an Action or collaborator class, not a trait.

### 7. Global Scopes for Hard Boundaries Only; Observers for Single-Model Hooks Only
- **Rule**:
  - Apply global scopes **only** for invariant security/tenancy boundaries (e.g., strict row-level tenant isolation). Any filter a report, admin view, or job might legitimately bypass (`active`, `published`, `verified`) must be a **local scope** or **Query class**.
  - Restrict Model Observers strictly to single-model internal attribute hooks (e.g., stamping `public_id = (string) Str::ulid()` on `creating`). Multi-model writes, notifications, webhooks, and job dispatches go in the **Action** or `ShouldDispatchAfterCommit` event listeners.
- **Why**: Side-effecting `updated` observers fire silently during CLI backfills, test factories, and unrelated column updates, causing surprise production emails and recursive save loops.

## Anti-Patterns

```php
// BAD: Untyped plural to-one name, auth() inside relationship, HTTP + mail inside model method
class Order extends Model
{
    public function customers()
    {
        return $this->belongsTo(Customer::class)->where('tenant_id', auth()->user()->tenant_id);
    }

    public function ship(string $trackingNumber): void
    {
        DB::transaction(function () use ($trackingNumber): void {
            $this->update(['tracking_number' => $trackingNumber, 'status' => 'shipped']);
            Http::post('https://api.carrier.example/notify', ['tracking' => $trackingNumber]);
            Mail::to($this->customers->email)->send(new OrderShippedMail($this));
        });
    }
}
```

- `customers()` is named plural for a `belongsTo` and crashes with `Attempt to read property "tenant_id" on null` inside queue workers where `auth()->user()` is `null`.
- `ship()` embeds a transaction, an outbound HTTP request, and synchronous mail directly inside the Eloquent model.

## Verification Checklist

- [ ] Touched models follow the canonical order: docblock → traits → `$fillable` → `casts()` → relationships → local scopes → small helpers.
- [ ] Model docblocks are generated and current via `php artisan ide-helper:models --write` (zero hand-edited `@property` lines).
- [ ] Every relationship declares a native `Relation` return type, generic PHPDoc, singular (to-one) or plural (to-many) naming, and zero `auth()`/`request()` reads.
- [ ] Join tables carrying extra attributes or casts use a dedicated `extends Pivot` class attached with `->using(...)`.
- [ ] Zero model methods or observers open transactions, call external APIs, or send mail/notifications.
