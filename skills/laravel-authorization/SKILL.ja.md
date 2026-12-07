---
name: laravel-authorization
description: >-
  Laravel のルート、FormRequest、Action 全体でサーバーサイド認可を強制する。
  リソースルール用のモデル Policy、非モデル権限用の Gate、スコープ付きルートバイン
  ディング、クライアント入力ではなく永続化済みモデルに対する IDOR 対策の所有権検証、
  およびロール別ルートテストマトリクスを扱う。エンドポイント保護、Policy/Gate 記述、
  テナント・ユーザー所有権検証、権限テスト時に使用する。Policy、Gate、403 認可、
  ロールチェック、マルチテナントアクセス制御、ルート保護時に発動する。
---

# サーバーサイド認可とアクセス制御

Blade、Vue、React 側でボタンを隠すこと、あるいは `JsonResource` からアクション URL を省くことは表示制御であって認可ではない。制限されたすべての参照および更新は、ドメインロジックを実行する前にサーバーサイドで権限を強制しなければならない。

## 基本ルール

### 1. モデルには Policy、非モデル権限には Gate、ミドルウェアは粗い外周のみ
- **ルール**:
  - モデル中心の認可は専用の Policy クラス（`InvoicePolicy`、規約または `#[UsePolicy(InvoicePolicy::class)]` で紐付け）へ配置する。
  - モデルに紐づかない権限（`view-financial-reports`、`impersonate-users`）は名前付き `Gate::define()` 定義へ配置する。
  - ロール・パーミッションミドルウェアは広範なルートグループ境界（例: `/admin/*` をスタッフアカウントに限定）に厳格に限定し、リソース単位の Policy 検証の代替にしてはならない。
- **理由**: `$user->isAdmin()` や `$user->id === $post->author_id` をコントローラや Action へ散在させると、要件変更時に権限ルールが必ず食い違うため。

```php
<?php

declare(strict_types=1);

namespace App\Policies;

use App\Enums\InvoiceStatus;
use App\Enums\MembershipRole;
use App\Models\Invoice;
use App\Models\User;

final class InvoicePolicy
{
    public function view(User $user, Invoice $invoice): bool
    {
        return $user->belongsToOrganization($invoice->organization_id);
    }

    public function refund(User $user, Invoice $invoice): bool
    {
        return $user->hasOrganizationRole($invoice->organization_id, [
            MembershipRole::Owner,
            MembershipRole::BillingAdmin,
        ]) && $invoice->status === InvoiceStatus::Paid;
    }
}
```

### 2. リクエスト境界で認可を委譲する
- **ルール**:
  - `FormRequest` を伴うエンドポイントでは `FormRequest::authorize()` を Policy へ委譲する（`$this->user()?->can('refund', $this->route('invoice')) ?? false`）。
  - `FormRequest` を持たない `GET` や `DELETE` エンドポイントでは、ルート定義に `->can('view', 'invoice')` を付与するか、コントローラの先頭行で `Gate::authorize('view', $invoice)` を呼び出す。
- **理由**: `toDTO()` や Action が走る前に無権限の呼び出しを拒否することで、部分的な副作用を防ぎ、一貫した `403 Forbidden` レスポンスを保証できるため。

### 3. 権限名はリソースに対するドメイン動詞で命名する
- **ルール**: Policy メソッドはアクター肩書（`isManager`、`canAdmin`）ではなくビジネス上の能力（`viewAny`、`view`、`create`、`update`、`delete`、`publish`、`refund`、`archive`）で命名する。
- **理由**: ロールは頻繁に増減する（例: `FinanceAuditor` ロールの追加）。動詞ベースの権限名にしておけば、コントローラやルートを 1 行も触らず Policy 内だけでロール変更を完結できるため。

