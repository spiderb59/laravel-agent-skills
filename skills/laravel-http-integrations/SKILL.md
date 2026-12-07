---
name: laravel-http-integrations
description: >-
  Enforces resilient outbound HTTP integrations in Laravel: dedicated typed
  gateway/client classes configured via config('services.*'), mandatory
  connectTimeout() and timeout(), keeping HTTP calls outside DB::transaction(),
  idempotent selective retries, domain exception mapping, and
  Http::preventStrayRequests() fixture tests. Use when calling external REST or
  webhook APIs, building SDK wrappers, or testing third-party HTTP calls.
  Triggers on Http:: facade, Saloon, external API clients, third-party
  webhooks, API timeouts, or retry logic.
---

# Outbound HTTP Integrations & Third-Party Gateways

External network calls fail, stall, and change schemas independently of your deploy cycle. Isolate every third-party API behind a typed gateway with hard timeouts and zero open database locks.

## Core Rules

### 1. Wrap Every Upstream API in a Typed Client Class
- **Rule**: Encapsulate each external vendor inside a dedicated client class (e.g., `App\Integrations\Carrier\CarrierClient`, or a Saloon connector) configured strictly from `config('services.<vendor>')` (never `env()`). Accept typed parameters/DTOs, return `final readonly` response DTOs, and translate upstream errors into domain exceptions — never pass raw vendor associative arrays back to Controllers or Actions.
- **Why**: Scattering `Http::withToken(...)->post('https://...')` across Actions duplicates auth headers and forces a multi-file hunt whenever a vendor renames a JSON field.

```php
<?php

declare(strict_types=1);

namespace App\Integrations\Carrier;

use App\Integrations\Carrier\Data\LabelQuoteData;
use App\Integrations\Carrier\Exceptions\CarrierUnavailableException;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\PendingRequest;
use Illuminate\Support\Facades\Http;

final readonly class CarrierClient
{
    public function __construct(
        private string $baseUrl,
        private string $apiToken,
    ) {
        if ($this->apiToken === '') {
            throw new \RuntimeException('Missing services.carrier.api_token configuration.');
        }
    }

    public function quoteLabel(string $postalCode, int $weightGrams): LabelQuoteData
    {
        try {
            $response = $this->request()->get('/v2/quotes', [
                'destination_postal_code' => $postalCode,
                'weight_grams' => $weightGrams,
            ]);
        } catch (ConnectionException $exception) {
            throw new CarrierUnavailableException('Carrier quote request timed out.', previous: $exception);
        }

        if ($response->serverError() || $response->status() === 429) {
            throw new CarrierUnavailableException("Carrier returned HTTP {$response->status()}.");
        }

        $response->throw();

        return new LabelQuoteData(
            rateId: (string) $response->json('data.rate_id'),
            amountCents: (int) $response->json('data.amount_cents'),
            currency: (string) $response->json('data.currency'),
        );
    }

    private function request(): PendingRequest
    {
        return Http::baseUrl($this->baseUrl)
            ->withToken($this->apiToken)
            ->acceptJson()
            ->connectTimeout(3)
            ->timeout(8);
    }
}
```

### 2. Set Explicit `connectTimeout()` and `timeout()` on Every Call
- **Rule**: Configure both `connectTimeout()` (typically `2–3` seconds) and `timeout()` (typically `5–15` seconds) on every `PendingRequest` or `Http::macro`.
- **Why**: Without explicit bounds, a slow upstream vendor holds PHP-FPM workers or queue workers hostage for 30+ seconds per call, cascading a vendor slowdown into a full site outage.

### 3. Never Hold a `DB::transaction()` Open Across Network I/O
- **Rule**: Never execute an outbound HTTP request inside `DB::transaction()`. Instead:
  1. Persist the local intent/record in a `Pending` state and commit the short transaction.
  2. Perform the external HTTP call outside any database transaction (ideally inside a queued job for non-blocking flows).
  3. Open a second short transaction to transition the record to `Completed` or `Failed`.
- **Why**: Holding a transaction open during an 8-second HTTP call pins a pooled database connection and holds row/index locks across unrelated traffic, causing deadlocks and connection starvation.

### 4. Retry Only Idempotent Requests & Transient Failures
- **Rule**: Attach `->retry(...)` **only** to naturally idempotent methods (`GET`, `HEAD`, `PUT`, `DELETE`) or `POST` requests carrying a deterministic `Idempotency-Key` header. Supply a `when:` closure so retries fire **only** on `ConnectionException`, `429`, or `5xx` responses (`throw: false`), never on `400`, `401`, `403`, or `422`.
- **Why**: Blind `->retry(3, 200)` on a non-idempotent `POST /charges` or `POST /shipments` creates duplicate shipments on network read timeouts and wastes 3x quota retrying deterministic `422` validation errors.

```php
$response = $this->request()
    ->withHeaders(['Idempotency-Key' => "shipment-label-{$shipmentId}"])
    ->retry(
        times: 3,
        sleepMilliseconds: 250,
        when: static fn (\Throwable $e): bool => $e instanceof ConnectionException,
        throw: false,
    )
    ->post('/v2/labels', $payload);
```

### 5. Test Every Client Path Under `Http::preventStrayRequests()`
- **Rule**: Enable `Http::preventStrayRequests()` in test setup and test every client method with `Http::fake()` fixtures covering: `200` valid payload, `422` client rejection, `429`/`503` upstream failure, and `ConnectionException` timeout (`Http::failedConnection()`).
- **Why**: Untested `500` and timeout branches are the exact paths executed first during a real third-party incident.

## Anti-Patterns

```php
// BAD: Outbound HTTP inside DB::transaction(), runtime env(), no timeout, blind retry on POST
DB::transaction(function () use ($order): void {
    $order->lockForUpdate();

    $res = Http::withToken(env('CARRIER_KEY'))
        ->retry(3, 500)
        ->post('https://api.carrier.example/v2/labels', ['order_id' => $order->id])
        ->json();

    $order->update(['tracking_number' => $res['tracking']]);
});
```

- `DB::transaction()` + `lockForUpdate()` stays open for up to `3 × 30s = 90s` if the carrier stalls.
- `env('CARRIER_KEY')` breaks under `config:cache`, `POST` without `Idempotency-Key` buys three shipping labels on read timeout, and `$res['tracking']` throws an undefined-key error when the body shape changes.

## Verification Checklist

- [ ] External API calls live inside a dedicated Client/Connector class reading credentials from `config('services.*')` (bound cleanly in a ServiceProvider).
- [ ] Every `Http` request defines explicit `connectTimeout()` and `timeout()` values.
- [ ] Zero outbound HTTP calls execute inside an open `DB::transaction()` closure.
- [ ] Retries apply only to idempotent calls (or requests sending an `Idempotency-Key`) and filter exclusively for transient network / `5xx` / `429` failures.
- [ ] Client methods return typed `final readonly` DTOs, and Pest tests exercise `2xx`, `4xx`, `5xx`, and `Http::failedConnection()` under `Http::preventStrayRequests()`.
