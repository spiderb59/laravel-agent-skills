---
name: laravel-migrations
description: >-
  Laravel における安全で可逆な本番品質データベースマイグレーションを強制する。
  マージ済みマイグレーションの不変性、動作する down() ロールバック、スキーマ DDL と
  データバックフィルの分離、DB ネイティブ ENUM ではなく文字列カラム、意図的な外部キーと
  複合インデックス設計、アプリ側デフォルト、大規模テーブルへのロック影響注記を扱う。
  マイグレーションやスキーマ変更の作成・レビュー・修正時に使用する。新規テーブル、
  カラム追加・削除、インデックス、外部キー、バックフィル、無停止 ALTER 時に発動する。
---

# データベースマイグレーションとスキーマ進化

マイグレーションは、ロック・ロールバック安全性・クエリインデックスを事前に設計した「追記専用で再生可能な本番スキーマ遷移台帳」として扱う。

## 基本ルール

### 1. マージ済みマイグレーションは不変である
- **ルール**: デフォルトブランチへマージ済み、または共有環境で実行済みのマイグレーションファイルは**決して**編集・リネームしない。カラム、インデックス、制約の変更には新しい前方マイグレーションを作成する。
- **理由**: デプロイ済み環境は `migrations` テーブルで実行済みファイル名を追跡しているため編集済みファイルを再実行せず、ステージング・本番のスキーマが新規テスト DB と静かに乖離するため。

### 2. すべてのマイグレーションに動作する `down()` を実装する
- **ルール**: `up()` をきれいに元に戻す正確な `down()` メソッドを実装する（カラムやテーブルを削除する前に外部キーを削除し、削除したカラムは互換性のある nullable 定義で復元する）。開発中に `php artisan migrate:rollback --step=1` でロールバックを検証する。
- **理由**: 空または壊れた `down()` は緊急リリース時のロールバックを妨げ、スキーマ分岐を検証するローカルブランチ切り替えも破壊するため。

```php
<?php

declare(strict_types=1);

use App\Enums\SubscriptionStatus;
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('subscriptions', function (Blueprint $table): void {
            $table->id();
            $table->foreignId('organization_id')->constrained()->cascadeOnDelete();
            $table->string('plan_code', 64);
            $table->string('status', 32)->default(SubscriptionStatus::Trialing->value);
            $table->timestamp('renews_at')->nullable();
            $table->timestamps();

            $table->index(['organization_id', 'status']);
            $table->index(['status', 'renews_at']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('subscriptions');
    }
};
```

### 3. スキーマ DDL とデータバックフィルを分離する
- **ルール**: 同じマイグレーションファイル内に `Schema::table()` の DDL 変更とデータバックフィル更新を混在させない。マイグレーション内で `App\Models\*` の Eloquent クラスをインポート・呼び出ししてはならない。小規模で決定的なバックフィルマイグレーションが不可避な場合は `DB::table()` と `orderBy('id')->chunkById(...)` を使い、大規模データセットには冪等な Artisan バックフィルコマンドを用意する。
- **理由**: Eloquent モデルは時間とともに変化（新規スコープ追加、カラムリネーム、Observer 起動）するため、数ヶ月後に CI で新規 DB を構築した際に過去のマイグレーションがクラッシュする。また PostgreSQL では DDL と行更新が競合するとトランザクションマイグレーション全体が中断されるため。

### 4. enum 的な属性にはプレーンな `string` カラムを使う
- **ルール**: ステータス、ロール、カテゴリ項目には `$table->string('status', 32)->default(Status::Initial->value)` を使用し、`$table->enum(...)` は**決して**使用しない。
- **理由**: DB レベルの `ENUM` 型はビジネス上の case を追加・廃止するたびに DDL 変更（多くの場合テーブルロックを伴う）を要求し、MySQL・PostgreSQL・SQLite 間で挙動が異なるため。

