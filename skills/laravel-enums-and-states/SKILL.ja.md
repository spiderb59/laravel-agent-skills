---
name: laravel-enums-and-states
description: >-
  Laravel における文字列バッキング enum と軽量な状態遷移を強制する。HasLabel 契約、
  共通 values()/labels() ヘルパー、match ベースの canTransitionTo() ガード、
  casts() によるモデルマッピング、Rule::enum() と tryFrom() による入力保護、
  ロック下での状態遷移、および DB ネイティブ ENUM ではなく文字列カラムを扱う。
  ステータス、種別、ロール、ライフサイクル状態機械のモデリング時に使用する。
  status カラム、状態遷移、PHP enum、注文・決済・予約ライフサイクル、または
  spatie/laravel-model-states 関連作業で発動する。
---

# バッキング enum と状態遷移

有限のドメイン集合やライフサイクルステータスは、文字列バッキング PHP enum、網羅的な `match` 遷移ガード、プレーンな `string` DB カラム、および行ロック付き Action 遷移でモデリングする。

## 基本ルール

### 1. `HasLabel` と共通ヘルパーを備えた文字列バッキング enum
- **ルール**: ドメイン enum は `string` バッキング（`enum OrderStatus: string`）で宣言し、小規模な `HasLabel` インターフェース（`label(): string`）を実装して、`values()` / `labels()` ヘルパーをトレイトで共有する。enum カラムはモデルの `casts()` メソッド内でキャストする。
- **理由**: 文字列バッキングにより、読めるデータベース行、安定した JSON ペイロード、自己文書化されたログをマジックナンバーの参照テーブルなしで実現できるため。

```php
<?php

declare(strict_types=1);

namespace App\Contracts;

interface HasLabel
{
    public function label(): string;
}
```

```php
<?php

declare(strict_types=1);

namespace App\Enums\Concerns;

trait InteractsWithBackedEnum
{
    /**
     * @return list<string>
     */
    public static function values(): array
    {
        return array_map(
            static fn (self $case): string => (string) $case->value,
            self::cases(),
        );
    }

    /**
     * @return array<string, string>
     */
    public static function labels(): array
    {
        $map = [];
        foreach (self::cases() as $case) {
            $map[(string) $case->value] = $case->label();
        }

        return $map;
    }
}
```

### 2. 網羅的 `match ($this)` による振る舞いと `canTransitionTo()`
- **ルール**: 状態述語および `canTransitionTo(self $target): bool` は、網羅的な `match ($this)` ブロック（`self` に対する `default` フォールバックなし）で enum 上に直接配置する。
- **理由**: 許可された遷移を 1 つの純粋で単体テスト可能な関数へ集約し、新しい case 追加時にコンパイル・静的解析レベルのレビューを強制できるため。

```php
<?php

declare(strict_types=1);

namespace App\Enums;

use App\Contracts\HasLabel;
use App\Enums\Concerns\InteractsWithBackedEnum;

enum OrderStatus: string implements HasLabel
{
    use InteractsWithBackedEnum;

    case Pending = 'pending';
    case Paid = 'paid';
    case Shipped = 'shipped';
    case Delivered = 'delivered';
    case Cancelled = 'cancelled';

    public function label(): string
    {
        return match ($this) {
            self::Pending => 'Pending Payment',
            self::Paid => 'Paid',
            self::Shipped => 'Shipped',
            self::Delivered => 'Delivered',
            self::Cancelled => 'Cancelled',
        };
    }

    public function canTransitionTo(self $next): bool
    {
        return match ($this) {
            self::Pending => in_array($next, [self::Paid, self::Cancelled], true),
            self::Paid => in_array($next, [self::Shipped, self::Cancelled], true),
            self::Shipped => $next === self::Delivered,
            self::Delivered, self::Cancelled => false,
        };
    }
}
```

### 3. マイグレーションには `string` カラムを使い、DB ネイティブ `ENUM` は使わない
- **ルール**: enum 属性は明示的な PHP enum デフォルト値を持つプレーンな `string` カラム（`$table->string('status', 32)->default(OrderStatus::Pending->value)->index()`）へ保存する。`$table->enum(...)` は**決して**使用しない。
- **理由**: DB ネイティブの `ENUM` カラムは case 変更時にテーブル再構築や `ALTER TYPE` の手間を発生させ、環境間の差異やテスト時の SQLite での挙動不整合を生むため。