### 4. クライアント送信の識別子に対して認可しない（IDOR 対策）
- **ルール**:
  - 常に DB から読み込まれた**永続化済みのルートバインドされたモデル**に対して認可を行い、ネストされたルート（`/organizations/{organization}/projects/{project}`）では `->scopeBindings()` を有効にして別親に属する子 ID が自動的に `404` になるようにする。
  - 作成・更新ペイロードが外部キー（`project_id`、`folder_id`）を参照する場合は、その対象モデルを DB から取得して操作ユーザーの権限を検証する（`Gate::authorize('attachDocument', $project)`）。リクエストボディで送られた `tenant_id` や `organization_id` を**決して**信用しない。
- **理由**: ユーザー認証（`auth` ミドルウェア）だけでは、リソース所有権の検証がない限りログイン済みユーザーが整数 ID を書き換えて他顧客のレコードを列挙・改ざんできてしまうため。

```php
// routes/api.php
Route::middleware(['auth:sanctum'])->prefix('v1')->scopeBindings()->group(function (): void {
    Route::get('/organizations/{organization}/invoices/{invoice}', ShowInvoiceController::class)
        ->can('view', 'invoice');

    Route::post('/organizations/{organization}/invoices/{invoice}/refunds', RefundInvoiceController::class);
});
```

### 5. ロール別ルート権限マトリクステスト
- **ルール**: 制限されたすべてのエンドポイントには、関連するすべてのアクター状態を網羅する Pest dataset テストを同梱する: 未認証ゲスト（`401` またはログインリダイレクト）、別組織・別所有者の認証ユーザー（`403` またはスコープ外 `404`）、同一組織内の下位権限メンバー（`403`）、および許可された各ロール（`200` / `201` / `204`）。
- **理由**: オーナーで成功することだけをテストしても、閲覧者や他テナントの攻撃者がブロックされることは証明できないため。

```php
dataset('unauthorized_invoice_refund_actors', [
    'same-org viewer' => fn (Organization $org): User => User::factory()->memberOf($org, MembershipRole::Viewer)->create(),
    'other-org owner' => fn (Organization $org): User => User::factory()->memberOf(Organization::factory()->create(), MembershipRole::Owner)->create(),
]);

it('forbids unauthorized users from refunding a paid invoice', function (Closure $makeActor): void {
    $organization = Organization::factory()->create();
    $invoice = Invoice::factory()->for($organization)->paid()->create();
    $actor = $makeActor($organization);

    $this->actingAs($actor)
        ->postJson("/api/v1/organizations/{$organization->id}/invoices/{$invoice->id}/refunds", [
            'reason' => 'Duplicate charge',
        ])
        ->assertForbidden();
})->with('unauthorized_invoice_refund_actors');
```

## アンチパターン

```php
// BAD: Trusts client-supplied organization_id and checks raw role string in controller
public function store(Request $request)
{
    if ($request->user()->role !== 'admin' && $request->input('organization_id') !== $request->user()->org_id) {
        abort(403);
    }

    return Project::create($request->all());
}
```

- インラインのロール文字列判定は Policy をバイパスし、複数組織所属やカスタムロールが導入された瞬間に破綻する。
- 文字列のリクエスト入力（`"42"`）と整数 `org_id`（`42`）に対する緩い不一致や型変換が、厳密チェックの欠如下でバグを招く。

## 検証チェックリスト

- [ ] 制限されたすべてのエンドポイントがサーバーサイドで Policy または Gate（`FormRequest::authorize()`、`->can()` ルートミドルウェア、または `Gate::authorize()`）を強制している。
- [ ] ネストされたリソースルートが `scopeBindings()` を使用し、親境界を越えて子モデルを取得できないようになっている。
- [ ] リクエストボディで送信された外部キー（`project_id`、`assignee_id`）が永続化済み行に対してテナント・ユーザーアクセス検証されている。
- [ ] Policy メソッドがロール名ではなくドメイン動詞で命名されている。
- [ ] Pest テストが制限ルートごとにゲスト（`401`）、クロステナント（`403`/`404`）、下位ロール（`403`）、許可ロール（`2xx`）の結果を検証している。
