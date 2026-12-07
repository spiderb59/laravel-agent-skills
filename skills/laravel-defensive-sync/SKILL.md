---
name: laravel-defensive-sync
description: >-
  Prevents accidental data deletion when updating synced relationships in
  Laravel: requires explicit presence markers, treats missing or parsed-empty
  optional payloads as skip-and-warn rather than delete-all, isolates
  intentional clears to explicit paths, and enforces a 4-case test matrix across
  belongsToMany::sync(), tags, hasMany replacements, and media syncs. Use when
  building or modifying any update/patch/post endpoint or Action that syncs
  tags, pivot tables, child rows, or attachments. Triggers on optional tags,
  belongsToMany sync, syncTags, relation replacement, or update endpoints with
  related collections.
---

# Defensive Relationship Synchronization

**Core invariant: Absence of input in a request must never delete persisted data.**

Framework sync primitives (`BelongsToMany::sync([])`, `syncTags([])`, `hasMany()->delete()`, `clearMediaCollection()`) treat an empty array as an instruction to wipe every existing record. If an optional field is omitted — or collapses to empty after trimming/parsing — blindly passing `$validated['tags'] ?? []` into `sync()` silently destroys production data.

## Core Rules

### 1. Missing Input Means "Not Part of This Request"
- **Rule**: Never default an omitted relationship field to `[]` (`$data['tags'] ?? []`) and pass it to a sync method. Distinguish **omitted** from **present** inside `FormRequest::toData()` and skip synchronization completely when the field was not sent.
- **Why**: Partial `PATCH`/`PUT` clients, mobile apps on older versions, and HTML forms with unrendered tabs omit fields they do not intend to touch.

### 2. Require Explicit Presence Markers & Guard Parsed-Empty Payloads
- **Rule**:
  - Pair optional relationship payloads with an explicit boolean presence marker (`tags_present`) or explicit clear flag (`clear_tags`) so HTML forms (which omit empty multi-selects and unchecked checkboxes entirely) and JSON clients alike prove intent.
  - When normalizing or parsing tag/item inputs, if the parsed result is empty **and** the caller did not explicitly confirm an intentional clear (`clear_tags === true` or `tags_present === true` with an explicit empty array), **skip the sync and emit `Log::warning()`** with the model ID and actor ID.
- **Why**: An upstream parser bug, whitespace-only string (`" , "`), or stripped form field collapses to `[]`; skipping and logging turns silent data loss into a safe, observable no-op.

```php
<?php

declare(strict_types=1);

namespace App\Http\Requests\Post;

use App\Data\Post\UpdatePostData;
use App\Models\Post;
use Illuminate\Foundation\Http\FormRequest;

final class UpdatePostRequest extends FormRequest
{
    public function authorize(): bool
    {
        /** @var Post $post */
        $post = $this->route('post');

        return $this->user()?->can('update', $post) ?? false;
    }

    /**
     * @return array<string, list<mixed>>
     */
    public function rules(): array
    {
        return [
            'title' => ['sometimes', 'required', 'string', 'max:200'],
            'body' => ['sometimes', 'required', 'string'],
            'tags_present' => ['sometimes', 'boolean'],
            'clear_tags' => ['sometimes', 'boolean'],
            'tags' => ['sometimes', 'array'],
            'tags.*' => ['string', 'max:50'],
        ];
    }

    public function toData(): UpdatePostData
    {
        /** @var Post $post */
        $post = $this->route('post');
        $validated = $this->validated();

        $rawTags = array_key_exists('tags', $validated) && is_array($validated['tags'])
            ? array_values(array_unique(array_filter(array_map(trim(...), $validated['tags']), filled(...))))
            : null;

        return new UpdatePostData(
            actor: $this->userOrFail(),
            post: $post,
            title: $validated['title'] ?? null,
            body: $validated['body'] ?? null,
            tagsPresent: (bool) ($validated['tags_present'] ?? array_key_exists('tags', $validated)),
            clearTags: (bool) ($validated['clear_tags'] ?? false),
            tags: $rawTags,
        );
    }
}
```

