---
name: laravel-requests-and-dtos
description: >-
  Enforces request validation, input/output DTOs, mass-assignment safety, and
  allowlisted query filtering in Laravel: FormRequest array rules, Policy-backed
  authorize(), prepareForValidation(), after(), FormRequest::toData() building
  final readonly DTOs from validated() only, and GET filter/sort FormRequests.
  Use when creating or updating HTTP endpoints, FormRequests, DTOs, or filtered
  index queries. Triggers on store/update endpoints, validation rules, DTOs,
  mass assignment, or query sorting and filtering.
---

# FormRequests, DTOs & Request Boundaries

Validate input in exactly one place (`FormRequest`), cross the controller boundary with a `final readonly` DTO built strictly from `validated()`, and map attributes to persistence inside the `Action`.

## Core Rules

### 1. `FormRequest` Owns Authorization, Normalization & Array Rules
- **Rule**:
  - Delegate `authorize()` to a Policy or Gate (`$this->user()?->can(...)`) — never hardcode `return true;` on authenticated mutations.
  - Use `prepareForValidation()` solely for input format normalization (trimming, lowercasing emails/codes) — never query/mutate domain state there.
  - Always declare `rules()` using **array syntax**, `Rule::enum()`, `Rule::unique()->ignore()`, and invokable `ValidationRule` classes. Use `after()` for cross-field invariants.
- **Why**: Pipe-delimited rule strings break on regex pipes (`|`), cannot hold `Rule` objects, and scatter authorization away from the request gate.

```php
<?php

declare(strict_types=1);

namespace App\Http\Requests\Article;

use App\Data\Article\UpsertArticleData;
use App\Enums\ArticleVisibility;
use App\Models\Article;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Support\Str;
use Illuminate\Validation\Rule;
use Illuminate\Validation\Validator;

final class UpdateArticleRequest extends FormRequest
{
    public function authorize(): bool
    {
        /** @var Article $article */
        $article = $this->route('article');

        return $this->user()?->can('update', $article) ?? false;
    }

    protected function prepareForValidation(): void
    {
        if ($this->has('slug') && is_string($this->input('slug'))) {
            $this->merge(['slug' => Str::slug($this->input('slug'))]);
        }
    }

    /**
     * @return array<string, list<mixed>>
     */
    public function rules(): array
    {
        /** @var Article $article */
        $article = $this->route('article');

        return [
            'title' => ['required', 'string', 'max:180'],
            'slug' => ['required', 'string', 'max:180', Rule::unique('articles', 'slug')->ignore($article->id)],
            'body' => ['required', 'string'],
            'visibility' => ['required', Rule::enum(ArticleVisibility::class)],
            'embargo_until' => ['nullable', 'date'],
        ];
    }

    /**
     * @return list<\Closure(Validator): void>
     */
    public function after(): array
    {
        return [
            function (Validator $validator): void {
                if (
                    $this->input('visibility') === ArticleVisibility::Public->value
                    && filled($this->input('embargo_until'))
                ) {
                    $validator->errors()->add('embargo_until', 'Public articles cannot carry an active embargo timestamp.');
                }
            },
        ];
    }

    public function toData(): UpsertArticleData
    {
        /** @var array{title: string, slug: string, body: string, visibility: string, embargo_until?: ?string} $validated */
        $validated = $this->validated();

        /** @var Article $article */
        $article = $this->route('article');

        return new UpsertArticleData(
            actor: $this->userOrFail(),
            article: $article,
            title: $validated['title'],
            slug: $validated['slug'],
            body: $validated['body'],
            visibility: ArticleVisibility::from($validated['visibility']),
            embargoUntil: isset($validated['embargo_until'])
                ? \Carbon\CarbonImmutable::parse($validated['embargo_until'])
                : null,
        );
    }
}
```

### 2. `validated()` / `safe()` Only — Keep Mass Assignment Guarded
- **Rule**: Read data exclusively from `$this->validated()` or `$this->safe()` — **never** pass `$request->all()`, `$request->input()`, or `$request->except()` into `Model::create()`, `$model->update()`, or a DTO. Maintain explicit `$fillable` whitelists on models (never `$guarded = []` on user-facing models).
- **Why**: Passing unvalidated keys allows attackers to inject fields like `role`, `is_admin`, `tenant_id`, or `balance_cents` whenever `$guarded = []` or an overly broad `$fillable` exists.

