# Architectural Decisions & Legitimate Forks

Published Laravel guidance splits on a handful of recurring engineering questions. Because an AI coding agent performs poorly when given ambiguous "it depends" advice, every skill in this repository commits to **one explicit default**.

Those defaults are listed below alongside the legitimate alternative. When your team prefers the alternative, record that choice in your project's root agent instructions (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules/`, or `.ai/guidelines/`) — Rule 1 guarantees your local rules win.

---

## 1. Rule Precedence

- **Default in these skills**: Project-level instructions always override these skills.
- **Why**: Universal skills establish safe baseline mechanics across unfamiliar codebases, while a project's own guideline file encodes domain trade-offs, legacy migration stages, and existing conventions.
- **How to override**: Declare project overrides explicitly in `AGENTS.md`, `CLAUDE.md`, or `.ai/` guidelines. Example:

```markdown
## Project Overrides (supersedes laravel-agent-skills defaults)
- DTOs: Use `Spatie\LaravelData\Data` classes across `app/Data/` for TypeScript type generation.
- Testing: PHPUnit class syntax is used in this legacy suite; write new tests in PHPUnit to match surrounding files.
```

---

## 2. Data Transfer Objects (Array-Hydrated Hand-Rolled DTOs vs. `spatie/laravel-data`)

- **Default in these skills**: Lean, framework-free PHP DTOs hydrated in one generic step via `BaseRequest::toDTO(DtoClass::class, ...$extra)` over a shared array-hydrating base (typed public properties with defaults + scalar coercion, keeping `final readonly` named-argument constructors for small `<= 5`-field DTOs built strictly in code).
- **Why**: Zero package coupling, zero reflection overhead on hot paths, trivial static analysis at PHPStan Level 9, and validation stays in a single place (`FormRequest`).
- **Legitimate fork**: Adopting `spatie/laravel-data` when an application maintains dozens of DTOs that double as API output resources or auto-generate frontend TypeScript definitions (`php artisan typescript:transform`).
- **If you fork**: Standardize on `Data` classes project-wide rather than mixing hand-rolled DTOs and `Data` objects in the same layer, and keep HTTP validation rules in one predictable boundary.

---

## 3. Eloquent Attribute Casts (`casts()` Method vs. `$casts` Property)

- **Default in these skills**: The `protected function casts(): array` method introduced in Laravel 11.
- **Why**: Method syntax allows static cast helpers such as `AsEnumCollection::of(Role::class)` and `AsCollection::using(...)` that PHP constant expressions inside property declarations cannot evaluate.
- **Legitimate fork**: Keeping `protected $casts = [...]` in codebases still upgrading from Laravel 10 or enforcing uniform property declarations, or using `#[Casts([...])]` on Laravel 13+ models with purely static cast strings.

---

## 4. Model Metadata Declarations (`$fillable` Property vs. Laravel 13+ PHP Attributes)

- **Default in these skills**: Explicit `protected $fillable = [...]` properties as the baseline across Laravel 12 and Laravel 13.
- **Why**: Works identically across Laravel 11, 12, and 13 without requiring framework minor-version checks before editing a model.
- **Legitimate fork**: Using Laravel 13's declarative class attributes (`#[Fillable([...])]`, `#[Hidden([...])]`, `#[Table(...)]`, `#[ScopedBy(...)]`, `#[ObservedBy(...)]`) on codebases standardized on Laravel 13+.
- **Non-negotiable invariant across both**: Mass assignment remains explicitly allowlisted — never set `$guarded = []` on models touched by request data.

---

## 5. Controller Shape (7-Verb Resource Controllers vs. Invokable Single-Action Controllers)

- **Default in these skills**: Standard 7-verb resource controllers (`index`, `create`, `store`, `show`, `edit`, `update`, `destroy`) for CRUD resources, and `final` invokable (`__invoke`) single-action controllers for every non-CRUD operation.
- **Why**: Prevents controllers from accumulating fifteen custom action methods (`publish`, `archive`, `export`, `duplicate`, `refund`) with tangled constructor dependencies, while avoiding five separate classes for routine CRUD.
- **Legitimate fork**:
  - *All-invokable*: Every route maps to its own single-action controller, including CRUD verbs.
  - *Sub-resource controllers*: Modeling state transitions strictly as noun sub-resources (`PublishedArticleController@store` for `POST /articles/{article}/publication`).

---

## 6. Unit vs. Feature Test Boundaries

- **Default in these skills**: `tests/Unit` is strictly framework-free — no application container boot, no Eloquent models hitting SQLite/MySQL, and no `RefreshDatabase`. Any test touching the database, HTTP kernel, queue, filesystem, or container lives in `tests/Feature`.
- **Why**: Keeping `Tests\Unit` free of Laravel's `TestCase` and database migrations lets pure domain logic, value objects, calculators, and enum state machines run in milliseconds.
- **Legitimate fork**: Treating `tests/Unit` as "isolated class-level tests" that boot the container and `RefreshDatabase` to test an Action or custom Scope directly without going through HTTP routing.

---

## 7. Merge Quality Gates vs. Code Coverage Percentages

- **Default in these skills**: No arbitrary line-coverage percentage is mandated. A change is merge-ready when formatting (`pint --test`), static analysis (`phpstan analyse`), and the automated test suite (`pest` / `phpunit`) all exit `0` and every new behavior + authorization boundary has direct assertions.
- **Why**: Hard coverage thresholds incentivize assertion-free smoke tests written solely to hit line counters while leaving state transitions and authorization edges untested.
- **Legitimate fork**: Enforcing `--coverage --min=80` (or `--type-coverage --min=100` in Pest) in CI on regulated or high-risk codebases.
