---
name: laravel-php-style
description: >-
  Laravel 12-13 アプリケーション全体におけるモダン PHP 8.3 およびバージョン条件付き
  PHP 8.4 の言語規約（strict_types、コンストラクタプロモーション、完全な型シグネチャ、
  型付き定数、#[Override]、バッキング enum、網羅的 match、第一級 callable 構文、
  readonly クラス、PHP 属性）を強制する。Laravel プロジェクトで任意の PHP ファイルを
  新規作成・リファクタリング・レビューする際に使用する。新規クラス、値オブジェクト、
  DTO、Service、PHP 8.3/8.4 アップグレード、コード整理時に発動する。
---

# Laravel 向け PHP 8.3+ 言語スタイル

ベースラインは **PHP 8.3 / Laravel 12–13** である。**PHP 8.4** または **Laravel 13** で導入された構文は、プロジェクトの `composer.json` 制約が対応していることを確認した上で出力すること。

## 基本ルール

### 1. 全 PHP ファイルの先頭に `declare(strict_types=1);`
- **ルール**: クラス、マイグレーション、設定ファイル、ルート定義、Pest テストファイルを含むすべての PHP ファイルで、`<?php` の直後に `declare(strict_types=1);` を記述する。
- **理由**: strict_types がない場合、PHP は関数境界をまたいで `"42sku"` を `42` に、`null` を `""` に、`0` を `false` に暗黙変換し、破損した値がストレージへ書き込まれるまで型バグを隠蔽するため。

### 2. コンストラクタプロモーションと完全なネイティブ型宣言
- **ルール**: コンストラクタプロパティプロモーションを活用し、すべてのプロパティ・引数・戻り値（`void`、`never`、`?Type`、Union 型）に明示的な型を宣言する。ネイティブ型で契約を完全に表現できる場合、冗長な PHPDoc は書かない。
- **理由**: 型のない境界は静的解析ツールを `mixed` へフォールバックさせ、不正なペイロードを素通りさせるため。

```php
<?php

declare(strict_types=1);

namespace App\Domain\Billing;

use Brick\Money\Money;

final readonly class LineItemTotal
{
    public const int MAX_QUANTITY = 1_000;

    public function __construct(
        public string $sku,
        public int $quantity,
        public Money $unitPrice,
    ) {
        if ($this->quantity < 1 || $this->quantity > self::MAX_QUANTITY) {
            throw new \InvalidArgumentException("Quantity {$this->quantity} is out of bounds.");
        }
    }

    public function subtotal(): Money
    {
        return $this->unitPrice->multipliedBy($this->quantity);
    }
}
```

### 3. 型付きクラス定数と `#[\Override]`（PHP 8.3+）
- **ルール**: クラス・インターフェース・enum の定数には明示的な型を付与する（`public const string VERSION = 'v1';`）。親クラスのメソッドをオーバーライドするすべてのメソッドには `#[\Override]` を付与する。
- **理由**: 型付き定数は子クラスでの意図しない型の拡張を防ぎ、`#[\Override]` は親メソッドのリネームを即座にコンパイルエラーとして検出し、死んだコードの残留を防ぐため。

```php
<?php

declare(strict_types=1);

namespace App\Notifications;

use Illuminate\Notifications\Notification;

final class InvoiceOverdueNotification extends Notification
{
    private const string QUEUE_NAME = 'notifications';

    #[\Override]
    public function viaQueues(): array
    {
        return ['mail' => self::QUEUE_NAME];
    }
}
```

### 4. `switch` や `if-elseif` 連鎖の代わりに網羅的 `match`
- **ルール**: `switch` 文や多岐分岐の値比較は `match` に置き換える。バッキング enum を `match` する際は `default` を省略し、新しい case が追加されたときに明示的な対応を強制する。
- **理由**: `switch` は緩い比較 `==` を使い `break` 漏れでフォールスルーするが、`match` は厳密比較 `===` を使い値を直接返し、未処理の case に対して `UnhandledMatchError` を投げるため。

```php
$feeRate = match ($tier) {
    PlanTier::Starter => '0.029',
    PlanTier::Growth => '0.024',
    PlanTier::Enterprise => '0.018',
};
```

### 5. 文字列・配列 Callable より第一級 Callable 構文
- **ルール**: Callable を渡す際は `[$this, 'normalize']` や `'trim'` ではなく、第一級 callable 構文（`$this->normalize(...)`、`trim(...)`）を使用する。
- **理由**: 第一級 callable は静的解析の型推論、定義ジャンプ、IDE によるシンボルの一括リネームを維持するため。

```php
$slugs = $titles
    ->map(Str::slug(...))
    ->filter($this->isReservedSlug(...))
    ->values();
```

