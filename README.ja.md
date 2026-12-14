[English](README.md) | 日本語

# Laravel Agent Skills

**PHP 8.3+ および Laravel 12–13** 向けの、汎用・オンデマンド型 AI コーディングスキル集（`SKILL.md` 形式）である。

SaaS、JSON API、EC サイト、社内ツールなど、あらゆる Laravel コードベースに適用できるよう設計されている。数千行におよぶスタイルガイドを毎回プロンプトに読み込むのではなく、コーディングエージェントが各スキルの短いルーティング説明（frontmatter）を参照し、該当する作業時のみ必要なスキル本体をロードする。

Agent Skills（`SKILL.md`）形式を読み込むエージェント（**Claude Code**、**Cursor**、**Antigravity**、**Laravel Boost**、**GitHub Copilot**、**OpenAI Codex**、**Windsurf**、および **`npx skills`** CLI）と形式互換である（format-compatible; ツール別の実機検証記録は未実施）。

> [!NOTE]
> エージェントが参照する一次情報源（Single Source of Truth）は英語版の `skills/<name>/SKILL.md` である。各ディレクトリ内の `SKILL.ja.md` は日本語話者の開発者・採用担当者向けのドキュメントとして提供されている。

---

## スキル一覧（全 23 スキル）

### 基盤（Foundation）

| スキル | 概要 |
| :--- | :--- |
| [`laravel-php-style`](skills/laravel-php-style/SKILL.ja.md) | `strict_types`、コンストラクタプロモーション、型付き定数、`#[\Override]`、`match`、`readonly`、PHP 8.4 フックの注意点。 |
| [`laravel-architecture`](skills/laravel-architecture/SKILL.ja.md) | `Controller → FormRequest → DTO → Action → Resource` パイプライン、単方向サービス呼び出し、トランザクション所有権、after-commit イベント、Contract/Provider/Trait/Strategy/Repository 設計判断。 |
| [`laravel-requests-and-dtos`](skills/laravel-requests-and-dtos/SKILL.ja.md) | 軽量 `FormRequest`（`authorize` + `rules`）、汎用 `toDTO()` による配列ハイドレート DTO、マスアサインメント防御、許可リストによる GET 絞り込み・ソート。 |
| [`laravel-enums-and-states`](skills/laravel-enums-and-states/SKILL.ja.md) | 文字列バッキング enum、ラベル定義、ロック下での `match` ベース状態遷移、バリデーションルール、文字列型マイグレーションカラム。 |

### データ・状態管理・同期（Data, State & Sync）

| スキル | 概要 |
| :--- | :--- |
| [`laravel-eloquent`](skills/laravel-eloquent/SKILL.ja.md) | Eloquent Strict モード、Eager ローディング、View/Resource 内クエリ禁止、`casts()`、`chunkById()`、リレーション戻り値型。 |
| [`laravel-models-and-relationships`](skills/laravel-models-and-relationships/SKILL.ja.md) | モデル記述順序、型付き純粋リレーション、カスタムピボットモデル、`Concerns` トレイト、スコープと Observer の境界、IDE-helper Docblock のコミット運用。 |
| [`laravel-migrations`](skills/laravel-migrations/SKILL.ja.md) | マージ済みマイグレーションの不変性、動作する `down()`、スキーマ DDL とバックフィルの分離、インデックス設計、ロック影響の明記。 |
| [`laravel-defensive-sync`](skills/laravel-defensive-sync/SKILL.ja.md) | リクエストで任意リレーション項目（`tags`、`sync()`、`hasMany`、メディア）が省略された際の意図しないデータ削除を防止。 |
| [`laravel-translatable-models`](skills/laravel-translatable-models/SKILL.ja.md) | ロケール欠損でデータが消えないよう、JSON 翻訳フィールドやタグを現在ロケール非依存で取得・同期する設計。 |
| [`laravel-caching-and-locks`](skills/laravel-caching-and-locks/SKILL.ja.md) | DTO/配列キャッシュ（Eloquent モデル丸ごとキャッシュ禁止）、バージョン付きキー、`Cache::flexible()` によるスタンピード対策、アトミックロック。 |

### セキュリティ・API・外部連携（Security, APIs & Integrations）

