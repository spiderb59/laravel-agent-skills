# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Added `docs/RULE_OWNERSHIP.md` mapping every cross-cutting rule to a single owning skill and tracking follow-up trim targets, linked from `README.md` and `README.ja.md`.

### Fixed

- Completed `docs/RULE_OWNERSHIP.md` follow-ups (including `laravel-http-integrations` Rule 3 and `laravel-security-and-config` Rule 5), matched every `Restated in` entry 1-to-1 with a follow-up, and documented the exception policy in the intro.
- Tightened the compatibility wording in `README.md` and `README.ja.md` to state format compatibility with `SKILL.md` agents and expected Claude Code / Cursor support without per-tool test claims.
- Clarified in `docs/evals.md` that behavioral evaluations ran at `v1.0.0` (20 skills) and `v1.1.0` (3 extension skills), with only the structural validator re-run at `v1.1.1`.

## [1.1.1] - 2026-12-14

### Fixed

- Updated `docs/evals.md` header, command example, and manifest version references to reflect 23 skills and `v1.1.1` while preserving the dated `v1.0.0` validator record.
- Fixed CI `push.branches` pattern in `.github/workflows/ci.yml` from `unit-**` to `unit/**` to match slash-delimited branch naming.

### Changed

- Softened compatibility wording in `README.md` and `README.ja.md` from "works out of the box" to format-compatible (`SKILL.md` Agent Skills standard), noting that per-tool testing is not yet recorded.

## [1.1.0] - 2026-12-07

### Added

- Added Japanese translations for all skills, README, and decisions doc.

- `laravel-models-and-relationships` skill: model section order, typed pure relationships, custom `Pivot` models, `withDefault()` and Through-relation discipline, `Concerns` traits, global scope and observer boundaries.
- `laravel-scheduling` skill: schedule as code, single-purpose commands, `onOneServer()` + `withoutOverlapping()`, explicit timezones, health pings, single cron line, and an operator runbook.
- `laravel-logging-and-watchdog` skill: stderr container logging, structured context, redaction, and a three-layer external watchdog (health endpoint, dead-man's switch, queue heartbeat).
- `laravel-architecture/references/patterns.md`: decision rules for contracts, providers, traits, strategy, and repository.
- `laravel-quality-gates/references/phpdoc.md`: new "Models" section standardising committed `barryvdh/laravel-ide-helper` docblocks.

## [1.0.0] - 2026-12-07

### Added

- **Foundation Skills (4)**:
  - `laravel-php-style` — PHP 8.3+ strict types, constructor promotion, typed constants, `#[\Override]`, `match`, first-class callables, `readonly` classes, and version-gated PHP 8.4 caveats.
  - `laravel-architecture` — `Controller → FormRequest → DTO → Action → Resource` pipeline, 7-verb CRUD vs. invokable controllers, one-way `Action → Service` graph, and `ShouldDispatchAfterCommit` events.
  - `laravel-requests-and-dtos` — Lean Policy-backed `FormRequest` (`authorize` + `rules`), generic `BaseRequest::toDTO()` array-hydrated DTOs from `validated()` only, mass-assignment safety, and allowlisted GET sort/filter requests.
  - `laravel-enums-and-states` — String-backed enums, `HasLabel` + helper trait, exhaustive `match` state transitions under `lockForUpdate()`, `Rule::enum()` / `tryFrom()`, and string migration columns.
- **Data, State & Sync Skills (5)**:
  - `laravel-eloquent` — `Model::shouldBeStrict()`, eager loading, zero queries in views/resources, `casts()`, `chunkById()` / `lazyById()`, `cursorPaginate()`, and typed `Relation` methods.
  - `laravel-migrations` — Immutable merged migrations, working `down()` rollbacks, separated DDL vs. data backfills, deliberate composite indexes, and large-table lock notes.
  - `laravel-defensive-sync` — Presence markers (`tags_present` / `clear_tags`), skip-and-warn guards on omitted or parsed-empty payloads, and the 4-case relationship sync test matrix.
  - `laravel-translatable-models` — Locale-independent hydration (`getTranslations()`), pinned admin/write locale middleware, explicit sync locales, and `name` + `slug` locale backfilling.
  - `laravel-caching-and-locks` — DTO/scalar caching (never live Eloquent models), versioned tenant-scoped keys, `Cache::flexible()` stampede protection, and atomic `Cache::lock()` guards.
- **Security, APIs & Integrations Skills (8)**:
  - `laravel-authorization` — Server-side Policies and Gates, `scopeBindings()` anti-IDOR checks against persisted models, and role-by-route permission test matrices.
  - `laravel-security-and-config` — `env()` confined to `config/*.php`, parameterized `*Raw()` SQL, constant-time `hash_equals()` webhook HMACs, signed URLs, XSS/open-redirect/SSRF guards, and named `RateLimiter` policies.
  - `laravel-api-design` — `JsonResource` output contracts, uniform envelopes, pagination caps, `/api/v1` URL versioning, accurate HTTP status codes, and query-free resources.
  - `laravel-http-integrations` — Typed external gateway clients, mandatory `connectTimeout()` and `timeout()`, keeping HTTP calls outside `DB::transaction()`, transient-only idempotent retries, and `Http::preventStrayRequests()` tests.
  - `laravel-payments` — Server-computed minor-unit pricing, verified idempotent webhooks (`provider_event_id` deduplication) as sole source of truth, locked enum transitions, default-off feature flags with go-live checklists, and signed fixture testing.
  - `laravel-queues-and-jobs` — Idempotent `ShouldQueue` + `ShouldDispatchAfterCommit` jobs, scalar/DTO payloads, `ShouldBeUnique`, progressive backoff + `failed()` handlers, `Bus::batch()`, and transition-only alerts.
  - `laravel-files-and-uploads` — Magic-byte `File::types()->max()` validation, UUID/hash keys on named `Storage` disks, private-by-default blobs with authorized or `temporaryUrl()` delivery, streaming, and after-commit cleanup.
  - `laravel-notifications-and-mail` — Queued after-commit `Mailable` and `Notification` classes, `HasLocalePreference`, canonical `route()` URLs, `shouldSend()` guards, and fake assertions.
- **Testing, Lifecycle & Quality Gate Skills (3 + 3 Reference Guides)**:
  - `laravel-testing` — Pest feature-first suites, framework-free `tests/Unit`, `Http::preventStrayRequests()`, `tests/Arch.php` boundary assertions, factories, datasets, and `--parallel` execution reporting.
  - `laravel-feature-lifecycle` — Pre-code design notes, red-green commit discipline, single-feature PRs with operational inventories, and independent human review gates.
  - `laravel-quality-gates` — Mandatory local execution of Pint, PHPStan/Larastan, and Pest before claiming done, backed by `references/phpstan.md`, `references/phpdoc.md`, and `references/pint.md`.
- **Cross-Agent Packaging, Governance & Verification**:
  - Root `plugin.json` (Antigravity / `agent-plugins.org`), `.claude-plugin/` (Claude Code), and `.cursor-plugin/` (Cursor) alongside `skills/<name>/SKILL.md` (`npx skills`, Laravel Boost `.ai/skills/`, GitHub Copilot, OpenAI Codex, Windsurf).
  - Documented architectural defaults and team overrides in `docs/decisions.md`.
  - Zero-dependency validator (`scripts/validate-skills`) and GitHub Actions CI workflow (`.github/workflows/ci.yml`).
  - Universality audit and 5 clean-context behavioral evaluation reports in `docs/evals.md`.
