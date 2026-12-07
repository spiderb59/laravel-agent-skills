---
name: laravel-architecture
description: >-
  Laravel アプリケーションのアーキテクチャ規約（Controller -> FormRequest -> DTO ->
  Action -> Resource パイプライン、7 メソッド CRUD vs Invokable コントローラ、
  単方向 Action -> Service 依存境界、Contract、Service Provider、Concerns トレイト、
  Strategy マネージャ、パススルー Repository を排した Eloquent 活用、after-commit
  イベント規律、CQRS-lite）を定義する。機能設計、Controller/Action/Service/
  Contract/Provider/Trait/Strategy/Event 作成、またはディレクトリ構成決定時に
  使用する。新規エンドポイント、肥大化したコントローラ・モデルのリファクタリング、
  インターフェース設計、Repository 導入、app/ のモジュール化時に発動する。
---

# アプリケーションアーキテクチャ

HTTP トランスポート、ビジネス処理のオーケストレーション、および副作用を明確な単方向境界で分離し、投機的な抽象化レイヤーの導入を避ける。

## 基本ルール

### 1. 標準リクエストパイプライン
- **ルール**: 更新系リクエストは `Controller → FormRequest → 入力 DTO → Action → Resource（または Redirect）` の経路を通す。複雑な参照系は `Controller → FormRequest → Query → Resource` を通す。
- **理由**: 各レイヤーが単一責務（`FormRequest` が HTTP バリデーション、`DTO` が型付きデータ輸送、`Action` がトランザクション境界内のドメイン処理、`Resource` がプレゼンテーション整形）を担うため。

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Api\V1;

use App\Actions\Booking\ConfirmBookingAction;
use App\Data\Booking\ConfirmBookingData;
use App\Http\Requests\Booking\ConfirmBookingRequest;
use App\Http\Resources\BookingResource;
use App\Models\Booking;

final class ConfirmBookingController
{
    public function __invoke(
        ConfirmBookingRequest $request,
        Booking $booking,
        ConfirmBookingAction $confirmBooking,
    ): BookingResource {
        $dto = $request->toDTO(ConfirmBookingData::class, actor: $request->user(), booking: $booking);
        $confirmed = $confirmBooking($dto);

        return new BookingResource($confirmed);
    }
}
```

### 2. コントローラ: 7 つの CRUD 動詞または Invokable 単一アクション
- **ルール**: リソースコントローラは最大でも標準の 7 メソッド（`index`, `create`, `store`, `show`, `edit`, `update`, `destroy`）のみを実装する。CRUD 以外の操作（`confirm`, `refund`, `archive`, `export`）は、新しいサブリソースコントローラ（`BookingConfirmationController@store`）または Invokable 単一アクションコントローラ（`ConfirmBookingController`）として切り出す。コントローラメソッドは入力を受け取り、**1 つ**の Action（または Query）を呼び出してレスポンスを返すだけに留める。
- **理由**: カスタム動詞を追加し始めると、10 個のコンストラクタ依存を抱えた 800 行の手続き型コントローラに肥大化するため。

### 3. Action vs. Service: 厳格な単方向コールグラフ
- **ルール**: 依存方向を `Controller → Action → Service` の単方向に限定する。
  - **Action**（`final readonly` な Invokable クラス）は**1 つのビジネスユースケース**を実行し、`DB::transaction()` 境界を所有し、after-commit イベントやキュー投入ジョブをディスパッチする。
  - **Service** は再利用可能なドメイン計算やステートレスな機構（税額計算、スラッグ生成、外部ゲートウェイプロトコルアダプタ）を提供する。Service は**決して** Action を呼び出さず、ワークフロートランザクションを開かず、イベントやジョブもディスパッチしない。
- **理由**: Service と Action の双方向呼び出しは、コード再利用時にネストしたトランザクションや二重の副作用発火を引き起こすため。

```php
<?php

declare(strict_types=1);

namespace App\Actions\Booking;

use App\Data\Booking\ConfirmBookingData;
use App\Enums\BookingStatus;
use App\Events\BookingConfirmed;
use App\Models\Booking;
use App\Services\Pricing\TaxCalculator;
use Illuminate\Support\Facades\DB;

