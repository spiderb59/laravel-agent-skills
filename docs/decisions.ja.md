[English](decisions.md) | 日本語

# アーキテクチャ設計判断と許容される分岐（Architectural Decisions & Legitimate Forks）

Laravel のベストプラクティスは、いくつかの設計論点において公式・コミュニティ間で意見が分かれる。AI コーディングエージェントは「場合による（it depends）」という曖昧な指示では出力品質が低下するため、本リポジトリの各スキルは**1 つの明確なデフォルト方針**を採用している。

以下に本リポジトリのデフォルト方針と、プロジェクト側で正当に選択しうる代替案（Fork）を列挙する。代替案を採用する場合は、プロジェクトのルートエージェント指示ファイル（`AGENTS.md`、`CLAUDE.md`、`.cursor/rules/`、`.ai/guidelines/` 等）にその選択を記録すること。判断項目 1 により、プロジェクト固有ルールが常に優先される。

---

## 1. ルールの優先順位（Rule Precedence）

- **スキル内のデフォルト**: プロジェクト固有の指示が常に本スキル集に優先する。
- **理由**: 汎用スキルは未知のコードベースにおける安全なベースラインを提供するものであり、ドメイン固有のトレードオフやレガシー移行段階、既存規約は各プロジェクトのガイドラインファイルが担うため。
- **上書き方法**: `AGENTS.md`、`CLAUDE.md`、または `.ai/` ガイドラインに明示的に記載する。例:

```markdown
## Project Overrides (supersedes laravel-agent-skills defaults)
- DTOs: Use `Spatie\LaravelData\Data` classes across `app/Data/` for TypeScript type generation.
- Testing: PHPUnit class syntax is used in this legacy suite; write new tests in PHPUnit to match surrounding files.
```

---

## 2. DTO（配列ハイドレート型手書き DTO vs. `spatie/laravel-data`）

- **スキル内のデフォルト**: 共有配列ハイドレート基底クラスを継承した軽量かつフレームワーク非依存の PHP DTO に対し、`BaseRequest::toDTO(DtoClass::class, ...$extra)` で一括変換する方式（型付き public プロパティ + デフォルト値 + スカラー型強制。コード内で組み立てる 5 フィールド以下の小規模 DTO のみ `final readonly` 名前付き引数コンストラクタを使用）。
- **理由**: パッケージ依存ゼロ、ホットパスでのリフレクション負荷抑制、PHPStan Level 9 での静的解析の容易さ、およびバリデーションを `FormRequest` の 1 箇所へ集約できるため。
- **許容される分岐**: 多数の DTO を API 出力リソースと兼用する場合や、`php artisan typescript:transform` でフロントエンドの TypeScript 型定義を自動生成したい場合は `spatie/laravel-data` を採用する。
- **分岐時の注意**: 同一レイヤー内で手書き DTO と `Data` クラスを混在させずプロジェクト全体で統一し、HTTP バリデーションは予測可能な単一の境界に保つ。

---

## 3. Eloquent 属性キャスト（`casts()` メソッド vs. `$casts` プロパティ）

- **スキル内のデフォルト**: Laravel 11 で導入された `protected function casts(): array` メソッド形式。
- **理由**: `AsEnumCollection::of(Role::class)` や `AsCollection::using(...)` のような静的キャストヘルパーは、PHP のプロパティ定数式では記述できないため。
- **許容される分岐**: Laravel 10 からの段階的移行中のコードベースやプロパティ宣言で統一したい場合、あるいは静的キャスト文字列のみで構成される Laravel 13+ モデルで `#[Casts([...])]` を使用する場合。

---

## 4. モデルメタデータ宣言（`$fillable` プロパティ vs. Laravel 13+ PHP 属性）

- **スキル内のデフォルト**: Laravel 12・13 共通のベースラインとして明示的な `protected $fillable = [...]` プロパティを使用。
- **理由**: モデル編集前にフレームワークのマイナーバージョン確認を必要とせず、Laravel 11・12・13 のすべてで同一に動作するため。
- **許容される分岐**: Laravel 13+ に標準化されたコードベースにおいて、宣言的なクラス属性（`#[Fillable([...])]`、`#[Hidden([...])]`、`#[Table(...)]`、`#[ScopedBy(...)]`、`#[ObservedBy(...)]`）を使用する場合。
- **両者に共通する不変条件**: マスアサインメントは常に明示的な許可リスト（ホワイトリスト）で保護し、リクエスト入力が触れるモデルで `$guarded = []` を決して使用しない。

---

## 5. コントローラの形状（7 メソッド Resource Controller vs. Invokable 単一アクション Controller）

- **スキル内のデフォルト**: CRUD リソースには標準の 7 メソッドリソースコントローラ（`index`, `create`, `store`, `show`, `edit`, `update`, `destroy`）を、それ以外のすべての操作には `final` な Invokable（`__invoke`）単一アクションコントローラを使用。
- **理由**: 通常の CRUD ごとに 5 クラスへ分割する冗長さを避けつつ、1 つのコントローラに 15 個のカスタムアクション（`publish`、`archive`、`export`、`duplicate`、`refund`）と絡み合ったコンストラクタ依存が蓄積するのを防ぐため。
- **許容される分岐**:
  - *すべて Invokable*: CRUD を含め全ルートを単一アクションコントローラへ割り当てる方針。
  - *サブリソースコントローラ*: 状態遷移を名詞サブリソースとしてモデル化する方法（例: `POST /articles/{article}/publication` に対する `PublishedArticleController@store`）。

---

## 6. Unit テストと Feature テストの境界

- **スキル内のデフォルト**: `tests/Unit` は完全にフレームワーク非依存とし、アプリケーションコンテナ起動・SQLite/MySQL を叩く Eloquent モデル・`RefreshDatabase` を一切使用しない。データベース、HTTP カーネル、キュー、ストレージ、コンテナに触れるテストはすべて `tests/Feature` に配置する。
- **理由**: `Tests\Unit` から Laravel の `TestCase` とマイグレーションを排除することで、純粋なドメインロジック、値オブジェクト、計算ロジック、enum 状態遷移をミリ秒単位で実行できるため。
- **許容される分岐**: `tests/Unit` を「HTTP ルーティングを介さずコンテナと `RefreshDatabase` を起動して Action やカスタムスコープを直接検証する分離クラス単位テスト」として運用する方針。

---

## 7. マージ品質ゲート vs. コードカバレッジ率目標

- **スキル内のデフォルト**: 任意の行カバレッジ率は強制しない。フォーマット（`pint --test`）、静的解析（`phpstan analyse`）、自動テストスイート（`pest` / `phpunit`）がすべて終了コード `0` で通過し、新規振る舞いと認可境界に直接のアサーションが存在することをもってマージ可能とする。
- **理由**: 数値目標のみの強制は、状態遷移や認可エッジを検証せず行カウンタを稼ぐだけのアサーションなしスモークテストを誘発するため。
- **許容される分岐**: 規制対象や高リスクなコードベースにおいて、CI 上で `--coverage --min=80`（または Pest の `--type-coverage --min=100`）を必須とする方針。
