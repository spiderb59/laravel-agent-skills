---
name: laravel-requests-and-dtos
description: >-
  Enforces request validation, input/output DTOs, mass-assignment safety, and
  allowlisted query filtering in Laravel: lean FormRequests (authorize + rules),
  array-hydrated DTOs built from validated() in one generic step, and GET
  filter/sort FormRequests. Use when creating or updating HTTP endpoints,
  FormRequests, DTOs, or filtered index queries. Triggers on store/update
  endpoints, validation rules, DTOs, mass assignment, or query sorting and
  filtering.
---

# FormRequests, DTOs & Request Boundaries

Validate in exactly one place (the `FormRequest`), cross into the `Action` as a typed DTO built from `validated()` in one generic step, and map DTO properties to persistence inside the `Action`. A field is written **exactly twice** in the whole flow: once as a rule, once as a typed DTO property.

## Core Rules

### 1. A `FormRequest` Is `authorize()` + `rules()` — Nothing Else by Default
- Delegate `authorize()` to a Policy or Gate (`$this->user()?->can(...)`) — never hardcode `return true;` on authenticated mutations.
- Declare `rules()` in array syntax, with `Rule::enum()`, `Rule::unique()->ignore()`, and invokable `ValidationRule` classes.
- `prepareForValidation()` and `after()` are occasional tools, not furniture: add `prepareForValidation()` only when input needs format normalisation before rules run, and `after()` only for a cross-field invariant rules cannot express. A request carrying all five methods for a routine CRUD endpoint is bloat.
- Fetch the route-bound model once, where it is needed — not once per method.

```php
<?php

declare(strict_types=1);

namespace App\Http\Requests\Article;

use App\Enums\ArticleVisibility;
use App\Models\Article;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

final class UpdateArticleRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()?->can('update', $this->route('article')) ?? false;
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
}
```

### 2. `validated()` / `safe()` Only — Keep Mass Assignment Guarded
Read data exclusively from `$this->validated()` or `$this->safe()` — never pass `$request->all()`, `$request->input()`, or `$request->except()` into `Model::create()`, `$model->update()`, or a DTO. Models keep explicit `$fillable` whitelists; never `$guarded = []` on user-facing models. Unvalidated keys let a caller inject `is_admin`, `tenant_id`, or `balance_cents` the moment a whitelist slips.

### 3. Build the DTO From the Validated Array in ONE Generic Step
Form DTOs are hydrated from the validated array by a single shared mechanism — never by a hand-written per-field constructor call in the request:
- The request exposes one generic converter, defined once on a base request: `toDTO(string $class, mixed ...$extra)` returns `new $class(array_merge($this->validated(), $extra))`.
- The DTO extends a shared base whose constructor assigns array keys to matching typed properties and coerces scalars (`"42"` → `int`, `"1"` → `bool`) to the declared property types. Unknown keys are ignored; missing keys keep their defaults.
- Extras that are not form fields — the acting user, a route-bound model — are merged through `...$extra` and declared as typed DTO properties like any other field.
- Adding a field costs **exactly two lines**: one rule, one DTO property. If adding a field requires editing a mapping method, the design is wrong.
- Explicit named-argument constructors are reserved for small DTOs built in code (roughly five fields or fewer, never fed by a form). A 20-field form DTO behind a 20-argument constructor call duplicates the field list a third time and breaks on every addition.

```php
<?php

declare(strict_types=1);

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

abstract class BaseRequest extends FormRequest
{
    /**
     * @template T
     *
     * @param  class-string<T>  $class
     * @return T
     */
    public function toDTO(string $class, mixed ...$extraData)
    {
        return new $class(array_merge($this->validated(), $extraData));
    }
}
```

```php
<?php

declare(strict_types=1);

namespace App\UseCases\Article\DTO;

use App\Models\User;
use App\Shared\Entity;

final class UpsertArticleData extends Entity
{
    public ?User $actor = null;
    public string $title = '';
    public string $slug = '';
    public string $body = '';
    public ?string $visibility = null;
    public ?string $embargo_until = null;
}
```

