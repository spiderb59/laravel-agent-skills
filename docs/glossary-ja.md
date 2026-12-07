# 日英用語集（Glossary — EN / JA）

全 23 スキルおよび関連ドキュメント間で表記を統一するための用語集である。新しい頻出用語を導入する場合は、その用語を最初に使用するコミット内で本ファイルに追記する。

## 固定対訳表

| English | 日本語（統一表記） | 備考・文脈 |
| :--- | :--- | :--- |
| defensive sync | 防御的同期 | リレーション同期時の欠損による意図しない削除を防ぐ設計 |
| presence marker | 存在マーカー | 任意フィールドがリクエストに含まれたかを示すフラグ（例: `tags_present`） |
| mass assignment | マスアサインメント | `$fillable` ホワイトリストによる一括代入保護 |
| allowlist | 許可リスト（ホワイトリスト） | `Rule::in()` や `$fillable` などの明示的許可集合 |
| source of truth | 信頼できる唯一の情報源（Single Source of Truth） | Webhook イベントや `SKILL.md` などの一次情報源 |
| quality gate | 品質ゲート | Pint / PHPStan / テストスイートなどマージ前必須チェック |
| dead man's switch | デッドマンズスイッチ | 定期実行の停止を外部監視で検知する仕組み |
| watchdog | ウォッチドッグ | ヘルスチェック・ハートビート・外部監視による死活監視機構 |
| feature flag | フィーチャーフラグ | デフォルト OFF で段階公開を制御する設定フラグ |
| go-live checklist | 本番公開チェックリスト | 決済機能等の本番有効化前に確認する運用チェック項目 |
| route-bound model | ルートバインドされたモデル | ルートモデルバインディングにより解決済みのモデル |
| acting user | 操作ユーザー | リクエストを実行している認証済みユーザー（`$actor`） |
| eager loading | Eager ローディング | `with()` / `withCount()` による N+1 クエリ防止 |
| lazy loading | 遅延ローディング | アクセス時に暗黙実行されるリレーション読み込み |
| strict mode | Strict モード | `Model::shouldBeStrict()` による開発・テスト時の厳格検証 |
| validation | バリデーション | `FormRequest` における入力検証 |
| idempotency | 冪等性 | 同一リクエストやジョブの再実行で結果・副作用が変わらない性質 |
| after-commit | コミット後（after-commit） | DB トランザクション確定後に発火するイベント・ジョブ制御 |
| row lock | 行ロック | `lockForUpdate()` による排他制御 |
| backfill | バックフィル | 既存レコードに対するデータ補完・移行処理 |
| pivot model | ピボットモデル | `extends Pivot` による中間テーブル用モデル |
| stale | 陳腐化した（古い） | 更新漏れにより実態と乖離したキャッシュや Docblock 等 |
| payload | ペイロード | リクエスト・Webhook・ジョブ・通知で運ばれるデータ本体 |
| rate limiting | レート制限 | `RateLimiter::for()` によるリクエスト頻度制限 |
| dry-run / check mode | チェックモード（検証専用） | `pint --test` のようにファイルを書き換えず検証のみ行う実行形態 |

## 原則そのまま残す技術用語

以下の用語は日本の技術文書（公式ドキュメント・Zenn・Qiita 等）の慣例に従い、原則として英語表記のまま使用する。

- `DTO`, `Action`, `Service`, `FormRequest`, `BaseRequest`, `JsonResource`, `Policy`, `Gate`, `Observer`, `Middleware`, `Controller`
- `enum`, `match`, `readonly`, `strict_types`, `casts()`, `$fillable`, `$guarded`
- `Webhook`, `HTTP`, `SQL`, `URL`, `UUID`, `ULID`, `MIME`, `PII`, `SSRF`, `XSS`, `IDOR`, `HMAC`
- パッケージ・ツール名: `Laravel Boost`, `Pest`, `Pint`, `PHPStan`, `Larastan`, `Cashier`, `Saloon`, `spatie/laravel-data`, `spatie/laravel-query-builder`, `spatie/laravel-translatable`, `barryvdh/laravel-ide-helper`
