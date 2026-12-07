---
name: laravel-http-integrations
description: >-
  Laravel における堅牢な外部 HTTP 連携を強制する。config('services.*') から設定される
  専用の型付きゲートウェイ・クライアントクラス、connectTimeout() と timeout() の必須化、
  DB::transaction() 外での HTTP 実行、冪等な選択的リトライ、ドメイン例外への変換、
  Http::preventStrayRequests() を使ったフィクスチャテストを扱う。外部 REST や
  Webhook API 呼び出し、SDK ラッパー構築、サードパーティ HTTP テスト時に使用する。
  Http:: ファサード、Saloon、外部 API クライアント、サードパーティ Webhook、
  API タイムアウト、リトライ設計時に発動する。
---

# 外部 HTTP 連携とサードパーティゲートウェイ

外部ネットワーク呼び出しは、自社のデプロイサイクルとは無関係に失敗し、遅延し、スキーマが変化する。すべてのサードパーティ API は、厳格なタイムアウトを備え DB ロックを開放した型付きゲートウェイの背後に隔離する。

## 基本ルール

### 1. すべての上流 API を型付きクライアントクラスでラップする
- **ルール**: 外部ベンダーごとに専用クライアントクラス（例: `App\Integrations\Carrier\CarrierClient`、または Saloon コネクタ）を切り出し、`config('services.<vendor>')` のみから設定を読み込む（`env()` は禁止）。型付き引数・DTO を受け取り、`final readonly` なレスポンス DTO を返し、上流エラーをドメイン例外へ変換する。生のベンダー連想配列をコントローラや Action へ返してはならない。
- **理由**: `Http::withToken(...)->post('https://...')` を Action 群へ散在させると認証ヘッダが重複し、ベンダーが JSON フィールド名を変更した際に複数ファイルを横断検索する羽目になるため。

```php
<?php

declare(strict_types=1);

namespace App\Integrations\Carrier;

use App\Integrations\Carrier\Data\LabelQuoteData;
use App\Integrations\Carrier\Exceptions\CarrierUnavailableException;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\PendingRequest;
use Illuminate\Support\Facades\Http;

final readonly class CarrierClient
{
    public function __construct(
        private string $baseUrl,
        private string $apiToken,
    ) {
        if ($this->apiToken === '') {
            throw new \RuntimeException('Missing services.carrier.api_token configuration.');
        }
    }

    public function quoteLabel(string $postalCode, int $weightGrams): LabelQuoteData
    {
        try {
            $response = $this->request()->get('/v2/quotes', [
                'destination_postal_code' => $postalCode,
                'weight_grams' => $weightGrams,
            ]);
        } catch (ConnectionException $exception) {
            throw new CarrierUnavailableException('Carrier quote request timed out.', previous: $exception);
        }

        if ($response->serverError() || $response->status() === 429) {
            throw new CarrierUnavailableException("Carrier returned HTTP {$response->status()}.");
        }

        $response->throw();

        return new LabelQuoteData(
            rateId: (string) $response->json('data.rate_id'),
            amountCents: (int) $response->json('data.amount_cents'),
            currency: (string) $response->json('data.currency'),
        );
    }

    private function request(): PendingRequest
    {
        return Http::baseUrl($this->baseUrl)
            ->withToken($this->apiToken)
            ->acceptJson()
            ->connectTimeout(3)
            ->timeout(8);
    }
}
```

### 2. すべての呼び出しに明示的な `connectTimeout()` と `timeout()` を設定する
- **ルール**: すべての `PendingRequest` または `Http::macro` に `connectTimeout()`（通常 `2–3` 秒）と `timeout()`（通常 `5–15` 秒）の双方を設定する。
- **理由**: 明示的な上限がない場合、応答しない上流ベンダーが 1 呼び出しあたり 30 秒以上 PHP-FPM ワーカーやキューワーカーを占有し、ベンダーの遅延がサイト全体の停止へ連鎖するため。

