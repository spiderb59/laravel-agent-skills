---
name: laravel-requests-and-dtos
description: >-
  Laravel におけるリクエストバリデーション、入力・出力 DTO、マスアサインメント保護、
  許可リストベースのクエリ絞り込みを強制する。軽量 FormRequest（authorize + rules）、
  1 つの汎用ステップで validated() から構築する配列ハイドレート DTO、および GET
  フィルタ・ソート用 FormRequest を扱う。HTTP エンドポイント、FormRequest、DTO、
  絞り込み付き index クエリの作成・更新時に使用する。store/update エンドポイント、
  バリデーションルール、DTO、マスアサインメント、ソート・絞り込み時に発動する。
---

# FormRequest・DTO・リクエスト境界

バリデーションは 1 箇所（`FormRequest`）のみで実施し、1 つの汎用ステップで `validated()` から構築した型付き DTO として `Action` へ渡し、`Action` 内で DTO プロパティを永続化へマッピングする。フィールド名はフロー全体で**ちょうど 2 回**（ルール定義に 1 回、型付き DTO プロパティに 1 回）しか記述しない。

## 基本ルール

### 1. `FormRequest` はデフォルトで `authorize()` + `rules()` のみ
- `authorize()` は Policy または Gate（`$this->user()?->can(...)`）へ委譲する。認証が必要な更新系ルートで無条件に `return true;` をハードコードしてはならない。
- `rules()` は配列構文で宣言し、`Rule::enum()`、`Rule::unique()->ignore()`、および Invokable な `ValidationRule` クラスを使用する。
- `prepareForValidation()` と `after()` は定型部品ではなく必要な場合のみの補助手段である。`prepareForValidation()` はルール実行前の書式正規化が必要なときのみ、`after()` は単一ルールで表現できない項目間不変条件の検証時のみ追加する。通常の CRUD エンドポイントに 5 つのメソッドをすべて並べるのは肥大化である。
- ルートバインドされたモデルは必要な箇所で 1 度だけ取得し、メソッドごとに何度も取り直さない。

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

### 2. `validated()` / `safe()` のみを使用し、マスアサインメントを防御する
データの読み取りは `$this->validated()` または `$this->safe()` のみに限定し、`$request->all()`、`$request->input()`、`$request->except()` を `Model::create()`、`$model->update()`、あるいは DTO へ渡してはならない。モデルは明示的な `$fillable` 許可リストを保持し、ユーザー入力が触れるモデルで `$guarded = []` を使わない。未検証キーの混入は、許可リストが緩んだ瞬間に `is_admin`、`tenant_id`、`balance_cents` の注入を許す。

### 3. 検証済み配列から 1 つの汎用ステップで DTO を構築する
フォーム由来 DTO は単一の共通機構によって検証済み配列からハイドレートし、リクエストクラス内に手書きのフィールド別コンストラクタ呼び出しを書いてはならない:
- リクエスト基底クラスに 1 つの汎用変換メソッドを定義する: `toDTO(string $class, mixed ...$extra)` は `new $class(array_merge($this->validated(), $extra))` を返す。
- DTO は共通基底クラスを継承し、コンストラクタが配列キーを一致する型付きプロパティへ代入してスカラー値（`"42"` → `int`、`"1"` → `bool`）を宣言型へ強制変換する。未知のキーは無視され、欠落キーはデフォルト値を保持する。
- フォーム項目ではない追加要素（操作ユーザー、ルートバインドされたモデル）は `...$extra` 経由でマージし、他フィールドと同様に型付き DTO プロパティとして宣言する。
- フィールドの追加コストは**ちょうど 2 行**（ルール 1 行、DTO プロパティ 1 行）である。フィールド追加時にマッピングメソッドの修正が必要なら設計が誤っている。
- 明示的な名前付き引数コンストラクタは、コード内で組み立てる小規模 DTO（概ね 5 フィールド以下、フォーム入力を受けないもの）に限定する。20 フィールドのフォーム DTO に 20 引数のコンストラクタ呼び出しを書くと、フィールド一覧が 3 重に重複し追加のたびに破損する。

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

