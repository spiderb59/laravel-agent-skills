---
name: laravel-testing
description: >-
  Laravel における Pest を用いた自動テストアーキテクチャと実行規律を強制する。
  Feature テスト優先の HTTP/Action テスト、完全にフレームワーク非依存の Unit テスト、
  Http::preventStrayRequests()、Pest Arch プリセットとレイヤーアサーション、手動
  フィクスチャ配列を排した Model Factory、バリデーション/enum/権限マトリクス用
  dataset、並列実行、およびテスト実行結果の報告義務を扱う。テストの記述・リファクタ
  リング・実行時に使用する。Pest テスト、Feature vs Unit テスト、アーキテクチャテスト、
  Factory、dataset、テストスイート構築時に発動する。
---

# Pest による自動テスト

テストは記述・説明するだけではなく、必ず実行する。テストコマンドを実行しその結果を報告していないコード変更は未完了である。

## 基本ルール

### 1. Pest デフォルト: Feature テスト優先、Unit テストはフレームワーク非依存のみ
- **ルール**:
  - 新規テストスイートのデフォルトテストランナーとして **Pest** を採用する。
  - 実際の `HTTP → FormRequest → DTO → Action → Database/Queue/Event` の縦断スライスを検証する **Feature テスト**（`tests/Feature`、`LazilyRefreshDatabase` 使用）を基本とする。
  - **Unit テスト**（`tests/Unit`）は **100% フレームワーク非依存**に保つ（`Tests\TestCase` のコンテナ起動禁止、Eloquent クエリ禁止、`RefreshDatabase` 厳禁）。`tests/Unit` は純粋な値オブジェクト、計算ロジック、パーサ、enum の `canTransitionTo()` グラフ専用とし、DB やコンテナに触れるテストはすべて `tests/Feature` へ置く。
- **理由**: `tests/Unit` 内で Laravel と SQLite を起動すると、実際の HTTP・ミドルウェア配線をスキップしたまま純粋な Unit テストのミリ秒単位のフィードバックループを破壊するため。

### 2. 迷走ネットワーク呼び出しを遮断し、時刻を決定的に固定する
- **ルール**: `tests/Pest.php`（または `TestCase::setUp()`）でグローバルに `Http::preventStrayRequests()` を有効化する。有効期限ウィンドウ、トライアル期間、スケジュール済みタイムスタンプを検証する際は `$this->freezeTime()` または `travelTo()` を使用する。
- **理由**: モックされていないサードパーティ HTTP 呼び出しはローカルではサンドボックスキーで通過し、CI ランナー上で失敗する（または本番ベンダー課金を発生させる）ため。

```php
<?php

declare(strict_types=1);

use Illuminate\Foundation\Testing\LazilyRefreshDatabase;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

pest()->extend(TestCase::class)
    ->use(LazilyRefreshDatabase::class)
    ->beforeEach(function (): void {
        Http::preventStrayRequests();
    })
    ->in('Feature');
```

### 3. Pest アーキテクチャテスト（`tests/Arch.php`）でレイヤー境界を強制する
- **ルール**: Pest 組み込みプリセット（`php()`、`security()`）を有効化し、強制可能なプロジェクト構造ルールを `tests/Arch.php` に記述する。最初から**今日パスする**ルールのみを導入する（レガシーアプリでは新規フォルダから段階的に締める） — チームが削除またはスキップしたアーキテクチャテストは何も守らない。
- **理由**: 自動アーキテクチャアサーションにより、`dd()`、`env()`、コントローラからの直接 `DB::` クエリ、同期ジョブ等をコードレビュー開始前に 1 秒未満で検出できるため。

```php
<?php

declare(strict_types=1);

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Support\Facades\DB;

arch()->preset()->php();
arch()->preset()->security();

arch('controllers never touch Models or the DB facade directly')
    ->expect('App\Http\Controllers')
    ->not->toUse([
        DB::class,
        'App\Models',
    ]);

arch('actions are final and invokable')
    ->expect('App\Actions')
    ->toBeClasses()
    ->toBeFinal()
    ->toBeInvokable();

arch('DTOs are final')
    ->expect('App\Data')
    ->toBeClasses()
    ->toBeFinal();

arch('jobs are queued asynchronously')
    ->expect('App\Jobs')
    ->toBeClasses()
    ->toImplement(ShouldQueue::class);
```

