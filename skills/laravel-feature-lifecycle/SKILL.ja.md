---
name: laravel-feature-lifecycle
description: >-
  Laravel プロジェクトにおけるエンドツーエンドの機能開発ライフサイクルを強制する。
  非自明な変更前の短い設計メモ、git 履歴上で確認できる失敗テスト先行（Red-Green）、
  単一機能ブランチと PR、構造化された PR 運用インベントリ（マイグレーション、ルート、
  設定・環境変数キー、UI スクリーンショット）、Ready 化前の品質ゲート通過、および
  独立したコードレビューを扱う。機能計画、コミット順序設計、PR 作成・完了時に使用する。
  新機能ワークフロー、設計メモ、TDD コミット順、PR 説明文、PR 準備完了時に発動する。
---

# 機能開発ライフサイクルと PR 規律

事前の短い設計メモ、Red-to-Green のテストコミット、そしてすべての PR における完全な運用インベントリに裏打ちされた、レビュー可能な単一関心事のインクリメントとして機能を出荷する。

## 基本ルール

### 1. 非自明なコードを書く前に短い設計メモを書く
- **ルール**: 複数ファイルにまたがる機能、状態遷移、外部連携、またはスキーマ変更のプロダクションコードを書く前に、以下を網羅する簡潔な設計メモ（タスク計画・Issue・PR ドラフト内の 10–25 行）を書く:
  1. **入口とフロー**: 影響を受けるルート、コントローラ、画面、コマンド。
  2. **データとスキーマ**: 新規・変更テーブル、カラム、インデックス、enum 状態。
  3. **認可**: 各アクターロールを制限する Policy 権限。
  4. **障害・境界ケース**: 同期項目の欠落、同時二重送信、Webhook リプレイ、ロールバック、タイムアウト。
- **理由**: 複合インデックス漏れ、テナント IDOR ベクタ、非冪等リトライを 15 行のメモ段階で発見するコストは 2 分だが、マイグレーション・Action・UI を書いた後に発見すると数時間かかるため。

### 2. 失敗テスト先行を git 履歴で可視化する
- **ルール**: 新規振る舞いやバグ修正は実装**前**に失敗する Feature/Unit テストとして表現する（`red → green → refactor`）。実務上可能な範囲で、実装前の失敗テスト（またはテスト＋最小スタブ）を先にコミットし、修正なしではテストが確実に落ちることを git 履歴で証明する。
- **理由**: 実装の*後*に書かれたテストは、修正がリグレッションを検知できることを一度も証明しないまま偶然パスしてしまう（誤ったステータスや早期リターンを踏む）ことが多いため。

### 3. 1 ブランチ・1 PR につき 1 機能
- **ルール**: すべてのブランチ（`feat/<concise-topic>`、`fix/<concise-bug>`）と PR のスコープを**1 つの凝集した変更**に限定する。無関係なついでリファクタリング、パッケージ更新、リポジトリ全体へのフォーマット適用を機能 PR へ混入させず、前提整理やクリーンアップは独立した PR へ分離する。
- **理由**: 請求ロジック修正とディレクトリリネームが混在した 40 ファイルの PR はレビューを形骸化させ、本番リグレッション発生時の部分リバートも不可能にするため。

### 4. すべての PR 説明文に構造化された運用インベントリを記載する
- **ルール**: レビュワーやデプロイ担当者が diff を隅々まで探さずに済むよう、すべての PR 本文に運用上の影響範囲を明記する:
  - **Summary & Why**: 問題と採用アプローチを述べる 2–3 文。
  - **Migrations**: 正確なファイル名（`database/migrations/2026_...php`）、ロールバック検証結果、ロック／バックフィル注記（スキーマ変更がなければ `None`）。
  - **Routes**: 追加・変更された全ルート（`POST /api/v1/orders/{order}/refunds → RefundOrderController`）。
  - **Config & Environment Keys**: 新規 `config/*.php` エントリと `.env.example` キー（Webhook URL 登録等の必須デプロイ手順を含む）。
  - **Queues & Schedule**: 新規 `ShouldQueue` ジョブ、キュー名、`routes/console.php` のスケジュール済みコマンド。
  - **Screenshots / Recordings**: Blade、Livewire、Inertia、メールテンプレートの視覚的変更に対する変更前後キャプチャ。
- **理由**: 文書化されていない `.env` キーやキュー名は、CI がグリーンでマージされた直後の本番デプロイを壊す最大の原因であるため。

```markdown
## Summary
Adds partial and full invoice refund initiation via `RefundInvoiceAction`, gated to `Owner` and `BillingAdmin` organization roles.

## Operational Inventory
- **Migrations**: `2026_05_14_120000_create_invoice_refunds_table.php` (`down()` verified)
- **Routes**: `POST /api/v1/organizations/{organization}/invoices/{invoice}/refunds` → `RefundInvoiceController`
- **Config / Env**: `services.stripe.refund_webhook_secret` (`STRIPE_REFUND_WEBHOOK_SECRET` added to `.env.example`)
- **Queues / Schedule**: Dispatches `SyncRefundReceiptJob` on `billing` queue (`ShouldDispatchAfterCommit`)
- **UI**: API-only (`N/A`)
```

### 5. すべての品質ゲート通過後に Ready 化し、決して自己マージしない
- **ルール**:
  - 作業中の PR は **Draft** で開く。Pint、PHPStan/Larastan、および全テストスイートがローカルと CI の双方でグリーンになった後にのみ **Ready for Review** へ切り替える（`laravel-quality-gates`）。
  - **コードの作者をそのコードの唯一のレビュワーにしてはならない**: 人間の作者はピアレビューを受け、AI コーディングエージェントは人間の明示的な事後マージ指示がない限り自身の PR を**決して**マージしない。
- **理由**: 壊れた PR を Ready にするとツールで検知可能な問題にレビュワーの注意を浪費させ、無レビューの自己マージはビジネス意図やデプロイタイミングに関する最後の人間チェックを素通りさせるため。

## アンチパターン

- `"Misc updates and fixes"` というタイトルで 3 つの機能、2 つの編集済み過去マイグレーション、未記載の `env('NEW_API_KEY')` 呼び出しを含み、本文が `"Updated order flow"` だけの 1,400 行の PR を開くこと。
- 実装コードだけ書いて `"エッジケースのテストを追加してください"` と貼り付け、`pint --test`、`phpstan`、`pest` を実行せずに PR を Ready にすること。

## 検証チェックリスト

- [ ] 非自明な作業が、フロー・スキーマ・認可・障害境界を網羅した事前の設計メモから開始されている。
- [ ] 新規振る舞いやバグ修正が実装前に失敗することを確認した上でテストをパスさせている。
- [ ] ブランチと PR が厳密に 1 つの機能または修正のみを含み、無関係なリファクタリングが混入していない。
- [ ] PR 説明文にマイグレーション、ルート、config/`.env.example` キー、キュー／スケジュール、UI スクリーンショット（視覚変更時）が明記されている。
- [ ] PR を Ready にする前にすべての品質ゲート（`pint --test`、`phpstan`、`pest`）が実行されてグリーンと報告され、マージ権限は独立した人間レビュワーに保持されている。