```php
Schema::create('orders', function (Blueprint $table): void {
    $table->id();
    $table->string('status', 32)->default(OrderStatus::Pending->value)->index();
    $table->timestamps();
});
```

### 4. 境界バリデーション・`tryFrom()`・ルートバインディング
- **ルール**:
  - `FormRequest` では `Rule::enum(OrderStatus::class)->only([...])` または `->except([...])` で許可対象 case を検証し、`$this->enum('status', OrderStatus::class)` で読み取る。
  - 未検証の外部文字列に対して `Enum::from($input)` を**決して**呼ばない（未知の値で `ValueError` を投げ `500` を返してしまう）。`tryFrom()` を使い、`null` を `422` で拒否する。
  - ルートシグネチャにバッキング enum を直接型指定し（`Route::get('/orders/status/{status}', ...)`）、不正セグメント時に Laravel が自動で `404` を返すようにする。
- **理由**: 不正なクライアント enum 文字列を `500` 例外としてエラー監視へ漏らさず、`4xx` のバリデーション・ルーティング層で安全に処理するため。

### 5. プレーン enum vs. `spatie/laravel-model-states`
- **デフォルト**: プレーンな PHP enum + Action 内の `canTransitionTo()` ガードでアプリケーションの状態ライフサイクルの約 90% をカバーできる。
- **`spatie/laravel-model-states` を採用する条件**: 個々の遷移が複雑な遷移ごとのコンストラクタ依存・ペイロードを持つ場合、またはポリモーフィックな状態振る舞いが単一の読みやすい `match` に収まりきらなくなった場合のみ。

### 6. ロック下で遷移を実行し、after-commit イベントを発火する
- **ルール**: `DB::transaction()` 内で `lockForUpdate()` を使って現在ステータスを読み取り検証する（またはアトミックな `where('status', $expected)->update(...)` を実行して影響行数 `1` を確認する）。後続の副作用は `ShouldDispatchAfterCommit` イベント経由で発火する。
- **理由**: 行ロックや条件付き更新がない場合、並行する 2 通の Webhook 配信や二重クリックがともに `Pending` を観測して `canTransitionTo(Paid)` を通過し、発送処理を 2 回実行してしまうため。

```php
return DB::transaction(function () use ($orderId, $target): Order {
    $order = Order::query()->lockForUpdate()->findOrFail($orderId);

    if (! $order->status->canTransitionTo($target)) {
        throw ValidationException::withMessages([
            'status' => ["Cannot transition order from {$order->status->value} to {$target->value}."],
        ]);
    }

    $order->update(['status' => $target]);
    OrderStatusChanged::dispatch($order->id, $target);

    return $order;
});
```

## アンチパターン

```php
// BAD: Native DB ENUM column, raw Enum::from() on request input, unlocked status check
Schema::create('orders', function (Blueprint $table): void {
    $table->enum('status', ['pending', 'paid', 'shipped']);
});

public function updateStatus(Request $request, Order $order)
{
    $next = OrderStatus::from($request->input('status'));
    if ($order->status !== OrderStatus::Cancelled) {
        $order->update(['status' => $next]);
    }
}
```

- `$table->enum()` は将来の case 追加をスキーマ DDL 変更に縛り付ける。
- `OrderStatus::from()` は任意の文字列に対して未処理の `500 ValueError` を投げる。
- `!== Cancelled` のような否定チェックは不正な逆遷移（`Delivered → Pending`）を許し、並行リクエスト下で競合する。

## 検証チェックリスト

- [ ] すべてのステータス・種別 enum が `string` バッキングで `label()` を実装し、新規 case を隠す `default` 分岐のない網羅的 `match ($this)` を使用している。
- [ ] Eloquent モデルが `protected function casts(): array` 内で enum カラムをキャストしている。
- [ ] マイグレーションが `->default(Case::Default->value)` 付きの `string` カラムを宣言し、`$table->enum()` を一切使用していない。
- [ ] リクエスト境界で `Rule::enum()` + `$request->enum()` または `tryFrom()` を使用し、未検証入力に `Enum::from()` を呼んでいない。
- [ ] 状態遷移が `lockForUpdate()` またはアトミックな `where('status', $current)` 更新を含むトランザクション内で実行され、副作用がコミット後にディスパッチされている。
