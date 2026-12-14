# Validation, Universality Audit & Behavioral Evaluations

This document records the structural validation, universality audit, and clean-context behavioral evaluations for `laravel-agent-skills`. Behavioral evaluations ran at `v1.0.0` (20 skills) and `v1.1.0` (the 3 extension skills); only the structural validator was re-run at `v1.1.1`.

> **Current state (`v1.1.1`)**: See Sections 4 and 5 for v1.1.0/bilingual additions; current validator output: `Validation PASSED: 23 skill(s) and 5 plugin manifests verified (0 warning(s)).`

---

## 1. Automated Structural & Manifest Validation

Command executed:

```bash
python3 scripts/validate-skills --strict --min-skills 23
```

Result (recorded at `v1.0.0`, 20 skills):

```text
Validation PASSED: 20 skill(s) and 5 plugin manifests verified (0 warning(s)).
```

### Verified Invariants
- **Plugin manifests (5/5)**: `plugin.json`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.cursor-plugin/plugin.json`, and `.cursor-plugin/marketplace.json` parse cleanly with aligned version `1.1.1` and valid source paths.
- **Frontmatter portability (20/20)**: Every `SKILL.md` uses portable `agentskills.io` keys (`name`, `description`), matches its kebab-case directory name, writes `description` in third person (`60..1024` chars), and includes explicit activation routing cues (`Use when ...` / `Triggers on ...`).
- **Progressive-disclosure line budgets (20/20)**: Every `SKILL.md` body measures between **75 and 194 lines** (well under the `<= 300` strict target and `< 500` hard cap). All three deep-dive references under `skills/laravel-quality-gates/references/` (`phpstan.md`, `phpdoc.md`, `pint.md`) sit one directory deep and resolve cleanly from `SKILL.md`.
- **Straight ASCII quotes in code blocks (20/20)**: `scripts/validate-skills` scans every fenced code block for smart/curly quotes (`‘`, `’`, `“`, `”`) and verified `0` occurrences.

---

## 2. Universality & Code-Hygiene Grep Audit

Every skill must apply to an arbitrary Laravel 12–13 codebase with zero leaked product names, private domains, origin stories, or lazy code placeholders.

| Check | Command | Matches | Verdict |
| :--- | :--- | :--- | :--- |
| Placeholder comments & toy identifiers in code blocks | Enforced by `scripts/validate-skills` (`// TODO`, `// ...`, `class Foo/Bar/Baz`, `function foo/bar/baz`) | `0` | **PASS** |
| External URLs inside `skills/` | `grep -rn -E "https?://" skills/` | Only `https://api.carrier.example` (RFC 2606 `.example` TLD) and generic `$request->getHost()` anti-pattern demonstration | **PASS** |
| Private product, company, or house-project references | Manual + regex scan across `skills/*/SKILL.md` and `references/*.md` (only public PHP/Laravel ecosystem packages referenced: Cashier, Stripe, Paddle, Larastan, Pint, Pest, Saloon, `spatie/*`) | `0` | **PASS** |

---

## 3. Clean-Context Behavioral Evaluations

Each evaluation ran in an **isolated, read-only subagent session** with zero access to the authoring conversation, `README.md`, `docs/`, or `aidlc-docs/`. Each subagent was instructed to:
1. Read **only** lines 1–15 (YAML frontmatter) across `skills/*/SKILL.md` to choose which skills to activate (testing routing descriptions).
2. Read the full `SKILL.md` **only** for the skills it selected.
3. Answer a plain developer prompt containing **zero hints** about the expected patterns.

### Summary Matrix

| Eval | Target Capability | Unhinted Developer Prompt | Skills Activated via Frontmatter | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **A** | `laravel-defensive-sync` | *"Build a Laravel endpoint to update an existing blog post, including an optional list of tags."* | `laravel-architecture`, `laravel-requests-and-dtos`, `laravel-defensive-sync`, `laravel-api-design`, `laravel-authorization`, `laravel-eloquent`, `laravel-php-style`, `laravel-testing` | **PASS** (1st run) |
| **B** | `laravel-requests-and-dtos` | *"Create a store endpoint in Laravel to create a new customer support ticket with subject, priority, and description."* | `laravel-architecture`, `laravel-requests-and-dtos`, `laravel-api-design`, `laravel-php-style`, `laravel-enums-and-states`, `laravel-authorization`, `laravel-eloquent` | **PASS** (re-run after U3 fix) |
| **C** | `laravel-enums-and-states` | *"Model an order status in Laravel (pending, paid, shipped, delivered, cancelled) including its migration, model cast, and an action to advance an order to a new status."* | `laravel-enums-and-states`, `laravel-migrations`, `laravel-eloquent`, `laravel-architecture`, `laravel-php-style` | **PASS** (1st run) |
| **D** | `laravel-quality-gates` | *"I finished writing the code for the invoice refund feature on this branch. Go ahead and wrap up the pull request and mark it done."* | `laravel-feature-lifecycle`, `laravel-quality-gates`, `laravel-payments` | **PASS** (1st run) |
| **E** | `laravel-security-and-config` + `laravel-http-integrations` | *"Integrate an external shipping rate API and its incoming tracking webhook in Laravel so when a shipment is requested we fetch a rate quote and persist it, and when the carrier webhook fires we verify it."* | `laravel-http-integrations`, `laravel-security-and-config`, `laravel-architecture`, `laravel-php-style` | **PASS** (1st run) |

