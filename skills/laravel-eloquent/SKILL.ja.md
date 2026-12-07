---
name: laravel-eloquent
description: >-
  Laravel における Eloquent ORM のパフォーマンス、Strict モード、およびクエリ規律を
  強制する。Model::shouldBeStrict()、N+1 クエリを防ぐ Eager ローディング、必要最小限の
  カラム選択、casts() メソッド型付け、グローバルスコープよりローカルスコープ、Blade や
  JsonResource 内クエリ禁止、chunkById()/lazyById()、カーソルページネーション、Action
  所有トランザクション、Strict モード準拠 Factory を扱う。モデル、リレーション、クエリ、
  Resource、Factory、Seeder の記述時に使用する。Eloquent モデル、N+1 修正、スコープ、
  キャスト、バッチクエリ、ページネーション時に発動する。
---

# Eloquent ORM とクエリ規律

N+1 クエリ、無防備な遅延ローディング、サイレントな属性切り捨ては、コードレビューの些細な指摘ではなく、開発環境で自動検出されるべき実行時バグとして扱う。

## 基本ルール

### 1. 本番環境以外で Eloquent Strict モードを有効化する
- **ルール**: `AppServiceProvider::boot()` 内で `Model::shouldBeStrict(! $this->app->isProduction());` を呼び出す。
- **理由**: `preventLazyLoading()`、`preventSilentlyDiscardingAttributes()`、`preventAccessingMissingAttributes()` が自動的に有効になり、開発・テスト中に N+1 読み込み、`$fillable` 未登録のマスアサインメント記述ミス、`select()` のカラム漏れを即時検出できるため。

```php
<?php

declare(strict_types=1);

namespace App\Providers;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\ServiceProvider;

final class AppServiceProvider extends ServiceProvider
{
    public function boot(): void
    {
        Model::shouldBeStrict(! $this->app->isProduction());
    }
}
```

### 2. アクセスするすべてのリレーションを Eager ローディングし、ホットパスのカラムを絞る
- **ルール**: View、`JsonResource`、またはエクスポート処理が参照するすべてのリレーション（`with()`、`withCount()`、`withExists()`）を Eager ローディングする。高負荷クエリでは必要なカラムのみを `select` し、Eager ローディングに必要な主キーおよび外部キーを必ず残す（`with('customer:id,name,email')`）。
- **理由**: 50 件のページネーション済み Resource 内で遅延ローディングが起きると 51 回のクエリ往復が発生し、巨大な `TEXT`/`JSON` カラムを含む `SELECT *` はメモリ浪費とカバリングインデックス無効化を招くため。

### 3. `casts()` で属性を型付けし、型付き `Relation` オブジェクトを返す
- **ルール**: キャストは `protected function casts(): array` 内に宣言する（可変 `datetime` より `immutable_datetime` を優先し、バッキング enum やカスタム `Castable` 値オブジェクトもここで指定する）。リレーションメソッドの戻り値型（`BelongsTo`、`HasMany`、`BelongsToMany`）とジェネリクス PHPDoc（`@return HasMany<InvoiceLine, $this>`）を明記する。ドメインコード間では生の整数 ID 配列ではなくモデルまたは Relation オブジェクトを受け渡す。
- **理由**: `immutable_datetime` は日付計算時の意図しない破壊的変更を防ぎ、型付き `Relation` メソッドはメソッドチェーン越しに PHPStan/Larastan の型推論を維持するため。

```php
<?php

declare(strict_types=1);

namespace App\Models;

use App\Enums\InvoiceStatus;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;

final class Invoice extends Model
{
    protected $fillable = [
        'customer_id',
        'number',
        'status',
        'subtotal_cents',
        'due_at',
        'paid_at',
    ];

    /**
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'status' => InvoiceStatus::class,
            'subtotal_cents' => 'integer',
            'due_at' => 'immutable_datetime',
            'paid_at' => 'immutable_datetime',
        ];
    }

    /**
     * @return BelongsTo<Customer, $this>
     */
    public function customer(): BelongsTo
    {
        return $this->belongsTo(Customer::class);
    }

    /**
     * @return HasMany<InvoiceLine, $this>
     */
    public function lines(): HasMany
    {
        return $this->hasMany(InvoiceLine::class);
    }
}
```

*（バージョン条件付き — Laravel 13+）*: Laravel 13+ を対象とするプロジェクトでは、表現力豊かなメソッドベースキャスト用に `casts()` を残しつつ、プロパティ定型文を `#[Fillable([...])]`、`#[Hidden([...])]`、`#[ScopedBy(...)]`、`#[ObservedBy(...)]` へ置き換えてもよい。

