---
name: laravel-php-style
description: >-
  Enforces modern PHP 8.3 and version-gated PHP 8.4 language conventions across
  Laravel 12-13 applications: strict_types, constructor promotion, full type
  signatures, typed constants, #[Override], backed enums, exhaustive match,
  first-class callables, readonly classes, and PHP attributes. Use when writing,
  refactoring, or reviewing any PHP file in a Laravel project. Triggers on new
  classes, value objects, DTOs, services, PHP 8.3/8.4 upgrades, or code cleanup.
---

# PHP 8.3+ Language Style for Laravel

Baseline target is **PHP 8.3 on Laravel 12–13**. Features introduced in **PHP 8.4** or **Laravel 13** must only be emitted after confirming the project's `composer.json` constraint supports them.

## Core Rules

### 1. `declare(strict_types=1);` in Every PHP File
- **Rule**: Place `declare(strict_types=1);` immediately after `<?php` in every PHP file — classes, migrations, config files, routes, and Pest test files.
- **Why**: Without strict types, PHP coerces `"42sku"` to `42`, `null` to `""`, and `0` to `false` across function boundaries, hiding type bugs until corrupted values hit storage.

### 2. Constructor Promotion & Complete Native Types
- **Rule**: Use constructor property promotion and declare explicit types on every property, parameter, and return value (`void`, `never`, `?Type`, union types). Drop PHPDoc when native types express the full contract.
- **Why**: Untyped boundaries force static analyzers to fall back on `mixed`, allowing invalid payloads through unchecked.

```php
<?php

declare(strict_types=1);

namespace App\Domain\Billing;

use Brick\Money\Money;

final readonly class LineItemTotal
{
    public const int MAX_QUANTITY = 1_000;

    public function __construct(
        public string $sku,
        public int $quantity,
        public Money $unitPrice,
    ) {
        if ($this->quantity < 1 || $this->quantity > self::MAX_QUANTITY) {
            throw new \InvalidArgumentException("Quantity {$this->quantity} is out of bounds.");
        }
    }

    public function subtotal(): Money
    {
        return $this->unitPrice->multipliedBy($this->quantity);
    }
}
```

### 3. Typed Class Constants & `#[\Override]` (PHP 8.3+)
- **Rule**: Declare explicit types on every class/interface/enum constant (`public const string VERSION = 'v1';`). Mark every method overriding a parent class method with `#[\Override]`.
- **Why**: Typed constants block accidental type widening in child classes; `#[\Override]` turns an upstream parent method rename into an immediate compile-time error instead of silently leaving dead code behind.

```php
<?php

declare(strict_types=1);

namespace App\Notifications;

use Illuminate\Notifications\Notification;

final class InvoiceOverdueNotification extends Notification
{
    private const string QUEUE_NAME = 'notifications';

    #[\Override]
    public function viaQueues(): array
    {
        return ['mail' => self::QUEUE_NAME];
    }
}
```

### 4. Exhaustive `match` Over `switch` and `if-elseif` Chains
- **Rule**: Replace `switch` statements and multi-branch value comparisons with `match`. Omit `default` when matching over a backed enum so new cases force explicit handling.
- **Why**: `switch` uses loose `==` comparison and silently falls through missing `break` statements; `match` uses strict `===`, returns a value directly, and throws `UnhandledMatchError` on forgotten cases.

```php
$feeRate = match ($tier) {
    PlanTier::Starter => '0.029',
    PlanTier::Growth => '0.024',
    PlanTier::Enterprise => '0.018',
};
```

### 5. First-Class Callables Over String or Array Callables
- **Rule**: Pass callables using first-class callable syntax (`$this->normalize(...)`, ` trim(...)`) instead of `[$this, 'normalize']` or `'trim'`.
- **Why**: First-class callables preserve static analysis type inference, jump-to-definition, and automated IDE symbol renames.

```php
$slugs = $titles
    ->map(Str::slug(...))
    ->filter($this->isReservedSlug(...))
    ->values();
```