### 5. 実際の `WHERE`、`JOIN`、`ORDER BY` 経路に沿ってインデックスを設計する
- **ルール**:
  - 外部キー制約を明示的に宣言する（`foreignId('user_id')->constrained()`）。カスケード挙動は意図的に選択する（会計・監査レコードには `restrictOnDelete()`、完全従属の子行には `cascadeOnDelete()`、任意参照には `nullOnDelete()`）。
  - 複合インデックスは等価述語を先頭、範囲・ソートカラムを末尾に並べる（例: 作成日時順のテナントステータス一覧には `['organization_id', 'status', 'created_at']`）。
- **理由**: インデックスのない外部キーは JOIN や親レコード削除時にフルテーブルスキャンを引き起こし、順序を誤った複合インデックスは filesort なしに後続の `ORDER BY` を満たせないため。

### 6. 変化するドメインのデフォルト値はアプリコードに置く
- **ルール**: 変更されうるビジネス上のデフォルト値（トライアル日数、手数料ティア、クォータ上限）は DB カラムの `DEFAULT` 句に埋め込まず、Action・DTO・enum に置く。DB カラムのデフォルト値は構造的プリミティブ（`false` フラグ、`0` カウンタ、初期ライフサイクルステータス文字列）に限定する。
- **理由**: 隠れた SQL デフォルトは単なるポリシー変更のためにスキーママイグレーションを強要し、異なる経路で挿入された行の値が静かに乖離する原因となるため。

### 7. 1 タイムスタンプファイル 1 関心事と大規模テーブルのロック注記
- **ルール**: すべてのマイグレーションを `<verb>_<target>_table.php`（`create_shipments_table`、`add_tracking_number_to_shipments_table`）と命名し、1 ファイル 1 テーブルまたは 1 機能関心事に絞る。行数の多い本番テーブルを変更する際は、ロックおよび無停止戦略をファイル先頭コメントへ明記し、破壊的変更は **expand → backfill → switch → contract** リリースへ分割する（まず nullable カラムを追加し、バッチでバックフィルし、後続デプロイで `NOT NULL` 強制や旧カラム削除を行う）。
- **理由**: 数千万行のテーブルに対してテーブル再構築を伴う `NOT NULL` デフォルト追加やブロッキングインデックス作成を行うと、デプロイ中に書き込みがロックされ本番トラフィックが停止するため。

## アンチパターン

```php
// BAD: Schema DDL + Eloquent model query in one migration, native enum, missing FK constraint & down()
return new class extends Migration
{
    public function up(): void
    {
        Schema::table('orders', function (Blueprint $table): void {
            $table->unsignedBigInteger('warehouse_id')->nullable();
            $table->enum('fulfillment_state', ['queued', 'packed']);
        });

        \App\Models\Order::all()->each(function ($order): void {
            $order->update(['warehouse_id' => 1]);
        });
    }

    public function down(): void {}
};
```

- `\App\Models\Order::all()` はテーブル全行を PHP メモリへ読み込み、将来のコミットで `Order` にグローバルスコープや新キャストが追加された瞬間に壊れる。
- `warehouse_id` に外部キー制約もインデックスもない。
- `$table->enum(...)` は状態値を SQL 側に固定化し、空の `down()` は Laravel のマイグレーション管理テーブルを欺く無処理ロールバックとなる。

## 検証チェックリスト

- [ ] すでにマージ済みのマイグレーションファイルが修正またはリネームされていない。
- [ ] すべての新規マイグレーションが `migrate:rollback` -> `migrate` でテストされた動作する `down()` を定義している。
- [ ] スキーマ変更とデータバックフィルが別ファイルに分離されており、`database/migrations/` 内で `App\Models\*` が一切参照されていない。
- [ ] `$table->enum()` カラムが存在せず、enum バッキング項目には長さ上限付き `string` カラムが使われている。
- [ ] すべての外部キーに明示的な `constrained()` ポリシー（`restrictOnDelete` / `cascadeOnDelete` / `nullOnDelete`）があり、絞り込み・ソート対象カラムに対応する単一または複合インデックスがある。
- [ ] 大規模既存テーブルの変更が expand/contract の安全性に従い、ロック影響の注記を含んでいる。
