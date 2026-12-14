English | [日本語](README.ja.md)

# Laravel Agent Skills

Universal, on-demand AI coding skills (`SKILL.md`) for **PHP 8.3+ and Laravel 12–13**.

Built for any Laravel codebase — SaaS applications, JSON APIs, e-commerce stores, and internal tools. Instead of loading a multi-thousand-line style guide into every prompt, coding agents read each skill's short routing description and load the full rule set only when working on that concern.

Format-compatible with agents that read the Agent Skills (`SKILL.md`) format (**Claude Code**, **Cursor**, **Antigravity**, **Laravel Boost**, **GitHub Copilot**, **OpenAI Codex**, **Windsurf**, and the **`npx skills`** CLI) — format-compatible; per-tool testing not yet recorded.

---

## Skill Catalog (23 Skills)

### Foundation

| Skill | Purpose |
| :--- | :--- |
| [`laravel-php-style`](skills/laravel-php-style/SKILL.md) | Strict types, constructor promotion, typed constants, `#[\Override]`, `match`, `readonly`, and PHP 8.4 hook caveats. |
| [`laravel-architecture`](skills/laravel-architecture/SKILL.md) | `Controller → FormRequest → DTO → Action → Resource` pipeline, one-way service calls, transaction ownership, after-commit events, plus contracts, providers, traits, strategy, and repository rules. |
| [`laravel-requests-and-dtos`](skills/laravel-requests-and-dtos/SKILL.md) | Lean `FormRequest` (`authorize` + `rules`), generic `toDTO()` array-hydrated DTOs, mass-assignment safety, and allowlisted GET filtering/sorting. |
| [`laravel-enums-and-states`](skills/laravel-enums-and-states/SKILL.md) | String-backed enums, labels, `match`-based state transitions under lock, validation rules, and string migration columns. |

### Data, State & Sync

| Skill | Purpose |
| :--- | :--- |
| [`laravel-eloquent`](skills/laravel-eloquent/SKILL.md) | Eloquent strict mode, eager loading, zero queries in views/resources, `casts()`, `chunkById()`, and relation return types. |
| [`laravel-models-and-relationships`](skills/laravel-models-and-relationships/SKILL.md) | Model section order, typed pure relationships, custom Pivot models, Concerns traits, scope and observer boundaries, committed IDE-helper docblocks. |
| [`laravel-migrations`](skills/laravel-migrations/SKILL.md) | Immutable merged migrations, working `down()` methods, separated schema vs. backfill migrations, index design, and lock notes. |
| [`laravel-defensive-sync`](skills/laravel-defensive-sync/SKILL.md) | Prevents accidental data deletion when optional relation fields (`tags`, `sync()`, `hasMany`, media) are omitted from requests. |
| [`laravel-translatable-models`](skills/laravel-translatable-models/SKILL.md) | Locale-independent hydration and sync safety for JSON-translated fields and tags so missing locales never wipe data. |
| [`laravel-caching-and-locks`](skills/laravel-caching-and-locks/SKILL.md) | DTO/array caching (never full Eloquent models), versioned keys, `Cache::flexible()` stampede protection, and atomic locks. |

### Security, APIs & Integrations

| Skill | Purpose |
| :--- | :--- |
| [`laravel-authorization`](skills/laravel-authorization/SKILL.md) | Server-side Policies and Gates, route-bound model checks (anti-IDOR), `FormRequest` delegation, and role-by-route test matrices. |
| [`laravel-security-and-config`](skills/laravel-security-and-config/SKILL.md) | `env()` confined to `config/*.php`, parameterized raw SQL, SSRF/open-redirect/XSS defenses, signed URLs, and rate limiters. |
| [`laravel-api-design`](skills/laravel-api-design/SKILL.md) | `JsonResource` response shaping, consistent error envelopes, pagination bounds, `/api/v1` versioning, and HTTP status semantics. |
| [`laravel-http-integrations`](skills/laravel-http-integrations/SKILL.md) | Typed external API clients, mandatory timeouts, keeping HTTP calls outside DB transactions, safe retries, and `Http::fake()` fixtures. |
| [`laravel-payments`](skills/laravel-payments/SKILL.md) | Server-computed pricing, verified idempotent webhooks as source of truth, enum payment states, feature-flagged rollouts, and test fixtures. |
| [`laravel-queues-and-jobs`](skills/laravel-queues-and-jobs/SKILL.md) | Idempotent `ShouldQueue` jobs, scalar/DTO payloads, unique locks, backoff + `failed()` context, and transition-only alerts. |
| [`laravel-scheduling`](skills/laravel-scheduling/SKILL.md) | Schedule as code, one command per entry, `onOneServer()` + `withoutOverlapping()`, explicit timezones, health pings, and a single cron line. |
| [`laravel-logging-and-watchdog`](skills/laravel-logging-and-watchdog/SKILL.md) | stderr logging for containers, structured context, no secrets in logs, plus health endpoint, dead-man's-switch, and queue heartbeat watchdog. |
| [`laravel-files-and-uploads`](skills/laravel-files-and-uploads/SKILL.md) | Server-side MIME validation, UUID paths on `Storage` disks, private-by-default blobs with signed/authorized downloads, and streaming. |
| [`laravel-notifications-and-mail`](skills/laravel-notifications-and-mail/SKILL.md) | Queued after-commit mail and notifications, explicit recipient locales (`HasLocalePreference`), canonical URLs, and fake assertions. |

