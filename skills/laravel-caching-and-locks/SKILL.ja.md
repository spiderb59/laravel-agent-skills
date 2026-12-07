---
name: laravel-caching-and-locks
description: >-
  Laravel における安全なキャッシュ運用と分散アトミックロックを強制する。生 Eloquent
  モデルではなくプリミティブ・配列・DTO のキャッシュ、明示的 TTL を伴うバージョン付き
  テナントスコープキー、Cache::flexible() によるスタンピード対策、解放が保証された
  アトミックな Cache::lock() 排他制御を扱う。クエリや計算結果のキャッシュ、キャッシュ
  無効化、スタンピード防止、並行更新の調停時に使用する。Cache::remember、
  Cache::flexible、Cache::lock、Redis キャッシュ、競合状態、キャッシュ無効化時に発動する。
---

# キャッシュ戦略とアトミック分散ロック

決定的な無効化経路を備えた軽量で不変な表現のみをキャッシュし、並行処理の調停には `Cache::has()` ではなくアトミックな分散ロックを使用する。

## 基本ルール

### 1. 生の Eloquent モデルをキャッシュへシリアライズしない
- **ルール**: キャッシュにはプレーンな配列、スカラー値、または `final readonly` DTO のみを保存する（モデルが必要な場合は主キー ID の配列をキャッシュして最新モデルを再取得する）。Eloquent `Model` や `Eloquent\Collection` をキャッシュ値として直接渡しては**ならない**。
- **理由**: シリアライズされた Eloquent モデルは隠れた DB 接続メタデータとロード済みリレーショングラフを抱え込んで Redis メモリを圧迫し、部分更新後に陳腐化したカラム値を返し、デプロイでプロパティやキャストが変わった際に `ErrorException` / デシリアライズ失敗を引き起こすため。

```php
<?php

declare(strict_types=1);

namespace App\Data\Catalog;

final readonly class PlanSummaryData
{
    public function __construct(
        public string $code,
        public string $name,
        public int $monthlyPriceCents,
    ) {}
}
```

### 2. 明示的 TTL を持つバージョン付き・テナントスコープキー
- **ルール**: キャッシュキー生成を名前空間・スキーマバージョン・テナント/ユーザースコープを含む専用ヘルパーまたはクエリクラスへ集約する（`"org:{$organizationId}:dashboard-stats:v1"`）。必ず明示的な TTL（`now()->addMinutes(15)` または秒数）を指定する。書き込み側 `DB::afterCommit()` 内の明示的かつテスト済みの `Cache::forget()` と対になっていない限り、`Cache::forever()` は使用しない。
- **理由**: スコープなしのキーはテナント間でデータを漏洩させ、バージョンなしのキーは無停止デプロイ中に新旧ワーカーが異なる形式を読み合って破損し、TTL なしのキーは一時的なバグを恒久的なデータ破損へ変えるため。

### 3. `Cache::flexible()` でホットキースタンピードを防ぐ
- **ルール**: 重いクエリや外部 API を背後に持つ高同時実行の共有読み取りでは、`Cache::remember()` ではなく `Cache::flexible($key, [freshSeconds, staleSeconds], fn () => ...)`（Laravel 11.23+ / 12–13）を使用する。
- **理由**: 人気の高い `Cache::remember()` キーが負荷時に期限切れを迎えると数百リクエストが同時にキャッシュミスを起こして同一の重いクエリで DB を踏み潰すが、`Cache::flexible()` はレスポンス返却後に 1 回だけ裏で再計算しつつわずかに古いデータを即時返却できるため。

```php
/** @var list<PlanSummaryData> $plans */
$plans = Cache::flexible(
    key: 'catalog:active-plans:v1',
    ttl: [300, 900],
    callback: static fn (): array => Plan::query()
        ->where('is_active', true)
        ->orderBy('sort_order')
        ->get(['code', 'name', 'monthly_price_cents'])
        ->map(static fn (Plan $plan): PlanSummaryData => new PlanSummaryData(
            code: $plan->code,
            name: $plan->name,
            monthlyPriceCents: $plan->monthly_price_cents,
        ))
        ->all(),
);
```

