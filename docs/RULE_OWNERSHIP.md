# Rule Ownership (`RULE_OWNERSHIP.md`)

Every cross-cutting rule belongs to **exactly one** owning skill. Other skills may cross-reference the owning skill, but must not restate or redefine the rule. Known exceptions are listed under Follow-ups and are scheduled for trimming. This index covers rules that span or are referenced by multiple skills; single-skill rules live solely in their own `SKILL.md`.

| Rule (short) | Owner skill | Notes (cross-referenced by ...) |
| :--- | :--- | :--- |
| `declare(strict_types=1);`, native types, `final readonly` defaults | `laravel-php-style` | Cross-referenced by `laravel-architecture`, `laravel-requests-and-dtos`; demonstrated in code blocks across all skills |
| `Controller -> FormRequest -> DTO -> Action -> Resource` pipeline | `laravel-architecture` | Cross-referenced by `laravel-requests-and-dtos`, `laravel-api-design`, `laravel-models-and-relationships` |
| Action owns `DB::transaction()`; Services never open workflow transactions | `laravel-architecture` | Cross-referenced by `laravel-eloquent` (Rule 7), `laravel-models-and-relationships` (Rule 2); restated in `laravel-http-integrations` (Rule 3) |
| `ShouldDispatchAfterCommit` for events, jobs, and mail after DB writes | `laravel-architecture` | Cross-referenced by `laravel-enums-and-states` (Rule 6), `laravel-queues-and-jobs` (Rule 1), `laravel-notifications-and-mail` (Rule 1), `laravel-caching-and-locks` (Rule 5), `laravel-files-and-uploads` (Rule 5) |
| `FormRequest` (`authorize` + `rules`), `validated()` only, `toDTO()` array hydration | `laravel-requests-and-dtos` | Cross-referenced by `laravel-architecture` (Rule 1), `laravel-defensive-sync` (Rule 1), `laravel-authorization` (Rule 2), `laravel-api-design` (Rule 4) |
| Explicit `$fillable` whitelist (never `$guarded = []`) | `laravel-requests-and-dtos` | Cross-referenced by `laravel-models-and-relationships` (Rule 1) and `laravel-eloquent` (Rule 3) |
| `Rule::in()` / `Rule::enum()` allowlists on GET `filter` and `sort` | `laravel-requests-and-dtos` | Cross-referenced by `laravel-api-design` (Checklist) and `laravel-enums-and-states` (Rule 4) |
| String-backed enums, `canTransitionTo()` via `match`, `Rule::enum()` / `tryFrom()` | `laravel-enums-and-states` | Cross-referenced by `laravel-payments` (Rule 4) and `laravel-requests-and-dtos` (Rule 1) |
| Row-locked state transitions (`lockForUpdate()` or atomic conditional update) | `laravel-enums-and-states` | Cross-referenced by `laravel-architecture` (Rule 3), `laravel-payments` (Rule 4), `laravel-queues-and-jobs` (Rule 2) |
| Plain `string` migration columns for enum attributes (never `$table->enum()`) | `laravel-migrations` | Restated in `laravel-enums-and-states` (Rule 3) |
| `Model::shouldBeStrict()`, eager loading, `casts()` method, zero queries in views/resources | `laravel-eloquent` | Cross-referenced by `laravel-api-design` (Rule 2), `laravel-models-and-relationships` (Rule 1) |
| Local scopes vs. global scopes (multi-tenant hard boundaries only) | `laravel-eloquent` | Restated in `laravel-models-and-relationships` (Rule 7) |
| Model section order, typed pure relations, custom `Pivot`, `Concerns` traits, single-model Observers | `laravel-models-and-relationships` | Cross-references `laravel-architecture/references/patterns.md` (Traits) and `laravel-quality-gates/references/phpdoc.md` (IDE-helper) |
| Presence markers & skip-on-absent/parsed-empty for optional relation syncs | `laravel-defensive-sync` | Cross-referenced by `laravel-translatable-models` (Rule 3) and `laravel-requests-and-dtos` (Rule 4) |
| Policy/Gate delegation in `FormRequest::authorize()` and anti-IDOR route binding | `laravel-authorization` | Cross-referenced by `laravel-requests-and-dtos` (Rule 1) |
| `env()` confined strictly to `config/*.php` (use `config()` everywhere else) | `laravel-security-and-config` | Restated in `laravel-http-integrations` (Rule 1), `laravel-payments` (Rule 5); enforced by `laravel-testing` (Rule 3) |
| Raw-payload webhook HMAC verification (`hash_equals()`) | `laravel-security-and-config` | Cross-referenced by `laravel-payments` (Rule 2) |
| Named `RateLimiter::for()` policies on auth and API endpoints | `laravel-security-and-config` | Cross-referenced by `laravel-api-design` (Rule 6) |
| Redact secrets/PII from logs; log exceptions once at the handling boundary | `laravel-logging-and-watchdog` | Restated in `laravel-security-and-config` (Rule 5); cross-referenced by `laravel-payments` (Rule 5) |
| `JsonResource` (or output DTO) for every JSON response; never return raw models | `laravel-api-design` | Cross-referenced by `laravel-requests-and-dtos` (Rule 6), `laravel-architecture` (Anti-Patterns) |
| Outbound HTTP outside `DB::transaction()`, explicit timeouts, selective retries | `laravel-http-integrations` | Cross-referenced by `laravel-architecture` (Anti-Patterns) |
| `Http::preventStrayRequests()` and `Http::fake()` fixtures in tests | `laravel-testing` | Cross-referenced by `laravel-http-integrations` (Rule 5) and `laravel-payments` (Rule 7) |
| Schedule defined in `routes/console.php`, `onOneServer()` + `withoutOverlapping()`, `schedule:list` | `laravel-scheduling` | Restated in `laravel-queues-and-jobs` (Rule 6) |
| External dead-man's-switch pings (`pingOnSuccess`) and transition-only alerts | `laravel-logging-and-watchdog` | Cross-referenced by `laravel-scheduling` (Rule 5); transition-only alerts restated in `laravel-queues-and-jobs` (Rule 6) |
| Pint `--test`, PHPStan/Larastan, and Pest green before PR Ready / task completion | `laravel-quality-gates` | Cross-referenced by `laravel-feature-lifecycle` (Rule 5) and `laravel-testing` (Rule 5) |

## Follow-ups (not done)

Future cleanup PRs can trim the restated rules below down to one-line links pointing to their owning skill:

- `laravel-http-integrations` (Rule 3): trim transaction ownership restatement to a cross-reference to `laravel-architecture` (Rule 3).
- `laravel-enums-and-states` (Rule 3): trim the `$table->enum()` migration rationale to a cross-reference to `laravel-migrations` (Rule 4).
- `laravel-models-and-relationships` (Rule 7): trim the global-scope boundary explanation to a cross-reference to `laravel-eloquent` (Rule 4).
- `laravel-http-integrations` (Rule 1 & Anti-Patterns): trim the `env()` / `config:cache` explanation to a cross-reference to `laravel-security-and-config` (Rule 1).
- `laravel-payments` (Rule 5): trim the `env()` / `config:cache` and secret-logging explanation to a cross-reference to `laravel-security-and-config` (Rule 1).
- `laravel-security-and-config` (Rule 5): trim the log-redaction restatement to a cross-reference to `laravel-logging-and-watchdog` (Rule 4).
- `laravel-queues-and-jobs` (Rule 6): trim the `routes/console.php` / `onOneServer()` / `withoutOverlapping()` and transition-only alert prose to cross-references to `laravel-scheduling` (Rules 1, 3) and `laravel-logging-and-watchdog` (Rule 6).
