---
name: laravel-defensive-sync
description: >-
  Laravel で同期対象リレーションを更新する際の意図しないデータ削除を防止する。
  明示的な存在マーカーを必須とし、欠落またはパース後に空となった任意ペイロードを
  全削除ではなく「スキップして警告ログ出力」として扱い、意図的なクリアを明示的経路へ
  隔離し、belongsToMany::sync()・タグ・hasMany 置換・メディア同期に 4 ケーステスト
  マトリクスを強制する。タグ、ピボットテーブル、子行、添付ファイルを同期する
  update/patch/post エンドポイントや Action の構築・修正時に使用する。任意タグ、
  belongsToMany sync、syncTags、リレーション置換、関連コレクション付き更新エンド
  ポイント時に発動する。
---

# 防御的リレーション同期（Defensive Sync）

**中心不変条件: リクエストにおける入力の欠落は、永続化済みデータを決して削除してはならない。**

フレームワークの同期プリミティブ（`BelongsToMany::sync([])`、`syncTags([])`、`hasMany()->delete()`、`clearMediaCollection()`）は、空配列を「既存レコードをすべて消去せよ」という指示として扱う。任意フィールドが省略された場合、あるいはトリム・パース後に空になった場合、`$validated['tags'] ?? []` を安易に `sync()` へ渡すと本番データが静かに破壊される。

## 基本ルール

### 1. 入力の欠落は「このリクエストの対象外」を意味する
- **ルール**: 省略されたリレーション項目を `[]` にデフォルト補完（`$data->tags ?? []`）して同期メソッドへ渡してはならない。配列ハイドレートされた DTO（`$request->toDTO(...)`）上で省略項目は `null` のまま保ち、送信されなかった場合は同期処理を完全にスキップする。
- **理由**: 部分更新の `PATCH`/`PUT` クライアント、旧バージョンのモバイルアプリ、未描画タブを持つ HTML フォームは、触るつもりのないフィールドを送信しないため。

### 2. 明示的な存在マーカーを必須とし、パース後空ペイロードを防御する
- **ルール**:
  - 任意リレーションペイロードには、HTML フォーム（空の multi-select や未チェックのチェックボックスを一切送信しない）と JSON クライアントの双方が意図を証明できるよう、明示的な真偽値「存在マーカー」（`tags_present`）または明示的なクリアフラグ（`clear_tags`）を組み合わせる。
  - タグ・アイテム入力の正規化やパースの結果が空になった場合、呼び出し側が意図的なクリア（`clear_tags === true`、または明示的な空配列を伴う `tags_present === true`）を明示的に確認していない限り、**同期をスキップし、モデル ID と操作ユーザー ID を添えて `Log::warning()` を出力する**。
- **理由**: 上流パーサのバグ、空白のみの文字列（`" , "`）、あるいはフォーム送信欠落は `[]` へ潰れる。スキップしてログを出すことで、静かなデータ消失を安全で観測可能なノーオペレーションへ変えられるため。

```php
<?php

declare(strict_types=1);

namespace App\Http\Requests\Post;

use App\Http\Requests\BaseRequest;

final class UpdatePostRequest extends BaseRequest
{
    public function authorize(): bool
    {
        return $this->user()?->can('update', $this->route('post')) ?? false;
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
}
```

### 3. 意図的なクリアは明示的な経路のみを通す
- **ルール**: リレーションを全消去するのは、明示的なクリア契約が満たされた場合（例: `clear_tags: true`、専用の `DELETE /posts/{post}/tags` エンドポイント、または不正な生トークンを含まない明示的 `tags: []` と `tags_present: true` の組）のみとする。Action 内ですべての同期プリミティブをこのチェックでガードする。
- **理由**: 「新しい値への置換」と「全削除」を分離することで、フォーム送信と JSON トランスポートの双方における曖昧な空状態を排除できるため。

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
        if ($data->clear_tags) {
            $data->post->tags()->detach();

            return;
        }

        if (! $data->tags_present && $data->tags === null) {
            return;
        }

        $normalized = array_values(array_unique(array_filter(
            array_map(trim(...), $data->tags ?? []),
            filled(...),
        )));

        if ($normalized === []) {
            Log::warning('Skipped empty tag sync without explicit clear_tags flag.', [
                'post_id' => $data->post->id,
                'actor_id' => $data->actor->id,
            ]);

            return;
        }

        $tagIds = collect($normalized)
            ->map(static fn (string $slug): int => Tag::query()->firstOrCreate(['slug' => $slug], ['name' => $slug])->id)
            ->all();

        $data->post->tags()->sync($tagIds);
    }
}
```

### 4. すべてのリレーション同期プリミティブに適用する
- **ルール**: 同一の存在マーカーおよびパース後空スキップ規律を以下のすべてに適用する:
  - `BelongsToMany::sync()`（ピボットテーブル、ロール、カテゴリ、タグ）
  - パッケージのタグヘルパー（`$model->syncTags()`、`$model->syncTagsWithType()`）
  - `HasMany` の削除・再作成置換（`$order->lines()->delete()` + `createMany()`）
  - メディアおよび添付コレクション（`clearMediaCollection()` / メディア ID 置換リスト）
- **理由**: これらはいずれも空コレクションを渡されると破壊的な削除を実行するため。

### 5. 必須の 4 ケース同期テストマトリクス
- **ルール**: 任意リレーションを同期するすべてのエンドポイントには、事前に関連レコードをシードしたモデルに対して次の 4 状態を検証する Feature テストを同梱する:
  1. **欠落（Absent）**: キーも存在マーカーも省略 → 既存リレーションはそのまま残る。
  2. **パース後空 / 空白（Parsed-empty / blank）**: `clear_tags: true` なしで空白や空値（`tags: ["  "]` や `tags: []`）を送信 → 同期スキップ、警告ログ出力、既存リレーション保持。
  3. **明示的クリア（Explicit clear）**: `clear_tags: true`（または専用クリアエンドポイント）→ 意図どおりデタッチ（`count === 0`）。
  4. **値あり送信（Present with values）**: `tags_present: true` + `tags: ['php', 'laravel']` → 正確に新しい集合へ置換。
- **理由**: ハッピーパス（`tags: ['a', 'b']`）だけをテストしても、破壊的な `?? []` バグは CI を素通りするため。

## アンチパターン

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

## 検証チェックリスト

- [ ] 任意キーが省略された際に `->sync($validated['field'] ?? [])` の実行や子行・メディア削除を行う Action やコントローラが存在しない。
- [ ] `FormRequest` と DTO が明示的な存在（`tags_present` / 配列キー有無）と明示的なクリア意図（`clear_tags`）を分離して表現している。
- [ ] 明示的クリア確認のないパース後空ペイロードが同期をスキップし、エンティティおよび操作ユーザー文脈付きで `Log::warning()` を出力している。
- [ ] Feature テストが既存リレーション付きレコードに対して 4 ケース（欠落・パース後空・明示的クリア・値あり）すべてを検証している。
