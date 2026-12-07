---
name: laravel-models-and-relationships
description: >-
  Laravel における Eloquent モデルの構造・メンバ記述順序およびリレーション設計を
  強制する。厳格なクラスセクション順序（IDE-helper Docblock、トレイト、$fillable、
  casts()、リレーション、ローカルスコープ、小規模ヘルパー）、ビジネスロジックを持たない
  型付き単数・複数命名 Relation メソッド、->using() によるカスタムピボットモデル、
  withDefault() と Through リレーション規律、Concerns トレイト、Observer 境界を扱う。
  Eloquent モデル、リレーション、ピボットテーブル、モデルトレイト、Observer の作成・
  リファクタリング・レビュー時に使用する。Eloquent モデル構成、BelongsTo/HasMany/
  BelongsToMany、カスタム Pivot、hasManyThrough、モデルトレイト、Observer 時に発動する。
---

# Eloquent モデル構造とリレーション規律

Eloquent モデルは予測可能なデータとリレーションの定義に留め、複数集約をまたぐトランザクション、外部 HTTP 呼び出し、トランザクションメールのゴミ捨て場にしない。

## 基本ルール

### 1. 厳格な上から下へのモデル記述順序
- **ルール**: すべての Eloquent モデルの中身は次の正確な上から下の順序で宣言し、デフォルトではそれ以外を追加しない:
  1. **クラス Docblock** — 人が読むクラス要約（ある場合）に続けてコミット済みの `barryvdh/laravel-ide-helper` ブロックを置く（[IDE Helper によるモデル PHPDoc](../laravel-quality-gates/references/phpdoc.md#2-models-generated-docblocks-via-ide-helper) を参照）。
  2. **使用トレイト** — `HasFactory`、`SoftDeletes`、および凝集した `App\Models\Concerns\*` トレイト。
  3. **`$fillable`** — 明示的なマスアサインメント許可リスト。
  4. **`casts()`** — `protected function casts(): array`。
  5. **リレーション** — 型付き `Relation` メソッド。
  6. **ローカルスコープ** — 再利用可能なクエリフィルタ。
  7. **小規模な単一モデルヘルパー** — 純粋な述語や整形ヘルパー（`isOverdue(): bool`）。
- **理由**: 順序を統一することで、開発者やエージェントが 300 行のモデルを読む際も不要なメソッドをかき分けずにキャスト・リレーション・スコープを即座に見つけられるため。

### 2. 複数モデルの書き込みや副作用はモデルではなく Action に置く
- **ルール**: 他集約を変更する、DB トランザクション（`DB::transaction()`）を開く、メール・通知を送信する、あるいは外部 API を呼び出す振る舞いはすべて **Action**（`laravel-architecture`）に配置し、モデルメソッドには置かない。モデルヘルパーは `$this` 自身の属性のみを読み取るか、単一カラムの簡単な状態判定のみを行う。
- **理由**: `$order->complete()` のようなメソッド内にメール送信・決済呼び出し・他テーブル書き込みを隠すと、無害な Factory セットアップやデータ移行までが本番の副作用を発火させてしまうため。

### 3. 単数・複数命名を備えた型付きの純粋なリレーションメソッド
- **ルール**:
  - すべてのリレーションに明示的なネイティブ戻り値型（`BelongsTo`、`HasOne`、`HasMany`、`BelongsToMany`、`MorphTo`、`MorphMany`、`HasOneThrough`、`HasManyThrough`）とジェネリクス PHPDoc（`@return HasMany<OrderLine, $this>`）を宣言する。
  - 対 1 リレーションは**単数形**（`author()`、`organization()`、`latestInvoice()`）、対多リレーションは**複数形**（`lines()`、`tags()`、`auditEntries()`）で命名する。
  - メソッド本体はリレーション生成呼び出しと静的なスキーマ・並び順制約（`->orderBy('position')`、`->withTimestamps()`）のみに限定し、リレーション定義内で `auth()`、`request()`、セッション状態の読み取りや実行時ビジネスルールによる分岐を**決して**行わない。
- **理由**: リレーションメソッドは `auth()->user()` や `request()` が `null` になる HTTP リクエスト・キューワーカー・Artisan コマンド・Eager ローディングクロージャのすべてで同一に動作する必要があるため。

```php
<?php

declare(strict_types=1);

namespace App\Models;

use App\Enums\ProjectStatus;
use App\Models\Concerns\HasArchivableScope;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;
use Illuminate\Database\Eloquent\Relations\HasMany;

/**
 * Customer delivery workspace owned by a single organization.
 *
 * @property int $id
 * @property int $organization_id
 * @property int|null $lead_user_id
 * @property string $name
 * @property ProjectStatus $status
 * @property \Carbon\CarbonImmutable|null $archived_at
 * @property-read Organization $organization
 * @property-read User $lead
 * @property-read \Illuminate\Database\Eloquent\Collection<int, Task> $tasks
 * @method static Builder<static> active()
 */
final class Project extends Model
{
    use HasArchivableScope;
    use HasFactory;

    protected $fillable = [
        'organization_id',
        'lead_user_id',
        'name',
        'status',
        'archived_at',
    ];

    /**
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'status' => ProjectStatus::class,
            'archived_at' => 'immutable_datetime',
        ];
    }

    /**
     * @return BelongsTo<Organization, $this>
     */
    public function organization(): BelongsTo
    {
        return $this->belongsTo(Organization::class);
    }

    /**
     * @return BelongsTo<User, $this>
     */
    public function lead(): BelongsTo
    {
        return $this->belongsTo(User::class, 'lead_user_id')->withDefault([
            'name' => 'Unassigned',
        ]);
    }

    /**
     * @return HasMany<Task, $this>
     */
    public function tasks(): HasMany
    {
        return $this->hasMany(Task::class)->orderBy('position');
    }

    /**
     * @return BelongsToMany<User, $this, ProjectMembership>
     */
    public function members(): BelongsToMany
    {
        return $this->belongsToMany(User::class, 'project_memberships')
            ->using(ProjectMembership::class)
            ->withPivot(['role', 'joined_at'])
            ->withTimestamps();
    }

    /**
     * @param  Builder<self>  $query
     * @return Builder<self>
     */
    public function scopeActive(Builder $query): Builder
    {
        return $query->where('status', ProjectStatus::Active)->whereNull('archived_at');
    }

    public function isArchived(): bool
    {
        return $this->archived_at !== null;
    }
}
```

### 4. 中間テーブルが属性やライフサイクルを持つ場合はカスタム `Pivot` モデルを使う
- **ルール**: 素の `belongsToMany()` は純粋な 2 キー結合テーブル（`post_tag`）に限定する。中間テーブルがドメインカラム（`role`、`quantity_allocated`、`joined_at`）、キャスト、またはライフサイクルフックを持った時点で、`Illuminate\Database\Eloquent\Relations\Pivot` を継承する専用モデルを定義し、`->using(ProjectMembership::class)->withPivot([...])` で接続する。
- **理由**: 型付き `Pivot` クラスがないと `$user->pivot->role` が未キャストの生文字列を返し、メンバーシップのドメイン不変条件が型のない `syncWithPivotValues()` 配列として散在するため。

### 5. `withDefault()` と `Through` リレーションは誠実な場合にのみ使う
- **ルール**:
  - テンプレートで null チェーンを避けるため、ビューで直接描画する任意の `belongsTo` リレーションには `->withDefault([...])` を付ける。ただし、null かどうかが認可や請求ロジックを左右するリレーションには**決して**使わない。
  - `hasOneThrough` / `hasManyThrough` は中間テーブルが真のリレーション経路（`Organization -> Project -> Task`）である場合にのみ使い、子の所有権が中間モデルから独立して移動しうるのに直接の外部キーを省く近道としては決して使わない。
- **理由**: `withDefault()` は未保存のゴースト `Model` インスタンス（`$project->lead->exists === false`）を返すため、`if ($project->lead_user_id !== null)` ではなく `if ($project->lead)` のような判定を静かに破壊するため。

### 6. 大きなモデルは凝集した `Concerns` トレイトへ分割する
- **ルール**: モデルに直交する機能（メディア添付、全文検索、監査アクティビティ、ステータススコープ）が蓄積してきた場合は、`App\Models\Concerns\*` 配下に 1 つの凝集した関心事につき 1 トレイトを切り出す。トレイトはモデル上の状態・スコープをカプセル化してよいが、隠れたコンテナ呼び出し（`app(SomeService::class)`）は**決して**行ってはならない（[アーキテクチャパターン — トレイト](../laravel-architecture/references/patterns.md#3-traits) を参照）。
- **理由**: Service の注入を必要とする処理はトレイトではなく Action または協調クラスに置くべきであるという原則を守りつつ、モデルの可読性を保つため。

### 7. グローバルスコープは絶対境界のみ、Observer は単一モデルフックのみ
- **ルール**:
  - グローバルスコープは不変のセキュリティ・テナント境界（例: 厳格な行単位のマルチテナント分離）に**のみ**適用する。レポート、管理画面、ジョブが正当にバイパスしうる絞り込み（`active`、`published`、`verified`）は**ローカルスコープ**または **Query クラス**にする。
  - Model Observer は単一モデル内部の属性フック（例: `creating` 時に `public_id = (string) Str::ulid()` を設定する）に厳格に限定する。複数モデル書き込み、通知、Webhook、ジョブディスパッチは **Action** または `ShouldDispatchAfterCommit` イベントリスナーへ置く。
- **理由**: 副作用を持つ `updated` Observer は CLI バックフィルやテスト Factory、無関係なカラム更新時にも暗黙に発火し、予期しない本番メール送信や再帰保存ループを引き起こすため。

## アンチパターン

```php
// BAD: Untyped plural to-one name, auth() inside relationship, HTTP + mail inside model method
class Order extends Model
{
    public function customers()
    {
        return $this->belongsTo(Customer::class)->where('tenant_id', auth()->user()->tenant_id);
    }

    public function ship(string $trackingNumber): void
    {
        DB::transaction(function () use ($trackingNumber): void {
            $this->update(['tracking_number' => $trackingNumber, 'status' => 'shipped']);
            Http::post('https://api.carrier.example/notify', ['tracking' => $trackingNumber]);
            Mail::to($this->customers->email)->send(new OrderShippedMail($this));
        });
    }
}
```

- `customers()` は `belongsTo` なのに複数形で命名されており、`auth()->user()` が `null` となるキューワーカー内で `Attempt to read property "tenant_id" on null` によりクラッシュする。
- `ship()` がトランザクション、外部 HTTP リクエスト、同期メール送信を Eloquent モデル自身に直接埋め込んでいる。

## 検証チェックリスト

- [ ] 変更したモデルが「Docblock → トレイト → `$fillable` → `casts()` → リレーション → ローカルスコープ → 小規模ヘルパー」の正規順序に従っている。
- [ ] モデル Docblock が `php artisan ide-helper:models --write` で生成され最新に保たれている（手編集の `@property` 行がない）。
- [ ] すべてのリレーションがネイティブの `Relation` 戻り値型、ジェネリクス PHPDoc、単数（対 1）または複数（対多）の命名を持ち、`auth()`/`request()` を一切参照していない。
- [ ] 追加属性やキャストを持つ中間テーブルが `->using(...)` で接続された専用の `extends Pivot` クラスを使用している。
- [ ] モデルメソッドや Observer がトランザクション開始、外部 API 呼び出し、メール・通知送信を一切行っていない。
