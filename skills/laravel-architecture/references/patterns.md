# Architectural Building-Block Patterns

Rules for deciding when Contracts, Service Providers, Traits, Strategy resolvers, and Repositories earn their place — and when they are speculative ceremony.

---

## 1. Contracts (Interfaces)

- **Write an interface only at a genuine seam**: external third-party services, swappable runtime drivers, or an I/O boundary automated tests must fake cleanly. **One implementation with no planned seam = no interface.** Ceremony is not architecture.
- **Name contracts as capabilities, never implementations**: name the business action (`ChargePayment`, `RenderInvoicePdf`, `ResolveTaxJurisdiction`), never `StripeServiceInterface`, `InvoicePdfServiceContract`, or `IOrderRepository`.
- **Depend exclusively on the contract**: once a boundary earns a contract, every Action, Job, and Controller outside the Service Provider type-hints the contract, never the concrete adapter.

```php
<?php

declare(strict_types=1);

namespace App\Contracts\Billing;

use App\Data\Billing\ChargeResultData;

interface ChargePayment
{
    public function charge(int $amountCents, string $currency, string $paymentToken, string $idempotencyKey): ChargeResultData;
}
```

---

## 2. Service Providers

- **`register()` binds and configures ONLY**: call `$this->app->bind()`, `$this->app->singleton()`, `$this->app->when()`, and `mergeConfigFrom()`. **Never** register routes, attach event listeners, run database queries, or eagerly resolve services (`$this->app->make(...)`) inside `register()` before other providers have registered.
- **`boot()` wires framework hooks**: register event listeners, model observers, Gates/Policies, `RateLimiter::for()`, view composers, or package routes inside `boot()`. **Business logic never lives in a Service Provider.**
- **One focused provider per area & deferred loading**: group related bindings in one domain provider (`BillingServiceProvider`) rather than stuffing 40 bindings into `AppServiceProvider`. Prefer Laravel's contextual binding (`$this->app->when(ExportReportJob::class)->needs(Filesystem::class)->give(...)`) over scattered `if` branches, and implement `DeferrableProvider` for heavy, rarely resolved SDK clients so every HTTP request does not pay their boot cost.

```php
<?php

declare(strict_types=1);

namespace App\Providers;

use App\Contracts\Billing\ChargePayment;
use App\Integrations\Stripe\StripePaymentCharger;
use Illuminate\Contracts\Support\DeferrableProvider;
use Illuminate\Support\ServiceProvider;

final class BillingServiceProvider extends ServiceProvider implements DeferrableProvider
{
    #[\Override]
    public function register(): void
    {
        $this->app->singleton(ChargePayment::class, static fn (): ChargePayment => new StripePaymentCharger(
            secretKey: (string) config('services.stripe.secret'),
        ));
    }

    /**
     * @return list<class-string>
     */
    public function provides(): array
    {
        return [ChargePayment::class];
    }
}
```

---

## 3. Traits

- **One cohesive behavior + its own state**: a trait shares **one** focused capability across classes (e.g., `InteractsWithBackedEnum`, `HasPublicUlid`, `HasArchivableScope`, `HasMediaAttachments`) and lives in a `Concerns` namespace right beside its owner (`App\Models\Concerns\*`, `App\Enums\Concerns\*`).
- **Traits must never hide service dependencies**: if a behavior requires calling an external service, repository, or Action (leading to hidden `app(TaxCalculator::class)` service-locator calls inside trait methods), **it is not a trait** — make it an `Action` or a collaborator class injected via constructor composition.
- **Explicit collision resolution & trait ceiling**: if two traits define the same method name, resolve the conflict explicitly with `insteadof` / `as` — never leave behavior to `use` statement ordering. Accumulating more than **~5 behavior traits** on a single class is a design smell signaling that a dedicated collaborator class should be extracted.

---

## 4. Strategy Pattern

- **When Strategy is real**: one capability contract backed by **two or more real, interchangeable algorithms** selected at runtime (payment gateways per region, carrier rate calculators, dynamic pricing engines, export formatters).
- **Centralize selection in `config` + a Manager/Resolver**: put driver selection inside `Illuminate\Support\Manager` (or a small factory/resolver bound once in a Service Provider) driven by `config/*.php` or explicit domain attributes. Call sites depend only on the strategy contract (or typed resolver), never re-implementing `match ($driver)` / `if-elseif` selection trees.

```php
<?php

declare(strict_types=1);

namespace App\Services\Shipping;

use App\Contracts\Shipping\ShippingRateCalculator;
use Illuminate\Support\Manager;

final class ShippingCalculatorManager extends Manager
{
    public function getDefaultDriver(): string
    {
        return (string) $this->config->get('services.shipping.default_driver', 'domestic_table');
    }

    public function createDomesticTableDriver(): ShippingRateCalculator
    {
        return new TableRateShippingCalculator;
    }

    public function createCarrierLiveDriver(): ShippingRateCalculator
    {
        return $this->container->make(LiveCarrierShippingCalculator::class);
    }
}
```

### Strategy Anti-Patterns
- A `StrategyInterface` + `StrategyFactory` built around **one** concrete implementation ("in case we switch later" — YAGNI).
- Copy-pasting `if ($tenant->country === 'JP') { ... } elseif ...` across three Actions instead of resolving the strategy once.
- Strategy implementations calling `request()->input(...)` or `auth()->user()` instead of accepting explicit typed arguments on the contract method.

---

## 5. Repository Decision Rule

**Eloquent IS the repository.**

- **When a repository class is justified**:
  1. Aggregating or reconciling **multi-source / non-Eloquent persistence** (e.g., combining Elasticsearch + Redis + SQL) and returning framework-free DTOs.
  2. Isolating persistence behind an explicitly **framework-free domain core** where Eloquent models are forbidden by team architecture tests.
- **Failure mode of pass-through Eloquent repositories**: A class like `EloquentOrderRepository` wrapping a single Eloquent model one-method-per-query (`findById()`, `findPendingByUser()`, `updateStatus()`) is pure duplication. It doubles every signature across interface + class, forces callers to either lose eager-loading (`with()`) or leak query flags (`bool $withLines = false`) into method arguments, and produces mock-heavy tests that verify nothing about whether the real SQL queries actually work.