### 6. 値オブジェクト・イベント・小規模コード生成 DTO には `final readonly` クラス
- **ルール**: 値オブジェクト、ドメインイベント、およびコード内で組み立てる小規模 DTO（5 フィールド以下、フォームから生成しないもの）は、プロパティごとに `readonly` を繰り返すのではなく `final readonly class` として宣言する。`validated()` から共有配列ハイドレート基底クラス経由で生成するフォーム由来 DTO は、型付き public デフォルト値を持つ `final class` とする（`laravel-requests-and-dtos` を参照）。
- **理由**: クラス単位の `readonly` 指定により、不変であるべきオブジェクトへ後から可変プロパティが誤って追加されるのを防げるため。

### 7. フレームワークメタデータにはネイティブ PHP 属性
- **ルール**: Laravel がネイティブ属性をサポートする箇所（`#[CurrentUser]`、`#[Config('services.stripe.secret')]`、`#[AsCommand]`、および **Laravel 13+** のモデル属性 `#[ScopedBy]`、`#[ObservedBy]`、`#[Fillable]`、`#[Hidden]` など）では、プロバイダへの散在した登録よりも属性を優先する。
- **理由**: 肥大化した `AppServiceProvider::boot()` の中に副作用を伴う登録を隠さず、クラス自身の定義に配線を明示できるため。

## 注意点とバージョン条件付き構文

### 名前付き引数は呼び出し側の明瞭さのためであり、公開契約ではない
- 自前のコンストラクタ、テスト内の DTO、真偽値・nullable フラグを持つ関数を呼び出す際は名前付き引数を積極的に使う（`createPresignedUrl(path: $key, expiresInMinutes: 15)`）。
- 共有ライブラリのインターフェースで呼び出し側に名前付き引数を強制する設計は避け、公開 API の引数名を安定させること（引数名の変更は名前付き引数を使う外部呼び出しを破壊する）。内部の可変長引数や移行期シグネチャには PHPDoc へ `@no-named-arguments` を付与する。

### PHP 8.4+ 限定: プロパティフックと非対称可視性
いずれかを使用する前に `composer.json` の `"php": "^8.4"`（以上）を確認すること:
- **非対称可視性**（`public private(set) CarbonImmutable $publishedAt`）は、読み取り状態を公開しつつ変更をクラスメソッド内に制限したい可変ドメインエンティティに適する。
- **プロパティフック**（`get` / `set`）は純粋・O(1)・副作用なし（例: `set` 時の文字列トリム）に留めること。プロパティフック内でデータベースクエリ、HTTP リクエスト、キャッシュ参照、イベント発火を**決して**実行してはならず、`readonly` と組み合わせてもならない（PHP はフック付きプロパティへの `readonly` を禁止している）。

## アンチパターン

```php
// BAD: Missing strict_types, untyped constant, loose switch, string callable
class DiscountCalculator
{
    const CAP = 5000;

    public function apply(array $amounts, $type)
    {
        $clean = array_map('intval', $amounts);

        switch ($type) {
            case 'seasonal':
                $rate = 0.10;
                break;
            case 'vip':
                $rate = 0.20;
        }

        return min(self::CAP, (int) round(array_sum($clean) * ($rate ?? 0)));
    }
}
```

```php
// GOOD: Strict types, typed constant, enum input, exhaustive match, first-class callable
<?php

declare(strict_types=1);

namespace App\Domain\Pricing;

final readonly class DiscountCalculator
{
    private const int MAX_DISCOUNT_CENTS = 5_000;

    /**
     * @param  list<int>  $lineItemCents
     */
    public function apply(array $lineItemCents, DiscountKind $kind): int
    {
        $positiveAmounts = array_filter($lineItemCents, $this->isPositive(...));

        $basisPoints = match ($kind) {
            DiscountKind::Seasonal => 1_000,
            DiscountKind::Vip => 2_000,
        };

        $rawDiscount = intdiv(array_sum($positiveAmounts) * $basisPoints, 10_000);

        return min(self::MAX_DISCOUNT_CENTS, $rawDiscount);
    }

    private function isPositive(int $cents): bool
    {
        return $cents > 0;
    }
}
```

## 検証チェックリスト

- [ ] 変更したすべての `.php` ファイルが `<?php` の直後に `declare(strict_types=1);` を持っている。
- [ ] すべてのクラス定数、プロパティ、引数、戻り値シグネチャに明示的なネイティブ型が付与されている。
- [ ] 親実装をオーバーライドするメソッドに `#[\Override]` が付与されている。
- [ ] `match` や `method(...)` で書ける箇所に新しい `switch` 文や文字列・配列 callable（`[$this, 'method']`）が追加されていない。
- [ ] PHP 8.4 構文（`private(set)`、プロパティフック）や Laravel 13 構文（`#[Fillable]`、`#[ObservedBy]`）が `composer.json` のバージョン制約と一致している。
