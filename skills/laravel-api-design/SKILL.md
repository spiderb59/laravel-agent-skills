---
name: laravel-api-design
description: >-
  Enforces REST and JSON API design conventions in Laravel: JsonResource
  response shaping (never raw models), consistent data and error envelopes,
  bounded offset or cursor pagination, allowlisted filtering and sorting,
  /api/v1 URL versioning, accurate HTTP status codes, rate limiting, and
  query-free resources. Use when designing or reviewing JSON APIs, API
  controllers, JsonResources, pagination, or error handling. Triggers on REST
  API endpoints, JsonResource, API versioning, pagination, status codes, or API
  rate limiting.
---

# JSON API Design & Resource Contracts

Treat JSON responses as versioned public contracts: shape every payload explicitly, cap every list query, and never leak internal database schemas or lazy queries through resources.

## Core Rules

### 1. Shape Every Response Through `JsonResource` or an Output DTO
- **Rule**: Return a `JsonResource` (or `AnonymousResourceCollection` / typed output DTO resource) from every JSON endpoint — **never** return an Eloquent `Model`, `Collection`, or `$model->toArray()` directly. Format timestamps consistently as ISO-8601 strings (`toIso8601String()`).
- **Why**: Returning raw models couples external API consumers directly to database column renames and exposes newly added table columns automatically unless someone remembers `$hidden`.

```php
<?php

declare(strict_types=1);

namespace App\Http\Resources\V1;

use App\Models\Shipment;
use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

/**
 * @mixin Shipment
 */
final class ShipmentResource extends JsonResource
{
    /**
     * @return array<string, mixed>
     */
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->public_id,
            'status' => $this->status->value,
            'status_label' => $this->status->label(),
            'tracking_number' => $this->tracking_number,
            'items_count' => $this->whenCounted('items'),
            'order' => new OrderSummaryResource($this->whenLoaded('order')),
            'dispatched_at' => $this->dispatched_at?->toIso8601String(),
            'created_at' => $this->created_at?->toIso8601String(),
        ];
    }
}
```

### 2. Zero Database Queries Inside `JsonResource::toArray()`
- **Rule**: Guard every relationship inside `JsonResource` with `$this->whenLoaded('relation')` and every count/aggregate with `$this->whenCounted('relation')` / `$this->whenAggregated(...)`. Eager load required relations in the controller's Query or Action before constructing the resource.
- **Why**: Unconditional `$this->order` access inside a resource triggers silent N+1 queries across paginated collections (or crashes immediately under `Model::shouldBeStrict()`).

### 3. Consistent Response & Error Envelopes
- **Rule**: Keep Laravel's standard `data` / `links` / `meta` wrapper uniform across the entire API (do not call `withoutWrapping()` selectively on half your resources). Ensure `Accept: application/json` error responses share one predictable structure (`message`, `errors` on `422`, optional machine `code`) configured cleanly in `bootstrap/app.php` `withExceptions()`, without leaking SQL details or file paths when `APP_DEBUG=false`.
- **Why**: SDKs and frontend clients break when list endpoints return `{ data: [...] }`, single reads return unwrapped objects, and custom errors return `{ err: "..." }`.

### 4. Paginate Every Collection Endpoint (`cursorPaginate()` at Scale)
- **Rule**: Paginate every list endpoint and cap client-requested page sizes in the GET `FormRequest` (`'per_page' => ['sometimes', 'integer', 'min:1', 'max:100']`). Prefer `cursorPaginate()` for high-volume feeds, activity logs, and infinite scrolling; use `paginate()` where explicit page jumping (`?page=4`) is required.
- **Why**: Unbounded `->get()` endpoints work with 50 dev rows and exhaust PHP memory or time out once a customer accumulates 100,000 records.

### 5. URL-Prefix Versioning (`/api/v1`) From Day One
- **Rule**: Mount public, mobile, and third-party APIs under an explicit version prefix (`/api/v1/...`) with version-namespaced controllers and resources (`App\Http\Controllers\Api\V1`, `App\Http\Resources\V1`) while sharing underlying Actions and DTOs.
- **Why**: Adding `/v1` after external clients ship forces breaking URL migrations; versioning only the HTTP controller/resource layer lets `v1` and `v2` share the exact same domain Actions.

### 6. Accurate HTTP Status Codes & Named Rate Limiters
- **Rule**:
  - Emit accurate status codes: `200 OK` (reads/updates with body), `201 Created` (`store` endpoints — Laravel returns `201` automatically when a `JsonResource` wraps a `wasRecentlyCreated` model, or set `->response()->setStatusCode(201)`), `202 Accepted` (queued work), `204 No Content` (`response()->noContent()` on `destroy`), `401` (unauthenticated), `403` (unauthorized), `404` (missing/scoped out), `409` (state conflict), `422` (validation failure), `429` (throttled).
  - Attach named `RateLimiter::for('api', ...)` middleware to every API route group, separating tighter limits for anonymous/write endpoints from standard authenticated reads.
- **Why**: Returning `200 OK` with `{ "success": false, "error": "Not found" }` breaks HTTP caching, API gateways, retry clients, and observability metrics.

## Anti-Patterns

```php
// BAD: Unversioned route returning unbounded raw Eloquent models, 200 status on errors, unguarded relation access
public function index(Request $request)
{
    if (! $request->user()) {
        return response()->json(['success' => false, 'msg' => 'Login required'], 200);
    }

    return Shipment::with('order')->orderBy($request->get('sort', 'id'))->get();
}
```

- Unauthenticated request returns `200 OK` with ad-hoc keys instead of `401`.
- Raw `->get()` has no pagination limit, `$request->get('sort')` is unvalidated against an allowlist, and raw `Shipment` serialization exposes internal integer primary keys and foreign keys directly.

## Verification Checklist

- [ ] Every API controller method returns a `JsonResource`, resource collection, or `response()->noContent()` (`204`) — never a raw `Model` or `Collection`.
- [ ] All relations and counts inside `JsonResource::toArray()` use `whenLoaded()` / `whenCounted()`, and timestamps serialize via `toIso8601String()`.
- [ ] Collection endpoints paginate (`cursorPaginate` or `paginate`) with `per_page` capped at `<= 100`, and filter/sort inputs validate against `Rule::in()` / `Rule::enum()` allowlists.
- [ ] Public/external API routes live under `/api/v1` and carry a named `throttle:*` middleware.
- [ ] Feature tests assert exact HTTP status codes (`201`, `204`, `401`, `403`, `404`, `422`) and JSON structure contracts.