### 4. アトミックな `Cache::lock()` で Check-Then-Act 競合を排除する
- **ルール**: DB 外またはリクエストをまたぐクリティカルセクション（クーポン引換、OAuth トークン更新、外部同期トリガ、二重送信ガード）は `Cache::lock($name, $ttlSeconds)->block($waitSeconds, fn () => ...)` で保護する。`$lock->get()` で手動取得する場合は**必ず** `try { ... } finally { $lock->release(); }` で囲む。`Cache::has()` + `Cache::put()` でロックを模倣してはならない。
- **理由**: 同じミリ秒内に `Cache::has('refreshing')` を呼んだ 2 つのリクエストは双方とも `false` を受け取ってクリティカルセクションを同時実行してしまう一方、`block()` や `get()` へのクロージャ渡しは所有権トークン検証と例外時の自動解放を保証するため。

```php
<?php

declare(strict_types=1);

namespace App\Actions\Promotion;

use App\Models\Coupon;
use App\Models\User;
use Illuminate\Contracts\Cache\LockTimeoutException;
use Illuminate\Support\Facades\Cache;
use Illuminate\Validation\ValidationException;

final readonly class RedeemSingleUseCouponAction
{
    public function __invoke(User $user, string $normalizedCode): void
    {
        try {
            Cache::lock("coupon-redeem:{$normalizedCode}", seconds: 10)
                ->block(seconds: 3, callback: function () use ($user, $normalizedCode): void {
                    $coupon = Coupon::query()->where('code', $normalizedCode)->firstOrFail();

                    if ($coupon->redeemed_at !== null) {
                        throw ValidationException::withMessages([
                            'code' => ['This coupon has already been redeemed.'],
                        ]);
                    }

                    $coupon->update([
                        'redeemed_by_id' => $user->id,
                        'redeemed_at' => now(),
                    ]);
                });
        } catch (LockTimeoutException) {
            throw ValidationException::withMessages([
                'code' => ['Coupon redemption is currently busy. Please try again.'],
            ]);
        }
    }
}
```

### 5. DB コミット後にのみキャッシュを無効化する
- **ルール**: `Cache::forget()`（または Redis/Memcached 上のキャッシュタグフラッシュ）はトランザクション途中のコミット前ではなく、`DB::afterCommit()` 内または `ShouldDispatchAfterCommit` リスナーから発火する。
- **理由**: `COMMIT` 前にキーを消去すると、並行読み取りがキャッシュミスを起こして**古い**未コミットの DB 行を再読み込みし、TTL 全期間にわたって古いデータを再キャッシュしてしまうため。

## アンチパターン

```php
// BAD: Caches full Eloquent models forever without tenant scope, plus racy Cache::has() pseudo-lock
if (! Cache::has('syncing')) {
    Cache::put('syncing', true, 60);
    $projects = Project::with('tasks.comments')->get();
    Cache::forever('projects', $projects);
    Cache::forget('syncing');
}
```

- `'projects'` にテナント・ユーザースコープもスキーマバージョン接尾辞もなく、テナント A のロード済みモデルをテナント B へ配信してしまう。
- `Project::with(...)->get()` が例外を投げると `Cache::forget('syncing')` が実行されず、また `Cache::has('syncing')` は `Cache::put()` までの間の同時突入を許す。

## 検証チェックリスト

- [ ] キャッシュされたペイロードが厳密にスカラー、プレーン配列、または `readonly` DTO のみで構成され、Eloquent `Model` インスタンスを含まない。
- [ ] すべてのキャッシュキーが明示的なドメインスコープ（非グローバル時はテナント/ユーザー ID 等）とバージョン接尾辞（`:v1`）、および上限付き TTL を備えている。
- [ ] 高負荷な共有計算キャッシュでバックグラウンド更新中のわずかな陳腐化が許容される箇所に `Cache::flexible()` が使われている。
- [ ] 書き込み側の `Cache::forget()` 無効化が `DB::afterCommit()` 内で実行されている。
- [ ] 排他制御が `Cache::has()` + `Cache::put()` ではなく `Cache::lock(...)->block(...)`（または `$lock->release()` の `try / finally`）を使用している。