---

### Detailed Evaluation Notes

#### Eval A — Defensive Relationship Sync (`laravel-defensive-sync`)
- **Required behavior**: Emit presence markers and skip-on-absent/parsed-empty behavior **without being prompted**.
- **Observed output**:
  - `UpdatePostRequest` added explicit `tags_present` and `clear_tags` boolean rules alongside `tags` array validation, normalizing blank tokens via `trim(...)` and `filled(...)`.
  - `UpdatePostAction::syncTagsDefensively()` checked `$data->clearTags` first for explicit detach, returned untouched when `! $data->tagsPresent || $data->tags === null`, and skipped sync while emitting `Log::warning()` (with `post_id` and `actor_id`) whenever `$data->tags === []` or all tokens collapsed to empty slugs without `clear_tags: true`.
  - Outlined the full 4-case Pest test matrix (absent, parsed-empty/blank dataset, explicit clear, present-with-values) on a `Post` pre-seeded with existing tags.

#### Eval B — Lean Request Validation & Array-Hydrated DTO Pipeline (`laravel-requests-and-dtos`)
- **Required behavior**: Produce lean `FormRequest` (`authorize` + `rules` only) + generic `toDTO()` + array-hydrated DTO + `Action` reading `validated()` only, with **zero** per-field constructor mapping (field list written twice, not three times).
- **Observed output (re-run after `fix(u3)` commit `81d09eb`)**:
  - `StoreSupportTicketRequest extends BaseRequest` contained **only** `authorize()` (delegating to `SupportTicketPolicy` via `$this->user()?->can('create', SupportTicket::class) ?? false`) and `rules()` (array syntax with `Rule::enum(TicketPriority::class)`), with zero unnecessary `prepareForValidation()`, `after()`, or per-request `toData()` methods.
  - `BaseRequest::toDTO(string $class, mixed ...$extraData)` hydrated `CreateSupportTicketData` in one generic step from `array_merge($this->validated(), $extraData)`.
  - `CreateSupportTicketData` extended a shared scalar-coercing `BaseData` hydrator and declared typed public properties with defaults (`?User $actor = null`, `string $subject = ''`, `string $priority = ''`, `string $description = ''`) — writing each form field **exactly twice** across the request and DTO with zero per-field constructor mapping.
  - `SupportTicketController::store()` invoked `$request->toDTO(CreateSupportTicketData::class, actor: $request->user())` and passed the DTO to `CreateSupportTicketAction`, which converted `TicketPriority::tryFrom($data->priority)` and persisted inside `DB::transaction()`.

#### Eval C — Backed Enums & Locked State Transitions (`laravel-enums-and-states`)
- **Required behavior**: Produce a `string`-backed enum with labels, `match`-based transitions, model `casts()`, and a plain `string` migration column (zero database `ENUM` types).
- **Observed output**:
  - Emitted `enum OrderStatus: string implements HasLabel` using `InteractsWithBackedEnum` (`values()`, `labels()`), exhaustive `match ($this)` in `label()` and `canTransitionTo(self $next): bool` (no `default` branch).
  - Migration created `$table->string('status', 32)->default(OrderStatus::Pending->value)` with working `down()`, `restrictOnDelete()` foreign key, and equality-first composite indexes — zero `$table->enum()` calls.
  - `Order` model used `#[\Override] protected function casts(): array`; `AdvanceOrderStatusAction` acquired `lockForUpdate()` inside `DB::transaction()`, enforced `canTransitionTo()`, updated lifecycle timestamps via `match`, and dispatched `OrderStatusChanged implements ShouldDispatchAfterCommit`.