*（注記: コントローラシグネチャで Eloquent ルートモデルバインディングを使用する場合は、コントローラルールの禁止対象を `Illuminate\Support\Facades\DB` と `Illuminate\Database\Eloquent\Builder` に絞ってモデルの型ヒントを許可するか、`FormRequest`/DTO 側でルートキーを解決する。）*

### 4. 常に Factory を使い、組み合わせマトリクスには Pest Dataset を使う
- **ルール**:
  - 永続化済みテストデータは名前付きステートメソッドを持つ Model Factory（`Subscription::factory()->pastDue()->for($organization)->create()`）のみで構築し、テスト内に手書きの `Model::create([...])` 属性配列を書かない。
  - バリデーションルール、enum 遷移表、防御的同期 4 ケースマトリクス、ロール権限マトリクスは Pest の `datasets`（`->with([...])`）で網羅する。
- **理由**: 手書きの `Model::create()` 配列はテーブルへ必須カラムが追加されるたびに 80 個のテストファイルで破損する一方、`datasets` は 12 個のエッジケースを 15 行で読みやすくテストできるため。

```php
it('rejects invalid order quantity inputs', function (mixed $invalidQuantity): void {
    $user = User::factory()->create();
    $product = Product::factory()->create();

    $this->actingAs($user)
        ->postJson('/api/v1/orders', [
            'product_id' => $product->id,
            'quantity' => $invalidQuantity,
        ])
        ->assertUnprocessable()
        ->assertJsonValidationErrors(['quantity']);
})->with([
    'zero' => 0,
    'negative' => -3,
    'above cap' => 10_001,
    'non-numeric' => 'twelve',
]);
```

### 5. 並列実行の分離性とテスト実行の必須化
- **ルール**: すべてのテストを `php artisan test --parallel` で安全に実行できるよう保つ（`Storage::fake('private')`、`fake()->unique()` による一意属性、共有静的ミュータブル状態の排除）。作業完了を宣言する前に必ず `php artisan test --parallel`（または対象ファイルのテストに続けてスイート全体）を実行し、正確な pass/fail 件数を報告する。
- **理由**: 並列実行は数分の CI 実行時間を数秒へ短縮し、隠れたファイルシステムやキャッシュの衝突を即座に露呈させるため。

## アンチパターン

```php
// BAD: "Unit" test booting RefreshDatabase, manual Model::create array, no HTTP/Authz coverage
namespace Tests\Unit;

class OrderTest extends \Tests\TestCase
{
    use \Illuminate\Foundation\Testing\RefreshDatabase;

    public function test_order(): void
    {
        $order = Order::create(['user_id' => 1, 'total_cents' => 500, 'status' => 'pending']);
        $this->assertNotNull($order->id);
    }
}
```

- フレームワーク全体を起動してマイグレーションを実行しているにもかかわらず `Tests\Unit` に配置されている。
- `'user_id' => 1` をハードコードし（外部キー制約や並列実行で失敗する）、Eloquent 自体の `INSERT` 挙動以上のものを何も検証していない。

## 検証チェックリスト

- [ ] `tests/Unit` 配下のファイルが `Tests\TestCase` を継承せず、`RefreshDatabase` / `LazilyRefreshDatabase` を使用していない。
- [ ] すべての Feature テストで `Http::preventStrayRequests()` が有効化されている。
- [ ] `tests/Arch.php` がパスし、Controller・Action・DTO・Job の構造不変条件を強制している。
- [ ] テストレコードが Model Factory で構築され、マトリクス境界が Pest `datasets` を使用している。
- [ ] `php artisan test --parallel`（または `vendor/bin/pest --parallel`）が実際に実行され、コンソール結果が報告されている。