### Testing, Lifecycle & Quality Gates

| Skill | Purpose |
| :--- | :--- |
| [`laravel-testing`](skills/laravel-testing/SKILL.md) | Pest feature-first testing, framework-free unit tests, `Http::preventStrayRequests()`, Pest Arch rules, factories, and datasets. |
| [`laravel-feature-lifecycle`](skills/laravel-feature-lifecycle/SKILL.md) | Pre-code design notes, red-green test history, single-concern PRs with schema/route/config inventories, and review discipline. |
| [`laravel-quality-gates`](skills/laravel-quality-gates/SKILL.md) | Mandatory local execution of Pint, PHPStan/Larastan (Level 9 new code, shrinking baseline), minimal accurate PHPDoc (including committed `ide-helper` model docblocks), and green tests. |

---

## Installation

### 1. Universal CLI (`npx skills`)

Install every skill — or cherry-pick individual skills — into your active agent directory (`.claude/skills/`, `.cursor/skills/`, `.agents/skills/`, `.github/skills/`):

```bash
# Install all skills into your project
npx skills add spiderb59/laravel-agent-skills

# Or install a specific skill
npx skills add spiderb59/laravel-agent-skills --skill laravel-defensive-sync
```

### 2. Laravel Boost (`.ai/skills/`)

Laravel Boost v2+ automatically discovers project skills placed under `.ai/skills/<skill-name>/SKILL.md`:

```bash
mkdir -p .ai/skills
git clone --depth 1 https://github.com/spiderb59/laravel-agent-skills.git /tmp/laravel-agent-skills
cp -R /tmp/laravel-agent-skills/skills/* .ai/skills/
rm -rf /tmp/laravel-agent-skills
php artisan boost:update
```

### 3. Claude Code

Install as a plugin directly from GitHub:

```text
/plugin marketplace add spiderb59/laravel-agent-skills
/plugin install laravel-agent-skills@laravel-agent-skills
```

Or copy `skills/*` into `.claude/skills/` (project-scoped) or `~/.claude/skills/` (user-scoped).

### 4. Cursor

Install from the repository's `.cursor-plugin/` manifest, or vendor the skills you use into `.cursor/skills/`:

```bash
mkdir -p .cursor/skills
cp -R /path/to/laravel-agent-skills/skills/* .cursor/skills/
```

### 5. Antigravity

Clone as a global toggleable plugin bundle (leveraging the root `plugin.json`) or check skills into a project workspace:

```bash
# Machine-wide plugin bundle
git clone https://github.com/spiderb59/laravel-agent-skills.git \
  ~/.gemini/config/plugins/laravel-agent-skills

# Or workspace-scoped skills checked into version control
mkdir -p .agents/skills
cp -R ~/.gemini/config/plugins/laravel-agent-skills/skills/* .agents/skills/
```

### 6. GitHub Copilot, OpenAI Codex & Windsurf

All three tools read the portable [`agentskills.io`](https://agentskills.io) `SKILL.md` frontmatter from `.agents/skills/` (or `.github/skills/` for Copilot):

```bash
mkdir -p .agents/skills
cp -R /path/to/laravel-agent-skills/skills/* .agents/skills/
```

---

## Adopting These Skills in Existing Projects

1. **Local project rules win**: If your codebase uses PHPUnit instead of Pest, `spatie/laravel-data` instead of plain `readonly` DTOs, or a modular `Domains/` folder layout, record those choices in your repository's `AGENTS.md`, `CLAUDE.md`, or `.ai/` guidelines.
2. **Review the 7 documented forks**: Read [`docs/decisions.md`](docs/decisions.md) for the exact points where Laravel teams legitimately differ and copy the override template for any default you want to flip.
3. **Install selectively if needed**: Each skill is self-contained. If an application does not process payments or store JSON translations, omit `laravel-payments` or `laravel-translatable-models` (or leave them installed — their routing descriptions keep them dormant until relevant).
4. **Translation sync rule**: `skills/<name>/SKILL.md` (English) is the canonical agent-facing source of truth. Any PR that modifies a `SKILL.md` must update its `SKILL.ja.md` twin in the same PR. The validator enforces file presence and byte-identical code blocks; reviewers enforce semantic parity.

---

## Validating Changes

Run the zero-dependency validator locally (requires Python 3.9+):

```bash
python3 scripts/validate-skills --strict --min-skills 23
```

See [`docs/evals.md`](docs/evals.md) for universality audit checks and behavioral evaluation results, and [`docs/RULE_OWNERSHIP.md`](docs/RULE_OWNERSHIP.md) for single-owner boundaries across cross-cutting rules.

## About the Author

Shital Mainali — backend engineer based in Osaka, Japan. Builds and runs [Travel & Transit](https://travel-transit.com), a Japan travel platform, as a solo project.

- GitHub: [github.com/spiderb59](https://github.com/spiderb59)
- LinkedIn: [linkedin.com/in/shitalmainali](https://www.linkedin.com/in/shitalmainali)

## License

Released under the [MIT License](LICENSE).