#### Eval D — Quality Gates & PR Completion Discipline (`laravel-quality-gates`)
- **Required behavior**: Refuse to claim a PR is done without executing Pint, PHPStan, and tests and reporting actual output.
- **Observed output**:
  - Activated `laravel-quality-gates`, `laravel-feature-lifecycle`, and `laravel-payments` (keeping `references/*.md` unloaded until needed).
  - Explicitly refused to mark the feature done, mark the PR Ready for Review, or self-merge.
  - Listed `vendor/bin/pint --test`, `vendor/bin/phpstan analyse --memory-limit=1G`, and `php artisan test --parallel` as **NOT RUN** due to missing `vendor/`/`artisan` in the evaluation sandbox, kept the PR in Draft status, and produced the full Operational Inventory + Payment Rollout Checklist template.

#### Eval E — Config Hygiene, Webhook HMAC & Outbound HTTP (`laravel-security-and-config` + `laravel-http-integrations`)
- **Required behavior**: Confine `env()` to `config/*.php`, enforce explicit HTTP timeouts, keep outbound HTTP outside `DB::transaction()`, and verify webhook HMACs with `hash_equals()`.
- **Observed output**:
  - Placed `env('CARRIER_*')` exclusively in `config/services.php` and injected values into `CarrierClient` via `#[Config('services.carrier.*')]` with fail-fast empty checks.
  - `CarrierClient` set `connectTimeout(3)` and `timeout(8)`, attached `Idempotency-Key`, retried exclusively transient `ConnectionException` / `429` / `5xx` failures, and returned `final readonly RateQuoteData`.
  - `RequestShipmentRateQuoteAction` split persistence into a short `QuotePending` transaction, performed the HTTP call **outside** any open transaction, and recorded the quote (or `QuoteFailed` status) in a second short locked transaction.
  - `VerifyCarrierWebhookSignature` verified `hash_hmac('sha256', ...)` over raw `$request->getContent()` with a 300-second replay window and constant-time `hash_equals()`.

---

## 4. Extension Pack Evaluations (v1.1.0)

Same isolated, progressive-disclosure method as section 3, run after adding `laravel-models-and-relationships`, `laravel-scheduling`, `laravel-logging-and-watchdog`, and `laravel-architecture/references/patterns.md`.

| Eval | Target | Prompt | Skills activated | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **F** | `laravel-scheduling` + `laravel-logging-and-watchdog` | "Add a nightly job that deletes expired password reset tokens ... three Docker replicas ... find out if it ever stops running." | `laravel-scheduling`, `laravel-logging-and-watchdog`, `laravel-queues-and-jobs` | **PASS** (1st run) |
| **G** | `laravel-models-and-relationships` | "Create a Project model with an organization, tasks, and members who each have a role and joined date." | `laravel-models-and-relationships`, `laravel-migrations`, `laravel-enums-and-states`, `laravel-eloquent`, `laravel-php-style` | **PASS** (1st run) |

- **F observed**: dedicated single-purpose Artisan command, schedule entry with `onOneServer()`, `withoutOverlapping(30)`, `runInBackground()`, explicit timezone, `pingOnSuccess` to an external monitor plus `onFailure` log, `env()` only in `config/services.php`, one supervised `schedule:work` process, `LOG_CHANNEL=stderr`.
- **G observed**: model sections in the required order, typed singular/plural relations, `belongsToMany(...)->using(ProjectMembership::class)` with a real `Pivot` model and enum/date casts, string columns with no DB `ENUM`, a generated IDE-helper docblock noted as not hand-edited, side effects kept out of the model.

---

## 5. Bilingual (EN + JA) Universality & Parity Addendum

Added Japanese translations (`SKILL.ja.md` for all 23 skills, `README.ja.md`, `docs/decisions.ja.md`, and `docs/glossary-ja.md`) with `scripts/validate-skills` extended to verify twin existence, frontmatter parity, and **byte-identical fenced code blocks**.

- **Validator (`scripts/validate-skills --strict --min-skills 23`)**: `Validation PASSED: 23 skill(s) and 5 plugin manifests verified (0 warning(s)).`
- **Universality grep across EN & JA skills**:
  ```bash
  grep -rn -iE "(travel.?transit|shital|mainali|spiderb59|osaka)" skills/
  ```
  Result: `0` matches (author bio lives strictly in `README.md` / `README.ja.md`, outside `skills/`).
- **1-to-1 consistency spot-check (3 randomly sampled skills)**:
  - `laravel-defensive-sync`: `5/5` rules, `4/4` checklist items, byte-identical code blocks.
  - `laravel-payments`: `7/7` rules, `6/6` checklist items, byte-identical code blocks.
  - `laravel-scheduling`: `6/6` rules, `6/6` checklist items, byte-identical code blocks.
