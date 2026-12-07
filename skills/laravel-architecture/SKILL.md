---
name: laravel-architecture
description: >-
  Defines Laravel application architecture: the Controller -> FormRequest ->
  DTO -> Action -> Resource request pipeline, 7-verb CRUD vs invokable
  controllers, one-way Action -> Service dependency boundaries, Contracts,
  Service Providers, Concerns traits, Strategy managers, Eloquent without
  pass-through repositories, after-commit event discipline, and CQRS-lite. Use
  when designing features, creating controllers, actions, services, contracts,
  providers, traits, strategies, events, or deciding folder structure. Triggers
  on new endpoints, refactoring fat controllers/models, interfaces/contracts,
  service providers, traits, strategy pattern, repositories, or modularizing app/.
---

# Application Architecture

Keep HTTP transport, business orchestration, and side effects separated by clear, one-way boundaries without introducing speculative abstraction layers.

## Core Rules

### 1. The Default Request Pipeline
- **Rule**: Route write requests through `Controller → FormRequest → Input DTO → Action → Resource (or Redirect)`. Route complex reads through `Controller → FormRequest → Query → Resource`.
- **Why**: Each layer owns one concern — HTTP validation in `FormRequest`, typed transport in the `DTO`, transactional domain work in the `Action`, and presentation shaping in the `Resource`.

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Api\V1;

use App\Actions\Booking\ConfirmBookingAction;
use App\Data\Booking\ConfirmBookingData;
use App\Http\Requests\Booking\ConfirmBookingRequest;
use App\Http\Resources\BookingResource;
use App\Models\Booking;

final class ConfirmBookingController
{
    public function __invoke(
        ConfirmBookingRequest $request,
        Booking $booking,
        ConfirmBookingAction $confirmBooking,
    ): BookingResource {
        $dto = $request->toDTO(ConfirmBookingData::class, actor: $request->user(), booking: $booking);
        $confirmed = $confirmBooking($dto);

        return new BookingResource($confirmed);
    }
}
```

### 2. Controllers: 7 CRUD Verbs or Invokable Single-Action
- **Rule**: Resource controllers implement **at most** the 7 standard verbs (`index`, `create`, `store`, `show`, `edit`, `update`, `destroy`). Any non-CRUD operation (`confirm`, `refund`, `archive`, `export`) becomes either a new sub-resource controller (`BookingConfirmationController@store`) or an invokable single-action controller (`ConfirmBookingController`). A controller method receives input, invokes **one** Action (or Query), and returns a response.
- **Why**: Custom verbs turn controllers into 800-line procedural scripts with ten constructor dependencies of which each route uses two.

### 3. Action vs. Service: Strict One-Way Call Graph
- **Rule**: Enforce a strict one-way dependency graph: `Controller → Action → Service`.
  - **Actions** (`final readonly` invokable classes) execute **one business use case**, own the `DB::transaction()` boundary, and dispatch after-commit events or queued jobs.
  - **Services** provide reusable domain calculations or stateless mechanics (tax calculation, slug generation, gateway protocol adapters). Services **never** call Actions, **never** open workflow transactions, and **never** dispatch events or jobs.
- **Why**: Bi-directional calls between Services and Actions create nested transactions and hidden side effects that fire twice when code is reused.

```php
<?php

declare(strict_types=1);

namespace App\Actions\Booking;

use App\Data\Booking\ConfirmBookingData;
use App\Enums\BookingStatus;
use App\Events\BookingConfirmed;
use App\Models\Booking;
use App\Services\Pricing\TaxCalculator;
use Illuminate\Support\Facades\DB;