| スキル | 概要 |
| :--- | :--- |
| [`laravel-authorization`](skills/laravel-authorization/SKILL.ja.md) | サーバーサイド Policy / Gate、ルートバインドされたモデルに対する検証（IDOR 対策）、`FormRequest` への委譲、ロール別ルートテストマトリクス。 |
| [`laravel-security-and-config`](skills/laravel-security-and-config/SKILL.ja.md) | `config/*.php` 以外での `env()` 禁止、パラメータ化生 SQL、SSRF/オープンリダイレクト/XSS 防御、署名付き URL、レート制限。 |
| [`laravel-api-design`](skills/laravel-api-design/SKILL.ja.md) | `JsonResource` によるレスポンス整形、一貫したエラー形式、ページネーション上限、`/api/v1` バージョニング、HTTP ステータスコード設計。 |
| [`laravel-http-integrations`](skills/laravel-http-integrations/SKILL.ja.md) | 型付き外部 API クライアント、タイムアウト必須化、DB トランザクション外での HTTP 実行、安全なリトライ、`Http::fake()` フィクスチャ。 |
| [`laravel-payments`](skills/laravel-payments/SKILL.ja.md) | サーバー側金額計算、検証済みかつ冪等な Webhook を信頼できる唯一の情報源とする決済状態管理、フィーチャーフラグ段階公開、フィクスチャテスト。 |
| [`laravel-queues-and-jobs`](skills/laravel-queues-and-jobs/SKILL.ja.md) | 冪等な `ShouldQueue` ジョブ、スカラー/DTO ペイロード、ユニークロック、バックオフと `failed()` 文脈記録、状態遷移時のみのアラート通知。 |
| [`laravel-scheduling`](skills/laravel-scheduling/SKILL.ja.md) | コードベースのスケジュール定義、1 エントリ 1 コマンド、`onOneServer()` + `withoutOverlapping()`、明示的タイムゾーン、死活監視 Ping、単一 cron 運用。 |
| [`laravel-logging-and-watchdog`](skills/laravel-logging-and-watchdog/SKILL.ja.md) | コンテナ向け stderr ログ、構造化コンテキスト、機密情報非出力、およびヘルスエンドポイント・デッドマンズスイッチ・キューハートビートによるウォッチドッグ。 |
| [`laravel-files-and-uploads`](skills/laravel-files-and-uploads/SKILL.ja.md) | サーバー側 MIME 検証、`Storage` ディスク上の UUID パス、デフォルト非公開ストレージと署名付き/認可済みダウンロード、ストリーム転送。 |
| [`laravel-notifications-and-mail`](skills/laravel-notifications-and-mail/SKILL.ja.md) | コミット後キュー実行されるメール・通知、`HasLocalePreference` による明示的ロケール指定、正規 URL 生成、Fake を使った検証。 |

### テスト・開発ライフサイクル・品質ゲート（Testing, Lifecycle & Quality Gates）

| スキル | 概要 |
| :--- | :--- |
| [`laravel-testing`](skills/laravel-testing/SKILL.ja.md) | Pest による Feature テスト優先、フレームワーク非依存の Unit テスト、`Http::preventStrayRequests()`、Pest Arch ルール、Factory、Dataset。 |
| [`laravel-feature-lifecycle`](skills/laravel-feature-lifecycle/SKILL.ja.md) | 実装前設計メモ、Red-Green テスト履歴、スキーマ・ルート・設定一覧を含む単一責務 PR、独立レビュー規律。 |
| [`laravel-quality-gates`](skills/laravel-quality-gates/SKILL.ja.md) | Pint・PHPStan/Larastan（新規コード Level 9、既存ベースライン縮小）・最小限かつ正確な PHPDoc（コミット済み `ide-helper` 含む）・全テスト通過のローカル実行義務。 |

---

## インストール方法

### 1. 汎用 CLI (`npx skills`)

すべてのスキル、または特定のスキルを選択して利用中のエージェントディレクトリ（`.claude/skills/`、`.cursor/skills/`、`.agents/skills/`、`.github/skills/`）へ導入できる。

```bash
# 全スキルをプロジェクトへインストール
npx skills add spiderb59/laravel-agent-skills

# 特定スキルのみインストール
npx skills add spiderb59/laravel-agent-skills --skill laravel-defensive-sync
```

### 2. Laravel Boost (`.ai/skills/`)

