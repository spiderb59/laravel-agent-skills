---
name: laravel-security-and-config
description: >-
  Enforces Laravel configuration and application security baselines: confining
  env() strictly to config/*.php, parameterized raw SQL bindings, constant-time
  webhook HMAC and signed URL verification, XSS/open-redirect/SSRF defenses,
  secret redaction in logs and models, and named rate limiters. Use when reading
  config or secrets, writing raw SQL, verifying webhooks or signed links,
  redirecting users, fetching external URLs, or configuring rate limits.
  Triggers on env(), config/*.php, webhook signatures, whereRaw/DB::raw, signed
  routes, SSRF, open redirects, or RateLimiter.
---

# Security Baselines & Configuration Hygiene

Prevent production outages from cached null environment variables and block injection, forgery, and secret-leakage vectors at every trust boundary.

## Core Rules

### 1. Confine `env()` Strictly to `config/*.php`
- **Rule**: Call `env()` **exclusively** inside `config/*.php` files. Everywhere else (`app/`, `routes/`, `database/`, `resources/`), read typed values via `config('services.shipping.secret')` or `#[Config('services.shipping.secret')]`. Fail fast with a clear exception when required credentials are missing.
- **Why**: Production deployments run `php artisan config:cache`, after which Laravel stops loading `.env` and every runtime `env()` call outside `config/` silently returns `null`.

```php
// config/services.php
'carrier' => [
    'base_url' => env('CARRIER_BASE_URL', 'https://api.carrier.example'),
    'api_token' => env('CARRIER_API_TOKEN'),
    'webhook_secret' => env('CARRIER_WEBHOOK_SECRET'),
],
```

### 2. Parameterize Every Raw SQL Fragment
- **Rule**: Never interpolate PHP variables into `DB::raw()`, `selectRaw()`, `whereRaw()`, `havingRaw()`, or `orderByRaw()`. Pass dynamic values exclusively through parameter bindings (`?`) and validate dynamic SQL identifiers (column names, directions) against strict hardcoded `in_array(..., true)` allowlists.
- **Why**: String interpolation inside `*Raw()` methods bypasses PDO prepared statements completely, turning a single filter input into full database read/write SQL injection.

```php
// Safe: bound value parameter + allowlisted sort direction
$direction = in_array(strtolower($sortDir), ['asc', 'desc'], true) ? $sortDir : 'desc';

$products = Product::query()
    ->whereRaw('(price_cents - discount_cents) >= ?', [$minimumNetCents])
    ->orderBy('created_at', $direction)
    ->paginate(25);
```

### 3. Constant-Time Webhook HMAC & Signed URL Verification
- **Rule**:
  - Verify incoming third-party webhooks against the **raw request payload** (`$request->getContent()`) using `hash_equals($computedHmac, $signatureHeader)` (plus timestamp replay windows where provided) inside middleware before decoding or queuing work.
  - Protect unauthenticated action links (invitations, magic downloads, email confirmations) with `URL::temporarySignedRoute(...)` validated by `signed` middleware or `$request->hasValidSignature()`.
- **Why**: Standard `===` leaks signature length/prefix timing differences, and verifying `json_encode($request->all())` instead of `$request->getContent()` breaks valid signatures whenever key order or whitespace differs.

```php
<?php

declare(strict_types=1);

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

final class VerifyCarrierWebhookSignature
{
    public function handle(Request $request, Closure $next): Response
    {
        $secret = (string) config('services.carrier.webhook_secret');
        $provided = (string) $request->header('X-Carrier-Signature', '');

        if ($secret === '' || $provided === '') {
            abort(401, 'Missing webhook signature.');
        }

        $expected = hash_hmac('sha256', $request->getContent(), $secret);

        if (! hash_equals($expected, $provided)) {
            abort(401, 'Invalid webhook signature.');
        }

        return $next($request);
    }
}
```

### 4. Block XSS, Open Redirects & SSRF
- **Rule**:
  - **XSS**: Render user data with escaped `{{ $value }}` in Blade. Never use `{!! $html !!}` on user-supplied strings unless sanitized through an allowlist HTML sanitizer.
  - **Open Redirects**: Never pass a request parameter directly to `redirect()->to($request->query('next'))`. Use `redirect()->intended(route('dashboard'))` or verify the path starts with a single `/` (`str_starts_with($path, '/') && ! str_starts_with($path, '//')`).
  - **SSRF**: Before fetching any user-configured URL (custom webhooks, RSS feeds, avatar imports), require `https://`, resolve host IPs via `dns_get_record()` / `gethostbynamel()`, reject private/reserved/loopback/link-local ranges (`FILTER_FLAG_NO_PRIV_RANGE | FILTER_FLAG_NO_RES_RANGE`), and disable automatic cross-host redirects (`Http::withoutRedirecting()`).
- **Why**: Unchecked outbound URL fetches let attackers probe internal Redis/database ports or read cloud instance credentials from `169.254.169.254`.

### 5. Redact Secrets & Enforce Named Rate Limiters
- **Rule**:
  - Include tokens, hashes, and API keys in `$hidden` on models, never serialize full `$request->headers->all()` (`Authorization`, `Cookie`) or secret config values into `Log::*` calls, and document new keys with safe placeholders in `.env.example`.
  - Register named `RateLimiter::for(...)` definitions in `AppServiceProvider::boot()` for authentication, OTP, password reset, public search, and costly write endpoints, keying by both normalized identifier and `$request->ip()`.
- **Why**: Keying login or OTP throttles by IP alone fails behind shared NAT/proxies, while keying by email alone lets an attacker lock out a specific user or spray one password across thousands of accounts.

```php
RateLimiter::for('login', function (Request $request): array {
    $email = mb_strtolower(trim((string) $request->input('email')));

    return [
        Limit::perMinute(5)->by($email.'|'.$request->ip()),
        Limit::perMinute(30)->by((string) $request->ip()),
    ];
});
```

## Anti-Patterns

```php
// BAD: Runtime env() call, SQL string interpolation, open redirect, loose signature check
public function callback(Request $request)
{
    if ($request->header('X-Sig') == md5($request->getContent().env('WEBHOOK_KEY'))) {
        DB::statement("UPDATE shipments SET state = '{$request->input('state')}' WHERE ref = '{$request->input('ref')}'");
    }

    return redirect($request->query('return_url', '/'));
}
```

- `env('WEBHOOK_KEY')` evaluates to `null` under `config:cache`, reducing the hash secret to an empty string!
- Loose `==` enables PHP magic-hash (`0e...`) signature bypasses, raw SQL interpolation allows full SQL injection, and `redirect($request->query('return_url'))` hands phishing links a trusted domain redirect.

## Verification Checklist

- [ ] `grep -rn "env(" app/ routes/ database/ resources/` returns zero matches; all environment reads route through `config/*.php`.
- [ ] Every new `.env` variable has a matching `config/*.php` entry and a non-secret placeholder in `.env.example`.
- [ ] Zero variables are interpolated inside `DB::raw()`, `whereRaw()`, `selectRaw()`, or `orderByRaw()`.
- [ ] Webhook signature middleware compares `$request->getContent()` HMACs with `hash_equals()`.
- [ ] User-influenced redirects, Blade output, and user-supplied outbound URLs enforce open-redirect, XSS, and SSRF guards.
- [ ] Auth, OTP, password-reset, and public mutation endpoints carry explicit `throttle:<name>` middleware.