final readonly class ConfirmBookingAction
{
    public function __construct(
        private TaxCalculator $taxCalculator,
    ) {}

    public function __invoke(ConfirmBookingData $data): Booking
    {
        return DB::transaction(function () use ($data): Booking {
            $booking = Booking::query()->lockForUpdate()->findOrFail($data->booking->id);

            $taxCents = $this->taxCalculator->calculate($booking->subtotal_cents, $data->billingCountry);

            $booking->update([
                'status' => BookingStatus::Confirmed,
                'tax_cents' => $taxCents,
                'total_cents' => $booking->subtotal_cents + $taxCents,
                'confirmed_by_id' => $data->actor->id,
                'confirmed_at' => now(),
            ]);

            BookingConfirmed::dispatch($booking->id);

            return $booking->load(['guest', 'room']);
        });
    }
}
```

### 4. Eloquent Is Already the Repository (Plus Contracts, Providers, Traits & Strategy)
- **Rule**: Do **not** wrap single Eloquent models in pass-through `OrderRepositoryInterface` / `EloquentOrderRepository` classes; a repository earns its place **only** for multi-source persistence returning DTOs or an explicitly framework-free domain core. Apply the same YAGNI discipline to Contracts (interfaces only at real external/driver/test seams, named as capabilities like `ChargePayment`), Service Providers (`register()` binds only; `boot()` wires only; zero business logic), `Concerns` Traits (cohesive state/behavior only; never hide service dependencies), and Strategy resolvers (two or more real runtime drivers behind a Manager/resolver). Load **[references/patterns.md](references/patterns.md)** whenever designing or reviewing any of these five building blocks.
- **Why**: Pass-through repositories and single-implementation interfaces double every signature, cripple eager loading, and add ceremony without creating a useful seam.

### 5. Default `app/` Until Scale Demands `Domains/`
- **Rule**: Use standard `app/` organization (`app/Actions/`, `app/Data/`, `app/Queries/`, `app/Services/`, `app/Models/`) by default. Adopt a `src/Domains/<Context>/` layout only on large, multi-team, long-lived applications with distinct bounded contexts.
- **Why**: Splitting a small or medium codebase into twelve domain directories early scatters three-file features across deeply nested namespaces without reducing coupling.

### 6. Events Are for Multi-Reactor After-Commit Side Effects Only
- **Rule**: Dispatch domain events **only** when multiple independent listeners react to a committed fact, and mark those events `implements ShouldDispatchAfterCommit`. Listeners **react, never decide**: they enqueue notifications, webhooks, or projections, and never validate or mutate the primary aggregate's state decision. When only a single side effect exists, dispatch that queued Job or Notification directly from the Action.
- **Why**: Using synchronous events as hidden control flow makes transactions impossible to trace from the Action and triggers external side effects even when a later step rolls the transaction back.

```php
<?php

declare(strict_types=1);

namespace App\Events;

use Illuminate\Contracts\Events\ShouldDispatchAfterCommit;
use Illuminate\Foundation\Events\Dispatchable;

final readonly class BookingConfirmed implements ShouldDispatchAfterCommit
{
    use Dispatchable;

    public function __construct(
        public int $bookingId,
    ) {}
}
```

### 7. CQRS-Lite by Default; Event Sourcing Only on Measurable Need
- **Rule**: Separate write `Actions` from complex read `Queries` (dedicated query classes returning paginated models or read DTOs for dashboards and reports). Do **not** introduce command buses, full CQRS read-database projections, or event sourcing unless a concrete requirement demands immutable temporal replay or regulated event auditability.
- **Why**: Write transactions care about locking and invariants while read screens care about joins and projections; separating them solves 95% of read/write friction without event-store operational complexity.

## Anti-Patterns

```php
// BAD: Custom verb stuffed onto resource controller, DB transaction + queries + mail inside controller
class OrderController extends Controller
{
    public function refund(Request $request, int $id, RefundService $service)
    {
        $order = $this->orderRepository->find($id);
        DB::beginTransaction();
        $service->issueGatewayRefund($order, $request->input('amount'));
        $order->update(['status' => 'refunded']);
        Mail::to($order->customer_email)->send(new OrderRefundedMail($order));
        DB::commit();

        return response()->json($order);
    }
}
```

- Custom `refund` verb bloats `OrderController` instead of living in `RefundOrderController` (invokable) or `OrderRefundController@store`.
- Raw `$request->input()` bypasses `FormRequest` + DTO typing.
- `EloquentOrderRepository` adds indirection without value.
- Outbound gateway call and synchronous mail run **inside** an open manual DB transaction, and raw `$order` is serialized without a `JsonResource`.

## Verification Checklist

- [ ] Resource controllers expose only standard 7 CRUD methods; custom operations use invokable or sub-resource controllers.
- [ ] Controller methods contain no `DB::transaction()`, no Eloquent write calls, and invoke at most one `Action` (or read `Query`).
- [ ] Dependencies flow strictly `Controller → Action → Service`; no Service imports or invokes an Action or dispatches events/jobs.
- [ ] No pass-through Eloquent repository interfaces/classes were created.
- [ ] Every newly introduced domain Event implements `ShouldDispatchAfterCommit` and carries scalar IDs or immutable data rather than mutable workflow control.