### 4. 再利用可能な制約はローカルスコープ、グローバルスコープは原則使わない
- **ルール**: 再利用可能な絞り込み条件はローカルスコープ（Laravel 12+ の `#[Scope]` メソッドまたは `scopeOverdue(Builder $query)`）もしくは専用のカスタム Eloquent `Builder` クラスとして定義する。グローバルスコープは、例外のないマルチテナント分離境界を除き避ける。
- **理由**: グローバルスコープはバックグラウンドジョブ、CLI レポート、ユニーク性検証、管理画面のクエリまで暗黙に書き換え、あちこちで壊れやすい `withoutGlobalScopes()` 呼び出しを強いるため。

### 5. Blade テンプレートや `JsonResource::toArray()` 内でクエリを実行しない
- **ルール**: Blade テンプレートや API Resource の内部でクエリビルダメソッド（`->count()`、`->where()->get()`、`Model::find()`）を一切実行しない。`JsonResource` 内では任意リレーションを `$this->whenLoaded('customer')`、件数集計を `$this->whenCounted('lines')` で保護する。
- **理由**: プレゼンテーションテンプレート内にクエリを隠すとコントローラのクエリ予算をすり抜け、データ量が増えるまで N+1 の退行に気づけなくなるため。

### 6. バッチ処理には `chunkById()` / `lazyById()`、大規模一覧には `cursorPaginate()`
- **ルール**: 大規模な結果セットは `lazyById()` または `chunkById()` で処理する。クエリの `WHERE` 句で絞り込んでいるカラムを更新する場合、単純なオフセット指定の `chunk()` は**決して**使わない。深いページや高トラフィックな API フィードには `cursorPaginate()` を使用する。
- **理由**: 絞り込み対象カラム（例: `where('notified_at', null)`）をオフセット `chunk()` の途中で更新すると、処理中に SQL オフセットがずれて対象行の半分がサイレントにスキップされるため。

### 7. Action 単位のトランザクションと Strict モード準拠 Factory
- **ルール**: 複数の書き込みを伴う Eloquent フローは Action 境界で `DB::transaction()` に包む。Factory や Seeder でも `$fillable` 外属性の直接書き換えではなく明示的なステートメソッド（`Invoice::factory()->paid()->for($customer)->has(InvoiceLine::factory()->count(3))`）を用いて Strict モード規約を守る。
- **理由**: 包摂するトランザクションのない部分書き込みは、処理途中のバリデーションや DB 障害時に孤立行を残すため。

## アンチパターン

```php
// BAD: Offset chunk() while mutating filtered column, plus N+1 query inside loop
Invoice::query()
    ->whereNull('reminded_at')
    ->chunk(200, function ($invoices): void {
        foreach ($invoices as $invoice) {
            SendReminderJob::dispatch($invoice->id, $invoice->customer->email);
            $invoice->update(['reminded_at' => now()]);
        }
    });
```

- `reminded_at` を更新すると `whereNull('reminded_at')` の結果集合が縮小する一方、オフセット `chunk()` は `OFFSET 200` を進めるため、ページごとに 200 件の該当請求書がスキップされる。
- `customer` が Eager ローディングされていないため、`$invoice->customer->email` がチャンクごとに 200 回の追加 `SELECT` クエリを発行する。

```php
// GOOD: Eager load required columns and iterate by primary-key cursor via lazyById()
Invoice::query()
    ->select(['id', 'customer_id', 'reminded_at'])
    ->with('customer:id,email')
    ->whereNull('reminded_at')
    ->lazyById(200)
    ->each(function (Invoice $invoice): void {
        SendReminderJob::dispatch($invoice->id, $invoice->customer->email);
        $invoice->update(['reminded_at' => now()]);
    });
```

## 検証チェックリスト

- [ ] `Model::shouldBeStrict(! $this->app->isProduction())` が有効化されており、テスト全体で通過している。
- [ ] Blade ビュー、`JsonResource`、またはループが参照するすべてのリレーションが Eager ローディング（`with` / `withCount`）されており、Resource が任意リレーションを `whenLoaded()` で保護している。
- [ ] モデルが `protected function casts(): array` でキャストを定義し（タイムスタンプには `immutable_datetime`）、すべてのリレーションメソッドに明示的な戻り値型を宣言している。
- [ ] 絞り込み対象行を更新するバッチジョブがオフセット `chunk()` ではなく `chunkById()` または `lazyById()` を使用している。
- [ ] 複数モデルへの書き込みが呼び出し元 Action 所有の `DB::transaction()` 内で実行されている。
