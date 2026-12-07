---
name: laravel-quality-gates
description: >-
  Laravel における作業・コミット・PR 完了前の必須自動品質ゲートを強制する。
  Laravel Pint (--test)、PHPStan/Larastan 静的解析、Pest/PHPUnit テストスイートの
  ローカル実行と実コマンド出力の報告義務を定める。Larastan Level 9 とベースライン
  規律、高信号な PHPDoc ジェネリクス・配列形状、Pint CI チェックモードの詳細リファ
  レンスを含む。コーディング作業完了、コミット準備、PR 完了、CI 設定、PHPStan エラー
  修正、PHPDoc 型記述、Pint 設定時に使用する。PR 完了、品質ゲート、PHPStan、
  Larastan、Pint、PHPDoc ジェネリクス、ベースラインエラー、マージ前チェック時に発動する。
---

# 自動品質ゲート

**いずれかの品質ゲートがレッドまたは未実行である限り、変更・コミット・PR は未完了である。** 目視確認のみで完了を宣言してはならず、各ゲートコマンドを直接実行して実際の終了ステータスと要約出力を報告すること。

## コアゲートプロトコル

### 1. 完了を宣言する前に 3 つのゲートすべてを実行する
- **ルール**: コーディング作業の完了を宣言する前、または PR を Draft から Ready へ切り替える前に、プロジェクトの 3 つのゲートを順番に実行し実際のターミナル出力を貼り付け／要約する:
  1. **コードスタイル（`Pint`）**: `vendor/bin/pint --test`（編集中はローカルで `vendor/bin/pint --dirty` を適用した後）。
  2. **静的解析（`PHPStan / Larastan`）**: `vendor/bin/phpstan analyse --memory-limit=1G`（または `composer analyse`）。
  3. **自動テストとアーキテクチャルール（`Pest / PHPUnit`）**: `php artisan test --parallel`（または `vendor/bin/pest --parallel`）。
- **理由**: エージェントも人間も「1 行だけの修正」で微妙な型不一致、未使用インポート、アーキテクチャルール違反を頻繁に混入させ、それらは 3 ツールすべてを実行して初めて表面化するため。

```bash
vendor/bin/pint --test \
  && vendor/bin/phpstan analyse --memory-limit=1G \
  && php artisan test --parallel
```

### 2. 正直な出力を報告する — 実行できない場合は実行できなかった内容を明記する
- **ルール**: 正確なコマンド名、終了コード、件数（例: `Pint: PASS (42 files)`、`PHPStan: 0 errors (Level 9)`、`Pest: 118 passed, 412 assertions`）を報告する。環境に `vendor/` や DB ドライバが不足してゲートを実行できない場合は、そのゲートが**未実行であること**と理由を明記し、通過したかのように暗示・推測してはならない。
- **理由**: 虚偽の「全テスト通過」報告はエンジニアリングの信頼を損ない、壊れたコミットを共有 CI キューへ流し込むため。

### 3. 抑制ではなく根本原因を修正する
- **ルール**:
  - **Pint 失敗**: `vendor/bin/pint` を実行して整形結果をコミットする（[`references/pint.md`](references/pint.md) を参照）。
  - **PHPStan 失敗**: 根本の型契約、null ガード、または PHPDoc ジェネリクス形状を修正する。新規・変更コードのエラーを吸収するために `phpstan-baseline.neon` を再生成しては**決して**ならず、上流サードパーティのバグに対するチケット番号付きインライン説明なしに `@phpstan-ignore` を追加してはならない（[`references/phpstan.md`](references/phpstan.md) を参照）。
  - **PHPDoc 型付け**: PHPDoc はジェネリクス（`Collection<int, Order>`）、配列形状（`array{id: int, total_cents: int}`）、PHP 8.3+ ネイティブ型で表現できない絞り込みに厳格に限定し、PHPStan の目を曇らせる冗長または陳腐化した Docblock を追加しない（[`references/phpdoc.md`](references/phpdoc.md) を参照）。
  - **テスト失敗**: リグレッションを修正する（ビジネス要件が意図的に変わった場合のみ古いテストを更新する）。CI を通すためにアサーションをコメントアウトしたり、落ちるテストを削除したり、`->skip()` を追加したりしてはならない。
- **理由**: ゲートを黙らせると本番環境に実行時バグを残したままガードレールだけを恒久的に撤去することになるため。

### 4. ローカルゲートを CI に 1:1 でミラーリングする
- **ルール**: CI（GitHub Actions / GitLab CI）にもまったく同じ読み取り専用コマンド（`pint --test`、`phpstan analyse --no-progress`、`php artisan test --parallel`）をすべての PR で実行させ、いずれかが非ゼロ終了したらマージをブロックする。
- **理由**: ローカルのみのゲートは開発者マシン間で乖離するため、CI を権威あるマージ契約とする必要がある。

## 段階的開示リファレンスガイド

該当ツールを設定またはトラブルシューティングする際は以下の専用リファレンスをロードすること:

- **[Larastan & PHPStan プレイブック](references/phpstan.md)** — レガシーコードへの段階導入、片方向縮小ベースライン規律、新規コード向け Level 9 + strict/deprecation 拡張、カスタム AST ルール。
- **[高信号 PHPDoc ガイド](references/phpdoc.md)** — ジェネリクス（`@template`、Eloquent `Relation` & `Collection` ジェネリクス）、コミット済み `ide-helper:models --write` モデル Docblock、型付き配列形状、`@var` vs `assert()` の安全な絞り込み、陳腐化した Docblock が実際の `TypeError` を隠す理由。
- **[Laravel Pint 規律](references/pint.md)** — コミット済み `pint.json`（`laravel` プリセット + `declare_strict_types`）、ローカル整形ワークフロー、チェック専用 CI `--test`、PR レビューからのフォーマット議論排除。

## アンチパターン

```php
// BAD: Lying to PHPStan with a stale @var docblock and suppressing the remaining warning
/** @var \App\Models\Invoice $invoice */
$invoice = Invoice::query()->find($id);

/** @phpstan-ignore method.nonObject */
$invoice->markAsPaid();
```

- `Invoice::find($id)` の戻り値は `?Invoice` である。誤った `@var Invoice` コメントが `null` 分岐から静的解析の目を塞ぎ、本番環境で未処理の `Call to a member function markAsPaid() on null` 致命的エラーを出荷してしまう。
- PHPStan が正直に型を絞り込めるよう、`Invoice::query()->findOrFail($id)` または明示的な `if ($invoice === null)` 分岐へ置き換えること。

## 検証チェックリスト

- [ ] `vendor/bin/pint --test` が未整形ファイル 0 件で終了コード `0` を返した。
- [ ] `vendor/bin/phpstan analyse` が `phpstan-baseline.neon` への追記や正当化なき `@phpstan-ignore` なしで終了コード `0` を返した。
- [ ] 新規 PHPDoc ブロックがネイティブ PHP 型で表現できないジェネリクス・配列形状・検証済み契約のみを表現し、実際のシグネチャと 100% 一致している。
- [ ] `php artisan test --parallel`（`tests/Arch.php` を含む）がスキップされたリグレッション 0 件で終了コード `0` を返した。
- [ ] タスク完了報告または PR 引き継ぎメッセージに 3 ゲートすべての要約出力が含まれている。