### 3. `FormRequest::toData()` & `final readonly` Input DTOs
- **Rule**: Build the input DTO via `toData()` on the `FormRequest`, passing validated typed fields, the acting `User`, and any route-bound `Model` into the `Action`. DTOs are `final readonly` classes containing **zero** business logic, **zero** Eloquent queries, and **zero** HTTP imports. Map DTO properties to database column names inside the **Action**, and validate in **one** place only (`FormRequest`).
- **Why**: Bundling the route model and actor inside the DTO gives the Action a complete, framework-free signature testable without mocking `Request` or `Auth::user()`.

```php
<?php

declare(strict_types=1);

namespace App\Data\Article;

use App\Enums\ArticleVisibility;
use App\Models\Article;
use App\Models\User;
use Carbon\CarbonImmutable;

final readonly class UpsertArticleData
{
    public function __construct(
        public User $actor,
        public ?Article $article,
        public string $title,
        public string $slug,
        public string $body,
        public ArticleVisibility $visibility,
        public ?CarbonImmutable $embargoUntil,
    ) {}
}
```

### 4. Hand-Rolled DTOs vs. `spatie/laravel-data`
- **Default**: Hand-rolled `final readonly` PHP classes.
- **When to adopt `spatie/laravel-data`**: Only when an application maintains a high DTO count **and** leverages `Data` objects directly as output resources or runs `php artisan typescript:transform` to share contracts with a TypeScript frontend. Do not mix both patterns in the same project.

### 5. Output Shaping: `JsonResource` Default, Output DTOs for Aggregates
- **Rule**: Return `JsonResource` classes for single models and paginated model collections. Return dedicated `final readonly` output DTOs (serialized via a thin resource or `JsonSerializable`) for non-model aggregates such as billing previews, analytics rollups, or health reports.
- **Why**: Forcing computed dashboards into synthetic Eloquent models encourages fake attributes, while returning raw models leaks internal columns.

### 6. Dedicated GET `FormRequest` & Allowlisted `sort` / `filter` Columns
- **Rule**: Give every filtered or sorted `GET` endpoint its own `FormRequest` enforcing `Rule::in([...])` allowlists on sort fields, sort directions, and filter keys. When using `spatie/laravel-query-builder`, pair the `filter[field]=value&sort=-created_at` URL contract with explicit `AllowedFilter::exact(...)` and `AllowedSort::field(...)` definitions.
- **Why**: Passing raw `$request->query('sort')` into `->orderBy($sort)` triggers SQL errors, leaks unindexed column names, and creates SQL injection vectors in custom query builders.

```php
// Inside ListOrdersRequest::rules()
return [
    'filter' => ['sometimes', 'array'],
    'filter.status' => ['sometimes', Rule::enum(OrderStatus::class)],
    'sort' => ['sometimes', 'string', Rule::in(['placed_at', '-placed_at', 'total_cents', '-total_cents'])],
    'per_page' => ['sometimes', 'integer', 'min:1', 'max:100'],
];
```

## Anti-Patterns

```php
// BAD: No FormRequest, $request->all() mass assignment, raw user sort column
public function store(Request $request)
{
    $article = Article::create($request->all());

    return response()->json($article, 201);
}

public function index(Request $request)
{
    return Article::query()
        ->orderBy($request->query('sort', 'created_at'))
        ->get();
}
```

- `$request->all()` hands attacker-chosen attributes directly to `Article::create()`.
- `$request->query('sort')` allows probing arbitrary columns or crashing the database on invalid identifiers.
- Raw `Article` model JSON exposes every non-hidden column without an explicit contract.

## Verification Checklist

- [ ] Every `store`, `update`, and filtered `index` endpoint type-hints a dedicated `FormRequest`.
- [ ] `FormRequest::authorize()` checks a Policy or Gate rather than returning unconditional `true` on protected routes.
- [ ] All validation rules use array syntax; zero calls to `$request->all()` reach an Action, DTO, or Eloquent write method.
- [ ] `FormRequest::toData()` returns a `final readonly` DTO carrying the validated values, acting user, and route-bound model (when applicable).
- [ ] Affected Eloquent models specify explicit `$fillable` arrays (never `$guarded = []`).
- [ ] Dynamic `sort` and `filter` parameters are validated against `Rule::in()` / `Rule::enum()` allowlists.