### 6. `final readonly` Classes for Value Objects, Events & Small Code-Built DTOs
- **Rule**: Declare Value Objects, domain Events, and small code-built DTOs (`<= 5` fields, never form-hydrated) as `final readonly class` rather than repeating `readonly` per property. Form-backed DTOs hydrated from `validated()` via a shared array-hydrating base class are `final class` with typed public defaults (see `laravel-requests-and-dtos`).
- **Why**: Class-level `readonly` prevents future edits from accidentally adding a mutable state property to an object meant to be value-immutable.

### 7. Native PHP Attributes for Framework Metadata
- **Rule**: Prefer native attributes over scattered provider registrations where Laravel supports them — e.g., `#[CurrentUser]`, `#[Config('services.stripe.secret')]`, `#[AsCommand]` / console signature attributes, and on **Laravel 13+** model attributes (`#[ScopedBy]`, `#[ObservedBy]`, `#[Fillable]`, `#[Hidden]`).
- **Why**: Keeps wiring visible on the class itself instead of hiding side-effect registrations inside a bloated `AppServiceProvider::boot()`.

## Caveats & Version-Gated Syntax

### Named Arguments Are Call-Site Clarity, Not Public Contract
- Use named arguments freely when calling your own constructors, DTOs in tests, or functions with boolean/nullable flags (`createPresignedUrl(path: $key, expiresInMinutes: 15)`).
- Do **not** design shared library interfaces that require callers to use named arguments, and keep parameter names stable on public APIs — renaming a parameter breaks external callers using named arguments. Add `@no-named-arguments` in PHPDoc on internal variadic or transitional signatures.

### PHP 8.4+ Only: Property Hooks & Asymmetric Visibility
Check `composer.json` for `"php": "^8.4"` (or higher) before using either feature:
- **Asymmetric visibility** (`public private(set) CarbonImmutable $publishedAt`) is appropriate on mutable domain entities that expose read state while restricting mutation to class methods.
- **Property hooks** (`get` / `set`) must remain pure, O(1), and side-effect-free (e.g., trimming a string on `set`). **Never** execute database queries, HTTP requests, cache lookups, or event dispatches inside a property hook, and **never** combine property hooks with `readonly` (PHP forbids `readonly` on hooked properties).

## Anti-Patterns

```php
// BAD: Missing strict_types, untyped constant, loose switch, string callable
class DiscountCalculator
{
    const CAP = 5000;

    public function apply(array $amounts, $type)
    {
        $clean = array_map('intval', $amounts);

        switch ($type) {
            case 'seasonal':
                $rate = 0.10;
                break;
            case 'vip':
                $rate = 0.20;
        }

        return min(self::CAP, (int) round(array_sum($clean) * ($rate ?? 0)));
    }
}
```

```php
// GOOD: Strict types, typed constant, enum input, exhaustive match, first-class callable
<?php

declare(strict_types=1);

namespace App\Domain\Pricing;

final readonly class DiscountCalculator
{
    private const int MAX_DISCOUNT_CENTS = 5_000;

    /**
     * @param  list<int>  $lineItemCents
     */
    public function apply(array $lineItemCents, DiscountKind $kind): int
    {
        $positiveAmounts = array_filter($lineItemCents, $this->isPositive(...));

        $basisPoints = match ($kind) {
            DiscountKind::Seasonal => 1_000,
            DiscountKind::Vip => 2_000,
        };

        $rawDiscount = intdiv(array_sum($positiveAmounts) * $basisPoints, 10_000);

        return min(self::MAX_DISCOUNT_CENTS, $rawDiscount);
    }

    private function isPositive(int $cents): bool
    {
        return $cents > 0;
    }
}
```

## Verification Checklist

- [ ] Every touched `.php` file starts with `<?php` followed by `declare(strict_types=1);`.
- [ ] Every class constant, property, parameter, and return signature carries an explicit native type.
- [ ] Methods overriding parent implementations carry `#[\Override]`.
- [ ] No new `switch` statements or string/array callables (`[$this, 'method']`) were introduced where `match` or `method(...)` fits.
- [ ] Any PHP 8.4 (`private(set)`, property hooks) or Laravel 13 (`#[Fillable]`, `#[ObservedBy]`) syntax matches the version constraints in `composer.json`.
