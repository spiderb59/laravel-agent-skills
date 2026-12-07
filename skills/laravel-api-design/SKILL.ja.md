---
name: laravel-api-design
description: >-
  Laravel における REST・JSON API 設計規約を強制する。JsonResource によるレスポンス
  整形（生モデル返却禁止）、一貫したデータ・エラーエンベロープ、上限付きオフセットまたは
  カーソルページネーション、許可リストベースの絞り込み・ソート、/api/v1 URL バージョ
  ニング、正確な HTTP ステータスコード、レート制限、クエリを含まない Resource を扱う。
  JSON API、API コントローラ、JsonResource、ページネーション、エラーハンドリングの
  設計・レビュー時に使用する。REST API エンドポイント、JsonResource、API バージョ
  ニング、ページネーション、ステータスコード、API レート制限時に発動する。
---

# JSON API 設計と Resource 契約

JSON レスポンスはバージョン管理された公開契約として扱う。すべてのペイロードを明示的に整形し、すべての一覧クエリに上限を設け、Resource 経由で内部 DB スキーマや遅延クエリを漏洩させない。

## 基本ルール

### 1. すべてのレスポンスを `JsonResource` または出力 DTO で整形する
- **ルール**: すべての JSON エンドポイントから `JsonResource`（または `AnonymousResourceCollection` / 型付き出力 DTO Resource）を返し、Eloquent `Model`、`Collection`、`$model->toArray()` を直接返しては**ならない**。タイムスタンプは一貫して ISO-8601 文字列（`toIso8601String()`）でフォーマットする。
- **理由**: 生モデルを返すと外部 API 利用者が DB カラム名変更に直接結合し、誰かが `$hidden` を書き忘れた瞬間に新規追加カラムが自動露出するため。

```php
<?php

declare(strict_types=1);

namespace App\Http\Resources\V1;

use App\Models\Shipment;
use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

/**
 * @mixin Shipment
 */
final class ShipmentResource extends JsonResource
{
    /**
     * @return array<string, mixed>
     */
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->public_id,
            'status' => $this->status->value,
            'status_label' => $this->status->label(),
            'tracking_number' => $this->tracking_number,
            'items_count' => $this->whenCounted('items'),
            'order' => new OrderSummaryResource($this->whenLoaded('order')),
            'dispatched_at' => $this->dispatched_at?->toIso8601String(),
            'created_at' => $this->created_at?->toIso8601String(),
        ];
    }
}
```

### 2. `JsonResource::toArray()` 内で DB クエリを実行しない
- **ルール**: `JsonResource` 内のすべてのリレーション参照を `$this->whenLoaded('relation')` で、件数や集計を `$this->whenCounted('relation')` / `$this->whenAggregated(...)` で保護する。必要なリレーションは Resource を構築する前にコントローラの Query または Action 側で Eager ローディングしておく。
- **理由**: Resource 内で無条件に `$this->order` へアクセスすると、ページネーションされたコレクション全体でサイレントな N+1 クエリが発生する（あるいは `Model::shouldBeStrict()` 下で即座にクラッシュする）ため。

### 3. 一貫したレスポンスおよびエラーエンベロープ
- **ルール**: API 全体で Laravel 標準の `data` / `links` / `meta` ラッパーを統一する（リソースの半分だけ `withoutWrapping()` を呼ぶような不統一を避ける）。`Accept: application/json` のエラーレスポンスも `bootstrap/app.php` の `withExceptions()` で単一の予測可能な構造（`message`、`422` 時の `errors`、任意の機械可読 `code`）へ統一し、`APP_DEBUG=false` 時に SQL 詳細やファイルパスを漏洩させない。
- **理由**: 一覧エンドポイントが `{ data: [...] }`、単一取得がアンラップ済みオブジェクト、独自エラーが `{ err: "..." }` を返すと SDK やフロントエンドクライアントが破綻するため。