Laravel Boost v2+ は `.ai/skills/<skill-name>/SKILL.md` に配置されたプロジェクトスキルを自動検出する。

```bash
mkdir -p .ai/skills
git clone --depth 1 https://github.com/spiderb59/laravel-agent-skills.git /tmp/laravel-agent-skills
cp -R /tmp/laravel-agent-skills/skills/* .ai/skills/
rm -rf /tmp/laravel-agent-skills
php artisan boost:update
```

### 3. Claude Code

GitHub からプラグインとして直接インストールする。

```text
/plugin marketplace add spiderb59/laravel-agent-skills
/plugin install laravel-agent-skills@laravel-agent-skills
```

または、`skills/*` を `.claude/skills/`（プロジェクト単位）もしくは `~/.claude/skills/`（ユーザー単位）へコピーする。

### 4. Cursor

リポジトリ内の `.cursor-plugin/` マニフェストから導入するか、利用するスキルを `.cursor/skills/` へコピーする。

```bash
mkdir -p .cursor/skills
cp -R /path/to/laravel-agent-skills/skills/* .cursor/skills/
```

### 5. Antigravity

ルート `plugin.json` を利用してグローバルプラグインバンドルとして導入するか、プロジェクトワークスペースに配置する。

```bash
# マシン全体向けのプラグインバンドル
git clone https://github.com/spiderb59/laravel-agent-skills.git \
  ~/.gemini/config/plugins/laravel-agent-skills

# またはバージョン管理対象のワークスペーススキルとして配置
mkdir -p .agents/skills
cp -R ~/.gemini/config/plugins/laravel-agent-skills/skills/* .agents/skills/
```

### 6. GitHub Copilot・OpenAI Codex・Windsurf

いずれもポータブルな [`agentskills.io`](https://agentskills.io) 形式の `SKILL.md` フロントマターを `.agents/skills/`（Copilot は `.github/skills/`）から読み込む。

```bash
mkdir -p .agents/skills
cp -R /path/to/laravel-agent-skills/skills/* .agents/skills/
```

---

## 既存プロジェクトへの導入指針

1. **プロジェクト固有ルールが常に優先される**: 既存コードベースで Pest ではなく PHPUnit を採用している場合や、`spatie/laravel-data`・`Domains/` 構成を採用している場合は、リポジトリ直下の `AGENTS.md`、`CLAUDE.md`、または `.ai/` ガイドラインに明記する。
2. **文書化された 7 つの分岐点を確認する**: Laravel コミュニティ内で設計方針が分かれる論点については [`docs/decisions.ja.md`](docs/decisions.ja.md)（英語版: [`docs/decisions.md`](docs/decisions.md)）を参照し、方針を変更する項目のみ上書きテンプレートをプロジェクトへ記録する。
3. **必要に応じて選択導入する**: 各スキルは独立している。決済や多言語 JSON カラムを持たないアプリでは `laravel-payments` や `laravel-translatable-models` を除外してもよい（導入したままでもルーティング記述により該当タスク時以外は休眠状態を保つ）。
4. **翻訳同期ルール（Translation Sync Rule）**: 一次情報源は英語版の `skills/<name>/SKILL.md` である。`SKILL.md` を変更する PR では、同一 PR 内で対応する `SKILL.ja.md` も更新しなければならない。バリデータが存在確認とコードブロックのバイト一致を検証し、レビュワーが意味内容の一致を担保する。

---

## 変更の検証

Python 3.9+ 環境で依存パッケージなしのバリデータを実行できる。

```bash
python3 scripts/validate-skills --strict --min-skills 23
```

汎用性監査および振る舞い評価（Behavioral Evaluations）の詳細は [`docs/evals.md`](docs/evals.md) を、横断的ルールの単一所有権一覧は [`docs/RULE_OWNERSHIP.md`](docs/RULE_OWNERSHIP.md) を参照。

## 著者について（About the Author）

Shital Mainali — 大阪拠点のバックエンドエンジニア。日本の旅行プラットフォーム [Travel & Transit](https://travel-transit.com) を個人開発・運用している。

- GitHub: [github.com/spiderb59](https://github.com/spiderb59)
- LinkedIn: [linkedin.com/in/shitalmainali](https://www.linkedin.com/in/shitalmainali)

## ライセンス

[MIT License](LICENSE) のもとで公開されている。
