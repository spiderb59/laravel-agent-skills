---
name: laravel-translatable-models
description: >-
  Prevents data loss and locale drift on JSON-translated models and tags in
  Laravel (spatie/laravel-translatable, spatie/laravel-tags, or JSON locale
  columns): forbids ambient current-locale reads when building form or sync
  state, pins admin/write middleware locale, stamps explicit locales during
  sync, and backfills missing name and slug translations. Use when working on
  multilingual models, translatable fields, localized slugs, or translated tags.
  Triggers on HasTranslations, spatie translatable, spatie tags, JSON locale
  columns, or multilingual admin forms.
---

# Translatable Models & Multilingual Sync Safety

In applications using `spatie/laravel-translatable`, `spatie/laravel-tags`, or custom JSON translation columns (`{"en": "...", "de": "..."}`), reading a model attribute in the "current locale" during an edit or sync flow silently turns missing translations into empty strings — and persisting those empty strings destroys existing translations.

## Core Rules

### 1. Never Build Write or Form State From Ambient Current-Locale Reads
- **Rule**: Never hydrate edit forms, admin resources, or update DTOs using magic current-locale property access (`$product->name`). Always read the full locale map via `$product->getTranslations('name')` or query an explicit locale with fallback disabled (`$product->getTranslation('name', $locale, useFallbackLocale: false)`).
- **Why**: If a record holds `{"en": "Desk Lamp"}` and an editor opens the form while `app()->getLocale()` is `"fr"`, `$product->name` evaluates to `""`; saving or syncing that empty payload overwrites or detaches existing data.

```php
<?php

declare(strict_types=1);

namespace App\Http\Resources\Admin;

use App\Models\Category;
use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

/**
 * @mixin Category
 */
final class CategoryEditResource extends JsonResource
{
    /**
     * @return array<string, mixed>
     */
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name_translations' => $this->getTranslations('name'),
            'slug_translations' => $this->getTranslations('slug'),
            'is_visible' => $this->is_visible,
        ];
    }
}
```

### 2. Pin the Admin & Write-Side Locale in Middleware
- **Rule**: Enforce a deterministic application locale on admin panels and write API route groups via dedicated middleware rather than letting `Accept-Language` headers or public storefront switchers mutate `app()->getLocale()` mid-session.
- **Why**: Unpinned session or header locales cause identical admin update requests from two team members to write into different JSON keys unpredictably.

```php
<?php

declare(strict_types=1);

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

final class PinAdminLocale
{
    public function handle(Request $request, Closure $next): Response
    {
        /** @var string $adminLocale */
        $adminLocale = config('app.admin_locale', config('app.fallback_locale', 'en'));
        app()->setLocale($adminLocale);

        return $next($request);
    }
}
```

### 3. Stamp Explicit Locales During Tag and Relation Syncs
- **Rule**: Pass an explicit `$locale` argument to every translation write and tag lookup (`Tag::findOrCreate($names, $type, $locale)`, `$model->setTranslation('name', $locale, $value)`). Combine with `laravel-defensive-sync` rules: never wipe a locale key unless the caller explicitly submitted a clear instruction for that locale.
- **Why**: Queued jobs, CLI commands, and webhooks do not share the HTTP request's active locale; relying on implicit `app()->getLocale()` writes translations under the wrong language key or creates duplicate tag rows.

### 4. Backfill Missing `name` and `slug` Translations After Write or Sync
- **Rule**: Immediately after creating or syncing a translatable model or tag, backfill any missing configured locales (`config('app.supported_locales')`) for **both `name` and `slug`** from the primary/source locale value (generating a locale-safe slug per missing locale).
- **Why**: Leaving `slug->ja` or `name->de` absent causes `where("slug->{$locale}", $slug)` route bindings to 404, breaks unique JSON-path lookups, and renders blank labels when a user switches storefront languages.

```php
<?php

declare(strict_types=1);

namespace App\Services\Localization;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Str;
use Spatie\Translatable\HasTranslations;

final readonly class TranslationBackfiller
{
    /**
     * @param  Model&HasTranslations  $model
     * @param  list<string>  $supportedLocales
     */
    public function backfillNameAndSlug(Model $model, string $sourceLocale, array $supportedLocales): void
    {
        $names = $model->getTranslations('name');
        $slugs = $model->getTranslations('slug');

        $fallbackName = $names[$sourceLocale] ?? reset($names) ?: null;
        if (! is_string($fallbackName) || $fallbackName === '') {
            return;
        }

        $fallbackSlug = $slugs[$sourceLocale] ?? Str::slug($fallbackName) ?: Str::lower($fallbackName);
        $dirty = false;

        foreach ($supportedLocales as $locale) {
            if (! isset($names[$locale]) || trim((string) $names[$locale]) === '') {
                $model->setTranslation('name', $locale, $fallbackName);
                $dirty = true;
            }

            if (! isset($slugs[$locale]) || trim((string) $slugs[$locale]) === '') {
                $sourceForSlug = $model->getTranslation('name', $locale, useFallbackLocale: false);
                $computedSlug = Str::slug($sourceForSlug) !== '' ? Str::slug($sourceForSlug) : $fallbackSlug;
                $model->setTranslation('slug', $locale, $computedSlug);
                $dirty = true;
            }
        }

        if ($dirty) {
            $model->save();
        }
    }
}
```

## Anti-Patterns

```php
// BAD: Magic current-locale read hydrates blank strings in untranslated locales, then sync wipes tags
$formDefaults = [
    'name' => $article->name,
    'tags' => $article->tags->pluck('name')->all(),
];

// Later on save:
$article->syncTags($request->input('tags', []));
```

- `$article->tags->pluck('name')` resolves `Tag::$name` in whatever locale happens to be active; any tag lacking that locale resolves to `""`, which fails validation or detaches the tag on save.
- `syncTags()` without an explicit locale and without `TranslationBackfiller` leaves new tags missing `name` and `slug` entries in secondary locales.

## Verification Checklist

- [ ] Admin/edit resources and write DTOs use `getTranslations('field')`, never magic `$model->field` current-locale accessors.
- [ ] Admin and write route groups pin a deterministic locale via middleware.
- [ ] Every `setTranslation()`, `replaceTranslations()`, and tag `findOrCreate()` / sync call passes an explicit `$locale` parameter.
- [ ] Both `name` and `slug` JSON maps are backfilled across all `supported_locales` after creation or tag synchronization.
- [ ] Feature tests exercise updating a record while a secondary locale lacking prior translations is requested, asserting zero existing translations or tags are lost.