### 4. すべての一覧エンドポイントをページネーションする（大規模時は `cursorPaginate()`）
- **ルール**: すべての一覧エンドポイントをページネーションし、GET 用 `FormRequest` でクライアント要求件数に上限を設ける（`'per_page' => ['sometimes', 'integer', 'min:1', 'max:100']`）。高負荷フィード、アクティビティログ、無限スクロールには `cursorPaginate()` を優先し、明示的なページ番号ジャンプ（`?page=4`）が必要な場合のみ `paginate()` を使用する。
- **理由**: 上限のない `->get()` エンドポイントは開発環境の 50 行では動いても、顧客データが 10 万件に達した時点で PHP メモリ枯渇やタイムアウトを起こすため。

### 5. 初日から URL プレフィックスによるバージョニング（`/api/v1`）
- **ルール**: 公開 API、モバイル API、サードパーティ向け API は初日から明示的なバージョンプレフィックス（`/api/v1/...`）配下に配置し、バージョン名前空間付きのコントローラ・Resource（`App\Http\Controllers\Api\V1`、`App\Http\Resources\V1`）を用いつつ、背後の Action と DTO は共有する。
- **理由**: 外部クライアント公開後に `/v1` を後付けすると破壊的な URL 移行を強いることになる一方、HTTP コントローラ・Resource 層だけをバージョニングすれば `v1` と `v2` で同一のドメイン Action を共有できるため。

### 6. 正確な HTTP ステータスコードと名前付きレート制限
- **ルール**:
  - 正確なステータスコードを返す: `200 OK`（ボディを伴う参照・更新）、`201 Created`（`store` エンドポイント — `wasRecentlyCreated` なモデルを `JsonResource` で包むと Laravel が自動で `201` を返すか、`->response()->setStatusCode(201)` を指定）、`202 Accepted`（キュー投入済み処理）、`204 No Content`（`destroy` で `response()->noContent()`）、`401`（未認証）、`403`（無権限）、`404`（未存在・スコープ外）、`409`（状態競合）、`422`（バリデーション失敗）、`429`（レート制限超過）。
  - すべての API ルートグループに名前付き `RateLimiter::for('api', ...)` ミドルウェアを付与し、匿名・書き込み系エンドポイントには通常の認証済み参照より厳しい制限を分離設定する。
- **理由**: エラー時に `{ "success": false, "error": "Not found" }` と `200 OK` を返すと、HTTP キャッシュ、API ゲートウェイ、リトライクライアント、可観測性メトリクスが壊れるため。

## アンチパターン

```php
// BAD: Unversioned route returning unbounded raw Eloquent models, 200 status on errors, unguarded relation access
public function index(Request $request)
{
    if (! $request->user()) {
        return response()->json(['success' => false, 'msg' => 'Login required'], 200);
    }

    return Shipment::with('order')->orderBy($request->get('sort', 'id'))->get();
}
```

- 未認証リクエストに `401` ではなく独自キー付きの `200 OK` を返している。
- 生の `->get()` にページネーション上限がなく、`$request->get('sort')` が許可リストで検証されておらず、生 `Shipment` のシリアライズが内部整数主キーと外部キーを直接露出している。

## 検証チェックリスト

- [ ] すべての API コントローラメソッドが `JsonResource`、Resource コレクション、または `response()->noContent()`（`204`）を返しており、生の `Model` や `Collection` を返していない。
- [ ] `JsonResource::toArray()` 内のすべてのリレーションと件数が `whenLoaded()` / `whenCounted()` を使用し、タイムスタンプが `toIso8601String()` でシリアライズされている。
- [ ] 一覧エンドポイントが `per_page <= 100` 上限付きのページネーション（`cursorPaginate` または `paginate`）を行い、絞り込み・ソート入力が `Rule::in()` / `Rule::enum()` 許可リストで検証されている。
- [ ] 公開・外部向け API ルートが `/api/v1` 配下に配置され、名前付き `throttle:*` ミドルウェアが付与されている。
- [ ] Feature テストが正確な HTTP ステータスコード（`201`、`204`、`401`、`403`、`404`、`422`）と JSON 構造契約を検証している。