final readonly class ConfirmBookingAction
{
    public function __construct(
        private TaxCalculator $taxCalculator,
    ) {}

    public function __invoke(ConfirmBookingData $data): Booking
    {
        return DB::transaction(function () use ($data): Booking {
            $booking = Booking::query()->lockForUpdate()->findOrFail($data->booking->id);

            $taxCents = $this->taxCalculator->calculate($booking->subtotal_cents, $data->billingCountry);

            $booking->update([
                'status' => BookingStatus::Confirmed,
                'tax_cents' => $taxCents,
                'total_cents' => $booking->subtotal_cents + $taxCents,
                'confirmed_by_id' => $data->actor->id,
                'confirmed_at' => now(),
            ]);

            BookingConfirmed::dispatch($booking->id);

            return $booking->load(['guest', 'room']);
        });
    }
}
```

### 4. Eloquent 自体が Repository（および Contract・Provider・Trait・Strategy）
- **ルール**: 単一の Eloquent モデルをラップするだけのパススルー `OrderRepositoryInterface` / `EloquentOrderRepository` を作らない。Repository クラスが正当化されるのは、複数データソースを統合して DTO を返す場合、または意図的にフレームワーク非依存のドメインコアを保つ場合**のみ**である。同様の YAGNI 規律を Contract（外部サービス・切替可能ドライバ・テスト境界にのみ定義し `ChargePayment` のような能力名にする）、Service Provider（`register()` はバインドのみ、`boot()` は配線のみ、ビジネスロジック禁止）、`Concerns` トレイト（凝集した状態と振る舞いのみ、Service 依存を隠さない）、Strategy リゾルバ（2 つ以上の実アルゴリズムを Manager/Resolver で切替）にも適用する。これら 5 つの構成要素を設計・レビューする際は **[references/patterns.md](references/patterns.md)** を参照する。
- **理由**: パススルー Repository や実装が 1 つしかないインターフェースは、有用な境界を作らないままシグネチャを倍増させ、Eager ローディングを阻害するため。

### 5. 規模が `Domains/` を要求するまでは標準の `app/` 構成
- **ルール**: デフォルトでは標準の `app/` 構成（`app/Actions/`、`app/Data/`、`app/Queries/`、`app/Services/`、`app/Models/`）を採用する。`src/Domains/<Context>/` 構成は、明確な境界づけられたコンテキストを持つ大規模・複数チーム・長期運用のアプリケーションに限定する。
- **理由**: 中小規模コードベースを早期に 12 個のドメインディレクトリへ分割すると、結合度を下げないまま 3 ファイル構成の機能が深い名前空間へ散逸するため。

### 6. イベントは複数リアクタ向けの after-commit 副作用専用
- **ルール**: ドメインイベントは確定した事実に対して複数の独立した Listener が反応する場合**のみ**ディスパッチし、必ず `implements ShouldDispatchAfterCommit` を付与する。Listener は**反応するのみで判断しない**（通知・Webhook・投影をキュー投入するのみとし、主集約の状態遷移を検証・変更しない）。副作用が 1 つしかない場合は、Action から直接キュー投入ジョブや通知をディスパッチする。
- **理由**: 同期イベントを隠れた制御フローに使うと Action から処理の流れを追えなくなり、後続ステップでトランザクションがロールバックしても外部副作用が実行されてしまうため。

```php
<?php

declare(strict_types=1);

namespace App\Events;

use Illuminate\Contracts\Events\ShouldDispatchAfterCommit;
use Illuminate\Foundation\Events\Dispatchable;

final readonly class BookingConfirmed implements ShouldDispatchAfterCommit
{
    use Dispatchable;

    public function __construct(
        public int $bookingId,
    ) {}
}
```

### 7. デフォルトは CQRS-Lite、イベントソーシングは計測可能な必要性がある場合のみ
- **ルール**: 更新系の `Action` と複雑な参照系の `Query`（ダッシュボードやレポート用にページネーション済みモデルまたは参照用 DTO を返す専用クエリクラス）を分離する。不変の時系列リプレイや法規制上のイベント監査性が明確に求められない限り、コマンドバス・完全な CQRS 参照用 DB 投影・イベントソーシングを導入しない。
- **理由**: 更新トランザクションはロックと不変条件に関心がある一方、参照画面は結合と投影に関心があるため、両者を分けるだけでイベントストアの運用負荷なしに読み書きの摩擦の 95% を解消できるため。

## アンチパターン

```php
// BAD: Custom verb stuffed onto resource controller, DB transaction + queries + mail inside controller
class OrderController extends Controller
{
    public function refund(Request $request, int $id, RefundService $service)
    {
        $order = $this->orderRepository->find($id);
        DB::beginTransaction();
        $service->issueGatewayRefund($order, $request->input('amount'));
        $order->update(['status' => 'refunded']);
        Mail::to($order->customer_email)->send(new OrderRefundedMail($order));
        DB::commit();

        return response()->json($order);
    }
}
```

- カスタム動詞 `refund` が `OrderController` を肥大化させている（Invokable な `RefundOrderController` または `OrderRefundController@store` に分離すべきである）。
- 生の `$request->input()` が `FormRequest` と DTO の型付けをバイパスしている。
- `EloquentOrderRepository` が価値のない間接層を増やしている。
- 外部決済ゲートウェイ呼び出しと同期メール送信が開いたままの手動 DB トランザクション**内部**で実行され、生の `$order` が `JsonResource` なしでシリアライズされている。

## 検証チェックリスト

- [ ] リソースコントローラが標準 7 CRUD メソッドのみを公開し、カスタム操作は Invokable またはサブリソースコントローラに分離されている。
- [ ] コントローラメソッド内に `DB::transaction()` や Eloquent 書き込み呼び出しがなく、最大 1 つの `Action`（または参照 `Query`）のみを呼び出している。
- [ ] 依存方向が厳密に `Controller → Action → Service` となっており、Service が Action を呼び出したりイベント・ジョブをディスパッチしたりしていない。
- [ ] パススルー Eloquent Repository のインターフェースやクラスが作成されていない。
- [ ] 新規追加されたドメインイベントがすべて `ShouldDispatchAfterCommit` を実装し、可変なワークフロー制御ではなくスカラー ID または不変データのみを保持している。