### 3. ネットワーク I/O をまたいで `DB::transaction()` を開いたままにしない
- **ルール**: `DB::transaction()` の内部で外部 HTTP リクエストを実行してはならない。代わりに次の順序をとる:
  1. 短いトランザクションでローカルの意図・レコードを `Pending` 状態として永続化しコミットする。
  2. いかなる DB トランザクションの外で外部 HTTP 呼び出しを実行する（非同期でよいフローはキュー投入ジョブ内が望ましい）。
  3. 2 つ目の短いトランザクションを開いてレコードを `Completed` または `Failed` へ遷移させる。
- **理由**: 8 秒間の HTTP 呼び出し中にトランザクションを開き続けるとコネクションプールの DB 接続がピン留めされ、無関係なトラフィックと行・インデックスロックが競合してデッドロックや接続枯渇を引き起こすため。

### 4. 冪等なリクエストと一時的障害のみをリトライする
- **ルール**: `->retry(...)` は本質的に冪等なメソッド（`GET`、`HEAD`、`PUT`、`DELETE`）または決定的な `Idempotency-Key` ヘッダを付与した `POST` リクエストに**のみ**設定する。`when:` クロージャを渡し、`ConnectionException`、`429`、`5xx` レスポンス（`throw: false`）のみをリトライ対象とし、`400`、`401`、`403`、`422` は決してリトライしない。
- **理由**: 非冪等な `POST /charges` や `POST /shipments` に盲目的な `->retry(3, 200)` を付けると読み取りタイムアウト時に二重出荷が発生し、決定的な `422` バリデーションエラーまで 3 倍リトライしてクォータを浪費するため。

```php
$response = $this->request()
    ->withHeaders(['Idempotency-Key' => "shipment-label-{$shipmentId}"])
    ->retry(
        times: 3,
        sleepMilliseconds: 250,
        when: static fn (\Throwable $e): bool => $e instanceof ConnectionException,
        throw: false,
    )
    ->post('/v2/labels', $payload);
```

### 5. `Http::preventStrayRequests()` 下ですべてのクライアント経路をテストする
- **ルール**: テストセットアップで `Http::preventStrayRequests()` を有効化し、`Http::fake()` フィクスチャを用いてクライアントの全メソッドについて `200` 正常応答、`422` クライアント拒否、`429`/`503` 上流障害、`ConnectionException` タイムアウト（`Http::failedConnection()`）をテストする。
- **理由**: 未テストの `500` やタイムアウト分岐こそが、実際のサードパーティ障害発生時に最初に実行されるパスであるため。

## アンチパターン

```php
// BAD: Outbound HTTP inside DB::transaction(), runtime env(), no timeout, blind retry on POST
DB::transaction(function () use ($order): void {
    $order->lockForUpdate();

    $res = Http::withToken(env('CARRIER_KEY'))
        ->retry(3, 500)
        ->post('https://api.carrier.example/v2/labels', ['order_id' => $order->id])
        ->json();

    $order->update(['tracking_number' => $res['tracking']]);
});
```

- 配送業者が遅延すると `DB::transaction()` + `lockForUpdate()` が最大 `3 × 30s = 90s` 開いたままになる。
- `env('CARRIER_KEY')` は `config:cache` 下で壊れ、`Idempotency-Key` なしの `POST` は読み取りタイムアウト時に送り状を 3 枚購入し、`$res['tracking']` はレスポンス形式が変わった際に未定義キーエラーを投げる。

## 検証チェックリスト

- [ ] 外部 API 呼び出しが `config('services.*')` から認証情報を読み込む専用クライアント・コネクタクラスに隔離されている（ServiceProvider で適切にバインドされている）。
- [ ] すべての `Http` リクエストが明示的な `connectTimeout()` と `timeout()` を定義している。
- [ ] 開いた `DB::transaction()` クロージャの内部で外部 HTTP 呼び出しが一切実行されていない。
- [ ] リトライが冪等な呼び出し（または `Idempotency-Key` 付きリクエスト）のみに適用され、一時的ネットワーク障害・`5xx`・`429` のみを対象としている。
- [ ] クライアントメソッドが型付き `final readonly` DTO を返し、Pest テストが `Http::preventStrayRequests()` 下で `2xx`、`4xx`、`5xx`、`Http::failedConnection()` を検証している。