```php
// Controller — the whole boundary in two lines.
$dto = $request->toDTO(UpsertArticleData::class, actor: $request->user());
$action->execute($article, $dto);
```

### 4. DTO Shape: Typed Properties, Nullable Means "Not Provided"
- DTOs hold typed public properties with defaults and zero business logic, zero Eloquent queries, zero HTTP imports.
- Nullable properties double as presence semantics: `null` means the field was not provided, which is what lets Actions distinguish "leave it alone" from "clear it" for optional payloads (see `laravel-defensive-sync`).
- The base hydrator coerces scalars only. Richer types — enums, dates — are converted in the `Action` while mapping to the model, so the DTO stays a plain mirror of validated input.
- Validate in **one** place only: the `FormRequest`. The DTO never re-validates.

### 5. Hand-Rolled DTOs vs. `spatie/laravel-data`
Default: hand-rolled DTOs on the shared base above. Adopt `spatie/laravel-data` only when a project maintains a high DTO count **and** uses `Data` objects directly as output resources or generates TypeScript types from them. Never mix both patterns in one project.

### 6. Output Shaping: `JsonResource` Default, Output DTOs for Aggregates
Return `JsonResource` classes for single models and paginated collections. Return dedicated output DTOs for non-model aggregates — billing previews, analytics rollups, health reports. Forcing computed dashboards into synthetic Eloquent models encourages fake attributes; returning raw models leaks internal columns.

### 7. Dedicated GET `FormRequest` & Allowlisted `sort` / `filter` Columns
Give every filtered or sorted `GET` endpoint its own `FormRequest` enforcing `Rule::in([...])` allowlists on sort fields, sort directions, and filter keys. With `spatie/laravel-query-builder`, pair the `filter[field]=value&sort=-created_at` contract with explicit `AllowedFilter::exact(...)` and `AllowedSort::field(...)` definitions. Raw `$request->query('sort')` reaching `orderBy()` leaks unindexed column names and opens injection vectors in custom query builders.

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
// BAD: no FormRequest, $request->all() mass assignment, raw user sort column.
public function store(Request $request)
{
    $article = Article::create($request->all());

    return response()->json($article, 201);
}
```

```php
// BAD: the field list written three times — rules(), DTO properties, and a
// per-field constructor call in toData(). Every new field edits three places,
// and the route model is re-fetched in every method.
public function toData(): UpsertArticleData
{
    $validated = $this->validated();

    return new UpsertArticleData(
        actor: $this->userOrFail(),
        article: $this->route('article'),
        title: $validated['title'],
        slug: $validated['slug'],
        body: $validated['body'],
        // ... one named argument per field, forever
    );
}
```

- `$request->all()` hands attacker-chosen attributes directly to `create()`.
- A per-request `toData()` mapping method is duplication with a maintenance cost per field; the generic converter exists precisely to delete it.
- Raw model JSON exposes every non-hidden column without a contract.

## Verification Checklist

- [ ] Every `store`, `update`, and filtered `index` endpoint type-hints a dedicated `FormRequest`.
- [ ] `FormRequest`s contain `authorize()` + `rules()`; `prepareForValidation()` / `after()` appear only where a rule cannot do the job.
- [ ] `authorize()` checks a Policy or Gate rather than returning unconditional `true` on protected routes.
- [ ] All rules use array syntax; zero calls to `$request->all()` reach an `Action`, DTO, or Eloquent write.
- [ ] DTOs are built via the single generic converter from `validated()`; no per-field constructor mapping exists in any request.
- [ ] Adding a field to a form costs one rule line and one DTO property line — nothing else.
- [ ] Affected models specify explicit `$fillable` arrays (never `$guarded = []`).
- [ ] Dynamic `sort` and `filter` parameters are validated against `Rule::in()` / `Rule::enum()` allowlists.
