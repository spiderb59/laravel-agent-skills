---
name: laravel-payments
description: >-
  Stripe、Paddle、Cashier、または直接ゲートウェイ連携における安全で冪等な決済処理を
  Laravel で強制する。サーバー側での整数金額計算、暗号署名検証済み Webhook を
  信頼できる唯一の情報源とする設計、event_id の重複排除、ロック下での enum 状態遷移、
  .env のみに限定したシークレット管理、本番公開チェックリストを伴うフィーチャーフラグ
  段階公開、およびフィクスチャテストを扱う。チェックアウト、サブスクリプション、請求
  Webhook、返金、決済ステータスフローの構築時に使用する。Stripe、Paddle、Cashier、
  チェックアウトセッション、決済 Webhook、請求状態、返金時に発動する。
---

# 決済・請求・Webhook の整合性

ブラウザからの決済完了リダイレクトは信頼できない UI として扱い、すべての Webhook 配信は偽造・重複・順不同で届きうるものとして設計する。

## 基本ルール

### 1. すべての金額とプラン価格はサーバー側で計算する
- **ルール**: 明細単価、数量、割引、税額、通貨合計はすべてサーバー側の DB またはカタログ定義から整数最小単位（`amount_cents`）で算出する。許可リスト照会なしにクライアント入力から金額、小計、あるいは任意のゲートウェイ `price_id` を受け取っては**ならない**。
- **理由**: リクエストボディから金額や未検証の価格 ID を読み取ると、購入者が DevTools を使って年額エンタープライズプランを `100` セントで購入できてしまうため。

### 2. 検証済みプロバイダ Webhook を信頼できる唯一の情報源とする
- **ルール**:
  - チェックアウトの戻り URL（`/billing/return?session_id=...`）は保留中・確認 UI の描画に**のみ**使用し、ブラウザリダイレクトで注文履行、座席付与、請求書の `Paid` 更新を行っては**ならない**。
  - 決済状態を進めるのは、プロバイダの暗号署名検証ミドルウェア（例: Cashier の `VerifyWebhookSignature` または SDK の生ペイロード署名検証）で保護された Webhook エンドポイント内部**のみ**とする。
- **理由**: 顧客はリダイレクト完了前にモバイルタブを閉じることがあり、逆に攻撃者は決済を完了せず直接 `/billing/return` を叩けるため。

### 3. 厳密な Webhook 冪等性のためにプロバイダ `event_id` を記録する
- **ルール**: 処理したすべての Webhook の一意なプロバイダ `event_id`（`evt_...`）を、ローカル状態を更新する同一の `DB::transaction()` 内で `UNIQUE` 制約付きの専用 `webhook_events` テーブルへ永続化する。すでに `event_id` が存在する場合は即座に短絡終了して `200 OK` を返す。
- **理由**: 決済ゲートウェイはネットワーク瞬断時に積極的なリトライを行い管理画面からの手動再送も許可しているため、`event_id` の重複排除がないと 1 回の課金でウォレット付与や物理発送が 2 回実行されるため。

```php
<?php

declare(strict_types=1);

namespace App\Actions\Billing;

use App\Enums\PaymentStatus;
use App\Events\PaymentCaptured;
use App\Models\Payment;
use App\Models\WebhookEvent;
use Illuminate\Support\Facades\DB;

final readonly class HandlePaymentSucceededWebhookAction
{
    public function __invoke(string $providerEventId, string $providerIntentId, int $capturedCents): void
    {
        DB::transaction(function () use ($providerEventId, $providerIntentId, $capturedCents): void {
            $alreadyProcessed = WebhookEvent::query()
                ->where('provider_event_id', $providerEventId)
                ->exists();

            if ($alreadyProcessed) {
                return;
            }

            $payment = Payment::query()
                ->where('provider_intent_id', $providerIntentId)
                ->lockForUpdate()
                ->firstOrFail();

            WebhookEvent::query()->create([
                'provider' => 'stripe',
                'provider_event_id' => $providerEventId,
                'processed_at' => now(),
            ]);

            if (! $payment->status->canTransitionTo(PaymentStatus::Paid)) {
                return;
            }

            if ($capturedCents !== $payment->expected_amount_cents) {
                throw new \DomainException("Captured amount {$capturedCents} mismatches expected {$payment->expected_amount_cents}.");
            }

            $payment->update([
                'status' => PaymentStatus::Paid,
                'paid_at' => now(),
            ]);

            PaymentCaptured::dispatch($payment->id);
        });
    }
}
```

