---
name: laravel-payments
description: >-
  Enforces secure, idempotent payment processing in Laravel for Stripe, Paddle,
  Cashier, or direct gateway integrations: server-computed integer amounts,
  cryptographically verified webhooks as sole source of truth, deduplicated
  event IDs, locked enum state transitions, .env-only secrets, feature-flagged
  rollouts with go-live checklists, and fixture-based testing. Use when building
  checkouts, subscriptions, billing webhooks, refunds, or payment status flows.
  Triggers on Stripe, Paddle, Cashier, checkout sessions, payment webhooks,
  billing states, or refunds.
---

# Payments, Billing & Webhook Integrity

Treat every browser payment redirect as untrusted UI and every webhook delivery as potentially forged, duplicated, and out-of-order.

## Core Rules

### 1. Compute Every Amount & Plan Price Server-Side
- **Rule**: Derive line-item prices, quantities, discounts, taxes, and currency totals exclusively from server-side database or catalog definitions in integer minor units (`amount_cents`) — **never** accept a price, subtotal, or arbitrary gateway `price_id` directly from client input without allowlist lookup.
- **Why**: Any amount or unvalidated price identifier read from a request body lets a buyer purchase an annual enterprise tier for `100` cents via DevTools.

### 2. Verified Provider Webhooks Are the Sole Source of Truth
- **Rule**:
  - Use checkout return URLs (`/billing/return?session_id=...`) strictly to render a pending/confirmation UI — **never** fulfill an order, provision seats, or mark an invoice `Paid` on the browser redirect.
  - Advance payment state **only** inside a webhook endpoint protected by the provider's cryptographic signature verification middleware (e.g., Cashier's `VerifyWebhookSignature` or SDK raw-payload signature validation).
- **Why**: Customers close mobile tabs before redirect completion, while attackers can hit `/billing/return` directly without ever completing payment.

### 3. Record Provider `event_id`s for Strict Webhook Idempotency
- **Rule**: Persist every handled webhook's unique provider `event_id` (`evt_...`) in a dedicated `webhook_events` table with a `UNIQUE` constraint inside the same `DB::transaction()` that updates local state. If the `event_id` already exists, short-circuit and return `200 OK`.
- **Why**: Payment gateways retry webhooks aggressively on network blips and allow manual dashboard replays; without `event_id` deduplication, one charge credits a wallet or ships physical inventory twice.

```php
<?php

declare(strict_types=1);

namespace App\Actions\Billing;

use App\Enums\PaymentStatus;
use App\Events\PaymentCaptured;
use App\Models\Payment;
use App\Models\WebhookEvent;
use Illuminate\Support\Facades\DB;

final readonly class HandlePaymentSucceededWebhookAction
{
    public function __invoke(string $providerEventId, string $providerIntentId, int $capturedCents): void
    {
        DB::transaction(function () use ($providerEventId, $providerIntentId, $capturedCents): void {
            $alreadyProcessed = WebhookEvent::query()
                ->where('provider_event_id', $providerEventId)
                ->exists();

            if ($alreadyProcessed) {
                return;
            }

            $payment = Payment::query()
                ->where('provider_intent_id', $providerIntentId)
                ->lockForUpdate()
                ->firstOrFail();

            WebhookEvent::query()->create([
                'provider' => 'stripe',
                'provider_event_id' => $providerEventId,
                'processed_at' => now(),
            ]);

            if (! $payment->status->canTransitionTo(PaymentStatus::Paid)) {
                return;
            }

            if ($capturedCents !== $payment->expected_amount_cents) {
                throw new \DomainException("Captured amount {$capturedCents} mismatches expected {$payment->expected_amount_cents}.");
            }

            $payment->update([
                'status' => PaymentStatus::Paid,
                'paid_at' => now(),
            ]);

            PaymentCaptured::dispatch($payment->id);
        });
    }
}
```

### 4. Guard Out-of-Order Events With a Locked Backed Enum
- **Rule**: Model local payment state as a small `string`-backed enum (`Pending`, `Authorized`, `Paid`, `Failed`, `Refunded`) and guard transitions with `lockForUpdate()` + `canTransitionTo()`. If a delayed `created` or `processing` webhook arrives *after* `Paid`, ignore the backward transition cleanly and return `200`.
- **Why**: Gateways do not guarantee strict chronological delivery; an unguarded `$payment->update(['status' => $mappedStatus])` overwrites `Paid` back to `Pending` when webhooks arrive out of order.

### 5. Secrets Live in `.env` → `config/services.php` Only
- **Rule**: Load API keys and webhook signing secrets exclusively from `.env` mapped through `config/services.php` (or Cashier's `config/cashier.php`) — never commit test/live keys, never store gateway secrets in unencrypted admin database forms, and never log webhook signing headers or payment method tokens.
- **Why**: Admin-editable payment secrets turn a read-only SQL leak or admin XSS bug into total merchant account compromise.

### 6. Ship Behind a Default-Off Feature Flag With a Go-Live Checklist
- **Rule**: Gate new checkout flows, pricing tiers, or gateways behind a feature flag (`config('features.checkout_enabled', false)` or `laravel/pennant`) defaulting to **off**. Enable production payments as a separate operational step only after verifying:
  1. Live publishable, secret, and webhook signing keys are set and `config:cache` reflects them.
  2. Provider webhook endpoint is registered for the exact event allowlist over HTTPS.
  3. Refund, failure, and cancellation webhooks transition local state cleanly.
  4. Jurisdiction-required legal, refund-policy, and commercial/trade-disclosure pages are published.
- **Why**: Decoupling code deployment from payment activation prevents half-configured live keys or unregistered webhooks from accepting real customer charges prematurely.

### 7. Test With Signed Provider Fixtures — Never Real Cards
- **Rule**: Exercise checkout and webhook flows in Pest using signed JSON webhook fixtures (computing valid test HMAC headers against a test signing secret) and `Http::fake()` under `Http::preventStrayRequests()`, plus local end-to-end smoke checks via provider CLIs (`stripe listen` / `stripe trigger`). Never use real cards in any automated or manual test.
- **Why**: Signed fixture tests deterministically prove signature rejection, replay idempotency, and out-of-order state guards in CI milliseconds.

## Anti-Patterns

```php
// BAD: Trusts client amount, marks order paid on GET redirect, no webhook signature or idempotency
public function checkoutSuccess(Request $request, Order $order)
{
    $order->update([
        'paid_cents' => $request->query('amount'),
        'status' => 'paid',
    ]);

    FulfillOrderJob::dispatch($order);

    return view('checkout.thanks');
}
```

## Verification Checklist

- [ ] Checkout amounts and price IDs are resolved 100% server-side in integer minor units.
- [ ] Success/cancel redirect controllers never mutate payment or fulfillment status.
- [ ] Webhook routes verify cryptographic signatures against `$request->getContent()` before parsing JSON.
- [ ] Webhook handlers record unique `provider_event_id` rows atomically and guard enum transitions under `lockForUpdate()`.
- [ ] All gateway credentials resolve via `config/*` from `.env`, and new payment flows are gated behind a default-off feature flag.
- [ ] Pest tests cover valid signed webhooks, forged signatures (`401`/`403`), duplicate `event_id` replays, and out-of-order events.
