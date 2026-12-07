---
name: laravel-translatable-models
description: >-
  Laravel における JSON 翻訳モデルや翻訳タグ（spatie/laravel-translatable、
  spatie/laravel-tags、または JSON ロケールカラム）のデータ消失とロケールドリフトを
  防止する。フォーム状態や同期データ構築時の暗黙的現在ロケール読み取りの禁止、
  管理画面・書き込み側ミドルウェアでのロケール固定、同期時の明示的ロケール付与、
  および name と slug の欠損翻訳バックフィルを扱う。多言語モデル、翻訳可能フィールド、
  ローカライズ済みスラッグ、翻訳タグの作業時に使用する。HasTranslations、spatie
  translatable、spatie tags、JSON ロケールカラム、多言語管理フォーム時に発動する。
---

# 多言語翻訳モデルと同期安全性

`spatie/laravel-translatable`、`spatie/laravel-tags`、または独自の JSON 翻訳カラム（`{"en": "...", "de": "..."}`）を使うアプリにおいて、編集や同期フロー中に「現在ロケール」でモデル属性を読み取ると、未翻訳のロケールが暗黙に空文字列へ化け、そのまま保存することで既存の翻訳データが破壊される。

## 基本ルール

### 1. 書き込み・フォーム状態を暗黙の現在ロケール読み取りから構築しない
- **ルール**: 編集フォーム、管理画面 Resource、更新 DTO をマジックな現在ロケールプロパティアクセス（`$product->name`）でハイドレートしてはならない。必ず `$product->getTranslations('name')` で全ロケールマップを取得するか、フォールバック無効の明示ロケール指定（`$product->getTranslation('name', $locale, useFallbackLocale: false)`）を用いる。
- **理由**: レコードが `{"en": "Desk Lamp"}` を保持している状態で `app()->getLocale()` が `"fr"` のまま編集画面を開くと `$product->name` が `""` と評価され、その空ペイロードを保存・同期すると既存データが上書きまたはデタッチされるため。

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

### 2. 管理画面・書き込み側のロケールをミドルウェアで固定する
- **ルール**: 管理パネルや書き込み API ルートグループでは、`Accept-Language` ヘッダや公開ストアフロントの言語切替がセッション途中で `app()->getLocale()` を変化させないよう、専用ミドルウェアで決定的なアプリケーションロケールを強制する。
- **理由**: セッションやヘッダでロケールが浮動すると、2 人のチームメンバーによる同一の管理更新リクエストが予測不能な別々の JSON キーへ書き込んでしまうため。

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

### 3. タグ・リレーション同期時は明示的にロケールを刻印する
- **ルール**: すべての翻訳書き込みおよびタグ検索には明示的な `$locale` 引数を渡す（`Tag::findOrCreate($names, $type, $locale)`、`$model->setTranslation('name', $locale, $value)`）。`laravel-defensive-sync` のルールと組み合わせ、呼び出し側がそのロケールに対する明示的なクリア指示を送らない限りロケールキーを消去しない。
- **理由**: キュー投入ジョブ、CLI コマンド、Webhook は HTTP リクエストのアクティブなロケールを共有しないため、暗黙の `app()->getLocale()` に頼ると誤った言語キーへの書き込みや重複タグ行の生成を招くため。

### 4. 書き込み・同期直後に欠損している `name` と `slug` 翻訳をバックフィルする
- **ルール**: 翻訳可能なモデルやタグを作成・同期した直後に、設定された全対応ロケール（`config('app.supported_locales')`）について **`name` と `slug` の双方**の欠損分を主ロケール／ソースロケールの値からバックフィルする（欠損ロケールごとに安全なスラッグを生成する）。
- **理由**: `slug->ja` や `name->de` が欠損したままだと `where("slug->{$locale}", $slug)` のルートバインディングが 404 になり、JSON パスのユニーク検索が壊れ、ユーザーが言語を切り替えた際に空白ラベルが表示されるため。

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

## アンチパターン

```php
// BAD: Magic current-locale read hydrates blank strings in untranslated locales, then sync wipes tags
$formDefaults = [
    'name' => $article->name,
    'tags' => $article->tags->pluck('name')->all(),
];

// Later on save:
$article->syncTags($request->input('tags', []));
```

- `$article->tags->pluck('name')` はその時点で有効なロケールで `Tag::$name` を解決するため、該当ロケールを持たないタグが `""` となり、バリデーション失敗または保存時のタグ切り離しを引き起こす。
- 明示ロケールおよび `TranslationBackfiller` なしの `syncTags()` は、新規タグのセカンダリロケールに `name` と `slug` の欠損を残す。

## 検証チェックリスト

- [ ] 管理・編集 Resource および書き込み DTO がマジックな `$model->field` ではなく `getTranslations('field')` を使用している。
- [ ] 管理および書き込みルートグループがミドルウェアで決定的なロケールを固定している。
- [ ] すべての `setTranslation()`、`replaceTranslations()`、およびタグの `findOrCreate()` / sync 呼び出しが明示的な `$locale` 引数を渡している。
- [ ] 作成またはタグ同期後に `supported_locales` 全体へ `name` と `slug` の両 JSON マップがバックフィルされている。
- [ ] Feature テストで、事前翻訳のないセカンダリロケールがリクエストされた状態でのレコード更新を実行し、既存翻訳やタグが一切失われないことを検証している。