### 4. ロック付きバッキング enum で順不同イベントを防御する
- **ルール**: ローカル決済状態は小規模な `string` バッキング enum（`Pending`、`Authorized`、`Paid`、`Failed`、`Refunded`）でモデル化し、`lockForUpdate()` + `canTransitionTo()` で遷移を保護する。遅延した `created` や `processing` Webhook が `Paid` の*後*に届いた場合は、逆遷移をきれいに無視して `200` を返す。
- **理由**: ゲートウェイは厳密な時系列順の配信を保証しないため、無防備な `$payment->update(['status' => $mappedStatus])` は順不同到着時に `Paid` を `Pending` へ巻き戻してしまうため。

### 5. シークレットは `.env` → `config/services.php` のみに置く
- **ルール**: API キーや Webhook 署名シークレットは `.env` から `config/services.php`（または Cashier の `config/cashier.php`）経由でのみ読み込む。テストキー・本番キーをコミットせず、非暗号化の管理画面フォームにゲートウェイシークレットを保存せず、Webhook 署名ヘッダや決済手段トークンをログ出力しない。
- **理由**: 管理画面で編集可能な決済シークレットは、読み取り専用の SQL 漏洩や管理画面 XSS バグをマーチャントアカウント全体の乗っ取りへ直結させるため。

### 6. デフォルト OFF のフィーチャーフラグと本番公開チェックリストで公開する
- **ルール**: 新しいチェックアウトフロー、料金ティア、ゲートウェイはデフォルト **OFF** のフィーチャーフラグ（`config('features.checkout_enabled', false)` または `laravel/pennant`）の背後に保護して出荷する。本番決済の有効化は、以下を確認した後の別個の運用ステップとして実施する:
  1. 本番用の公開キー・シークレットキー・Webhook 署名キーが設定され、`config:cache` に反映されていること。
  2. プロバイダ側の HTTPS Webhook エンドポイントに正確なイベント許可リストが登録されていること。
  3. 返金・失敗・キャンセル Webhook がローカル状態を正しく遷移させること。
  4. 法域で義務付けられた特定商取引法表記・利用規約・返金ポリシーページが公開されていること。
- **理由**: コードデプロイと決済有効化を切り離すことで、設定途中の本番キーや未登録 Webhook のまま実顧客の課金を受け付けてしまう事故を防げるため。

### 7. 実カードではなく署名付きプロバイダフィクスチャでテストする
- **ルール**: Pest では署名済み JSON Webhook フィクスチャ（テスト用署名シークレットで有効なテスト HMAC ヘッダを算出）と `Http::preventStrayRequests()` 下の `Http::fake()` を用いてチェックアウトと Webhook フローを検証し、ローカルの E2E スモーク確認にはプロバイダ CLI（`stripe listen` / `stripe trigger`）を使う。自動・手動を問わずテストに実カードを**決して**使わない。
- **理由**: 署名付きフィクスチャテストにより、署名拒否、リプレイ冪等性、順不同状態ガードを CI 上でミリ秒単位・決定的に証明できるため。

## アンチパターン

```php
// BAD: Trusts client amount, marks order paid on GET redirect, no webhook signature or idempotency
public function checkoutSuccess(Request $request, Order $order)
{
    $order->update([
        'paid_cents' => $request->query('amount'),
        'status' => 'paid',
    ]);

    FulfillOrderJob::dispatch($order);

    return view('checkout.thanks');
}
```

## 検証チェックリスト

- [ ] チェックアウト金額と価格 ID が 100% サーバー側で整数最小単位により解決されている。
- [ ] 成功・キャンセルリダイレクトコントローラが決済状態や履行ステータスを一切変更していない。
- [ ] Webhook ルートが JSON パース前に `$request->getContent()` に対する暗号署名を検証している。
- [ ] Webhook ハンドラが一意な `provider_event_id` 行をアトミックに記録し、`lockForUpdate()` 下で enum 遷移を保護している。
- [ ] すべてのゲートウェイ認証情報が `.env` から `config/*` 経由で解決され、新規決済フローがデフォルト OFF のフィーチャーフラグで保護されている。
- [ ] Pest テストが正当な署名付き Webhook、偽造署名（`401`/`403`）、重複 `event_id` リプレイ、順不同イベントを検証している。
