---
name: laravel-authorization
description: >-
  Enforces server-side authorization across Laravel routes, FormRequests, and
  Actions: Model Policies for resource rules, Gates for non-model abilities,
  scoped route bindings, anti-IDOR ownership checks on persisted models rather
  than client payloads, and role-by-route test matrices. Use when protecting
  endpoints, writing Policies or Gates, checking tenant/user ownership, or
  testing permissions. Triggers on Policies, Gates, 403 authorization, role
  checks, multi-tenant access control, or route protection.
---

# Server-Side Authorization & Access Control

Hiding a button in Blade, Vue, or React — or omitting an action URL from a `JsonResource` — is presentation, not authorization. Every restricted read and write must enforce permissions server-side before executing domain logic.

## Core Rules

### 1. Policies for Models, Gates for Non-Model Capabilities, Middleware Only for Coarse Perimeters
- **Rule**:
  - Put model-centric authorization inside dedicated Policy classes (`InvoicePolicy`, bound via convention or `#[UsePolicy(InvoicePolicy::class)]`).
  - Put model-free capabilities (`view-financial-reports`, `impersonate-users`) in named `Gate::define()` definitions.
  - Reserve role/permission middleware strictly for broad route-group boundaries (e.g., gating `/admin/*` to staff accounts), never as a substitute for resource-level Policy checks.
- **Why**: Scattering `$user->isAdmin()` or `$user->id === $post->author_id` across controllers and Actions guarantees divergent permission rules when requirements change.

```php
<?php

declare(strict_types=1);

namespace App\Policies;

use App\Enums\InvoiceStatus;
use App\Enums\MembershipRole;
use App\Models\Invoice;
use App\Models\User;

final class InvoicePolicy
{
    public function view(User $user, Invoice $invoice): bool
    {
        return $user->belongsToOrganization($invoice->organization_id);
    }

    public function refund(User $user, Invoice $invoice): bool
    {
        return $user->hasOrganizationRole($invoice->organization_id, [
            MembershipRole::Owner,
            MembershipRole::BillingAdmin,
        ]) && $invoice->status === InvoiceStatus::Paid;
    }
}
```

### 2. Delegate Authorization at the Request Boundary
- **Rule**:
  - On endpoints backed by a `FormRequest`, delegate `FormRequest::authorize()` to the Policy (`$this->user()?->can('refund', $this->route('invoice')) ?? false`).
  - On `GET` or `DELETE` endpoints without a `FormRequest`, attach `->can('view', 'invoice')` on the route definition or invoke `Gate::authorize('view', $invoice)` as the first line of the controller.
- **Why**: Rejecting unauthorized callers before `toData()` or the Action runs prevents partial side effects and guarantees uniform `403 Forbidden` responses.

### 3. Name Abilities as Domain Verbs on Resources
- **Rule**: Name Policy methods after the business capability (`viewAny`, `view`, `create`, `update`, `delete`, `publish`, `refund`, `archive`), never after actor titles (`isManager`, `canAdmin`).
- **Why**: Roles change frequently (e.g., adding a `FinanceAuditor` role); verb-named abilities confine role changes to the Policy without touching a single controller or route.

### 4. Never Authorize Against Client-Supplied Identifiers (Anti-IDOR)
- **Rule**:
  - Always authorize against the **persisted route-bound model** loaded from the database, and enable `->scopeBindings()` on nested routes (`/organizations/{organization}/projects/{project}`) so child IDs belonging to a different parent `404` automatically.
  - When a create/update payload references a foreign key (`project_id`, `folder_id`), load that target model from the database and authorize the acting user against it (`Gate::authorize('attachDocument', $project)`) — **never** trust a `tenant_id` or `organization_id` sent in the request body.
- **Why**: Authenticating a user (`auth` middleware) without verifying resource ownership lets any logged-in user enumerate or mutate another customer's records by changing an integer ID.

```php
// routes/api.php
Route::middleware(['auth:sanctum'])->prefix('v1')->scopeBindings()->group(function (): void {
    Route::get('/organizations/{organization}/invoices/{invoice}', ShowInvoiceController::class)
        ->can('view', 'invoice');

    Route::post('/organizations/{organization}/invoices/{invoice}/refunds', RefundInvoiceController::class);
});
```

### 5. Role-by-Route Permission Matrix Tests
- **Rule**: Every restricted endpoint ships with a Pest dataset test covering every relevant actor state: unauthenticated guest (`401` or login redirect), authenticated user from a different organization/owner (`403` or scoped `404`), under-privileged member in the same organization (`403`), and each authorized role (`200` / `201` / `204`).
- **Why**: Testing only that an owner succeeds never proves that a viewer or cross-tenant attacker is blocked.

```php
dataset('unauthorized_invoice_refund_actors', [
    'same-org viewer' => fn (Organization $org): User => User::factory()->memberOf($org, MembershipRole::Viewer)->create(),
    'other-org owner' => fn (Organization $org): User => User::factory()->memberOf(Organization::factory()->create(), MembershipRole::Owner)->create(),
]);

it('forbids unauthorized users from refunding a paid invoice', function (Closure $makeActor): void {
    $organization = Organization::factory()->create();
    $invoice = Invoice::factory()->for($organization)->paid()->create();
    $actor = $makeActor($organization);

    $this->actingAs($actor)
        ->postJson("/api/v1/organizations/{$organization->id}/invoices/{$invoice->id}/refunds", [
            'reason' => 'Duplicate charge',
        ])
        ->assertForbidden();
})->with('unauthorized_invoice_refund_actors');
```

## Anti-Patterns

```php
// BAD: Trusts client-supplied organization_id and checks raw role string in controller
public function store(Request $request)
{
    if ($request->user()->role !== 'admin' && $request->input('organization_id') !== $request->user()->org_id) {
        abort(403);
    }

    return Project::create($request->all());
}
```

- Inline role string bypasses Policies and breaks as soon as multi-organization memberships or custom roles exist.
- Loose `!==` comparison between string request input (`"42"`) and integer `org_id` (`42`) evaluates `true` even when matching, or allows type-juggling bugs when strict checks are absent.

## Verification Checklist

- [ ] Every restricted endpoint enforces a Policy or Gate server-side (via `FormRequest::authorize()`, `->can()` route middleware, or `Gate::authorize()`).
- [ ] Nested resource routes use `scopeBindings()` so child models cannot be fetched across parent boundaries.
- [ ] Foreign keys submitted in request bodies (`project_id`, `assignee_id`) are verified for tenant/user access against persisted rows.
- [ ] Policy methods are named after domain verbs rather than role names.
- [ ] Pest tests verify guest (`401`), cross-tenant (`403`/`404`), under-privileged role (`403`), and permitted role (`2xx`) outcomes for every restricted route.