### 3. Route Intentional Clears Through an Explicit Path
- **Rule**: Only wipe a relationship when an explicit clear contract is satisfied (e.g., `clear_tags: true`, a dedicated `DELETE /posts/{post}/tags` endpoint, or `tags_present: true` paired with an explicitly submitted `tags: []` and zero malformed raw tokens). In the Action, guard every sync primitive behind this check.
- **Why**: Separating "replace with new values" from "delete everything" eliminates ambiguous empty states across both form-encoded and JSON transports.

```php
<?php

declare(strict_types=1);

namespace App\Actions\Post;

use App\Data\Post\UpdatePostData;
use App\Models\Post;
use App\Models\Tag;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;

final readonly class UpdatePostAction
{
    public function __invoke(UpdatePostData $data): Post
    {
        return DB::transaction(function () use ($data): Post {
            $attributes = array_filter([
                'title' => $data->title,
                'body' => $data->body,
            ], static fn (mixed $value): bool => $value !== null);

            if ($attributes !== []) {
                $data->post->update($attributes);
            }

            $this->syncTagsDefensively($data);

            return $data->post->load('tags');
        });
    }

    private function syncTagsDefensively(UpdatePostData $data): void
    {
        if ($data->clearTags) {
            $data->post->tags()->detach();

            return;
        }

        if (! $data->tagsPresent || $data->tags === null) {
            return;
        }

        if ($data->tags === []) {
            Log::warning('Skipped empty tag sync without explicit clear_tags flag.', [
                'post_id' => $data->post->id,
                'actor_id' => $data->actor->id,
            ]);

            return;
        }

        $tagIds = collect($data->tags)
            ->map(static fn (string $slug): int => Tag::query()->firstOrCreate(['slug' => $slug], ['name' => $slug])->id)
            ->all();

        $data->post->tags()->sync($tagIds);
    }
}
```

### 4. Apply Across Every Relation Sync Primitive
- **Rule**: Enforce the exact same presence-marker and skip-on-parsed-empty discipline across:
  - `BelongsToMany::sync()` (pivot tables, roles, categories, tags)
  - Package tag helpers (`$model->syncTags()`, `$model->syncTagsWithType()`)
  - `HasMany` delete-and-recreate replacements (`$order->lines()->delete()` + `createMany()`)
  - Media and attachment collections (`clearMediaCollection()` / media ID replacement lists)
- **Why**: Every one of these primitives performs destructive deletion when fed an empty collection.

### 5. Mandatory 4-Case Sync Test Matrix
- **Rule**: Every endpoint that synchronizes an optional relation must ship with feature tests covering all four input states against a model seeded with existing related records:
  1. **Absent**: key and presence marker omitted → existing relations remain untouched.
  2. **Parsed-empty / blank**: key present with whitespace or empty value (`tags: ["  "]` or `tags: []` without `clear_tags: true`) → sync skipped, warning logged, existing relations remain untouched.
  3. **Explicit clear**: `clear_tags: true` (or dedicated clear endpoint) → relations detached intentionally (`count === 0`).
  4. **Present with values**: `tags_present: true` + `tags: ['php', 'laravel']` → relations replaced with exact new set.
- **Why**: Testing only the happy path (`tags: ['a', 'b']`) guarantees the destructive `?? []` bug passes CI unnoticed.

## Anti-Patterns

```php
// BAD: Omitted 'tags' key defaults to [] and silently wipes all existing post tags!
public function update(UpdatePostRequest $request, Post $post): PostResource
{
    $validated = $request->validated();
    $post->update($validated);
    $post->tags()->sync($validated['tags'] ?? []);

    return new PostResource($post->load('tags'));
}
```

## Verification Checklist

- [ ] No Action or controller executes `->sync($validated['field'] ?? [])` or deletes child/media rows when an optional key is omitted.
- [ ] FormRequests and DTOs capture explicit presence (`tags_present` / `array_key_exists`) separately from explicit clear intent (`clear_tags`).
- [ ] Parsed-empty payloads without explicit clear confirmation skip the sync and emit `Log::warning()` with entity and actor context.
- [ ] Feature tests verify all 4 matrix cases (absent, parsed-empty, explicit clear, present-with-values) on a record pre-seeded with existing relations.