### 4. DTO の形状: 型付きプロパティと「未指定」を表す `null`
- DTO はデフォルト値付きの型付き public プロパティのみを保持し、ビジネスロジック、Eloquent クエリ、HTTP インポートを一切持たない。
- nullable プロパティは存在判定も兼ねる: `null` はフィールドが送信されなかったことを意味し、これにより `Action` は任意ペイロードに対して「触らない」と「クリアする」を区別できる（`laravel-defensive-sync` を参照）。
- 基底ハイドレータはスカラー型のみを変換する。enum や日付などのより豊かな型は `Action` 内でモデルへマッピングする際に変換し、DTO は検証済み入力の素朴な鏡像に留める。
- バリデーションは `FormRequest` の **1 箇所のみ**で行い、DTO 内で再バリデーションしない。

### 5. 手書き DTO vs. `spatie/laravel-data`
デフォルトは上記共有基底クラスを用いた手書き DTO とする。`spatie/laravel-data` は、DTO 数が非常に多く、かつ `Data` オブジェクトを出力リソースや TypeScript 型自動生成と兼用する場合のみ採用する。1 つのプロジェクトで両パターンを混在させないこと。

### 6. 出力整形: デフォルトは `JsonResource`、集計には出力 DTO
単一モデルやページネーション済みコレクションには `JsonResource` クラスを返す。請求プレビュー、分析集計、ヘルスレポートなどの非モデル集計には専用の出力 DTO を返す。計算済みの集計結果を無理に擬似 Eloquent モデルへ押し込むと不自然な属性が増え、生モデルの返却は内部カラムを漏洩させる。

### 7. 専用の GET `FormRequest` と `sort` / `filter` カラム許可リスト
絞り込みやソートを伴うすべての `GET` エンドポイントに専用の `FormRequest` を用意し、ソート対象カラム、ソート方向、フィルタキーに対して `Rule::in([...])` 許可リストを強制する。`spatie/laravel-query-builder` を用いる場合は `filter[field]=value&sort=-created_at` 契約と明示的な `AllowedFilter::exact(...)` / `AllowedSort::field(...)` 定義を組み合わせる。生の `$request->query('sort')` を `orderBy()` へ渡すと、未インデックスカラム名の漏洩やカスタムクエリビルダでのインジェクション経路となる。

```php
// Inside ListOrdersRequest::rules()
return [
    'filter' => ['sometimes', 'array'],
    'filter.status' => ['sometimes', Rule::enum(OrderStatus::class)],
    'sort' => ['sometimes', 'string', Rule::in(['placed_at', '-placed_at', 'total_cents', '-total_cents'])],
    'per_page' => ['sometimes', 'integer', 'min:1', 'max:100'],
];
```

## アンチパターン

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

- `$request->all()` は攻撃者が選んだ属性をそのまま `create()` へ渡す。
- リクエストごとの `toData()` マッピングメソッドはフィールド数に比例した保守コストを生む重複であり、汎用変換メソッドはまさにそれを消すために存在する。
- 生のモデル JSON は契約なしに非隠蔽カラムをすべて露出させる。

## 検証チェックリスト

- [ ] すべての `store`、`update`、絞り込み付き `index` エンドポイントが専用の `FormRequest` を型指定している。
- [ ] `FormRequest` が `authorize()` と `rules()` で構成され、`prepareForValidation()` / `after()` はルールで表現できない場合のみ存在している。
- [ ] `authorize()` が保護ルートで無条件 `true` を返さず Policy または Gate を検証している。
- [ ] すべてのルールが配列構文を使用し、`$request->all()` が `Action`、DTO、Eloquent 書き込みへ一切到達していない。
- [ ] DTO が `validated()` から単一の汎用変換メソッド経由で構築されており、どのリクエストにもフィールド別コンストラクタマッピングが存在しない。
- [ ] フォームへのフィールド追加がルール 1 行と DTO プロパティ 1 行のみで完結している。
- [ ] 対象モデルが明示的な `$fillable` 配列を指定している（`$guarded = []` ではない）。
- [ ] 動的な `sort` および `filter` パラメータが `Rule::in()` / `Rule::enum()` の許可リストで検証されている。
