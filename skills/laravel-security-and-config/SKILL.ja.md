---
name: laravel-security-and-config
description: >-
  Laravel の設定衛生とアプリケーションセキュリティ基準を強制する。env() の
  config/*.php への厳格な閉じ込め、パラメータ化生 SQL バインディング、定数時間
  Webhook HMAC と署名付き URL 検証、XSS/オープンリダイレクト/SSRF 防御、ログや
  モデルからの機密情報マスキング、および名前付きレート制限を扱う。設定やシークレットの
  読み取り、生 SQL 記述、Webhook や署名リンク検証、リダイレクト、外部 URL 取得、
  レート制限設定時に使用する。env()、config/*.php、Webhook 署名、whereRaw/DB::raw、
  署名ルート、SSRF、オープンリダイレクト、RateLimiter 時に発動する。
---

# セキュリティ基準と設定衛生

キャッシュされた `null` 環境変数による本番障害を防ぎ、すべての信頼境界でインジェクション、偽造、機密漏洩ベクタを遮断する。

## 基本ルール

### 1. `env()` は `config/*.php` のみに厳格に限定する
- **ルール**: `env()` は `config/*.php` ファイル内でのみ呼び出す。それ以外のすべての場所（`app/`、`routes/`、`database/`、`resources/`）では `config('services.shipping.secret')` または `#[Config('services.shipping.secret')]` 経由で型付き値を読み取る。必須の認証情報が欠落している場合は明確な例外で即座に失敗させる。
- **理由**: 本番デプロイでは `php artisan config:cache` を実行するため、それ以降 Laravel は `.env` を読み込まず、`config/` 外のすべての実行時 `env()` 呼び出しがサイレントに `null` を返すため。

```php
// config/services.php
'carrier' => [
    'base_url' => env('CARRIER_BASE_URL', 'https://api.carrier.example'),
    'api_token' => env('CARRIER_API_TOKEN'),
    'webhook_secret' => env('CARRIER_WEBHOOK_SECRET'),
],
```

### 2. すべての生 SQL フラグメントをパラメータ化する
- **ルール**: `DB::raw()`、`selectRaw()`、`whereRaw()`、`havingRaw()`、`orderByRaw()` の内部へ PHP 変数を文字列補間してはならない。動的な値は必ずパラメータバインディング（`?`）経由で渡し、動的な SQL 識別子（カラム名・ソート方向）は厳格なハードコードされた `in_array(..., true)` 許可リストで検証する。
- **理由**: `*Raw()` メソッド内での文字列補間は PDO プリペアドステートメントを完全にバイパスし、1 つのフィルタ入力からデータベース全体の読み書き SQL インジェクションを許すため。

```php
// Safe: bound value parameter + allowlisted sort direction
$direction = in_array(strtolower($sortDir), ['asc', 'desc'], true) ? $sortDir : 'desc';

$products = Product::query()
    ->whereRaw('(price_cents - discount_cents) >= ?', [$minimumNetCents])
    ->orderBy('created_at', $direction)
    ->paginate(25);
```

### 3. 定数時間の Webhook HMAC 検証と署名付き URL 検証
- **ルール**:
  - サードパーティからの受信 Webhook は、デコードやジョブ投入の前にミドルウェア内で**生リクエストペイロード**（`$request->getContent()`）に対して `hash_equals($computedHmac, $signatureHeader)`（および提供される場合はタイムスタンプのリプレイウィンドウ）で検証する。
  - 未認証のアクションリンク（招待、マジックダウンロード、メール確認）は `URL::temporarySignedRoute(...)` で生成し、`signed` ミドルウェアまたは `$request->hasValidSignature()` で検証する。
- **理由**: 通常の `===` は署名長や先頭一致のタイミング差を漏洩し、`$request->getContent()` ではなく `json_encode($request->all())` を検証するとキー順や空白の差異で正当な署名が壊れるため。

```php
<?php

declare(strict_types=1);

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

final class VerifyCarrierWebhookSignature
{
    public function handle(Request $request, Closure $next): Response
    {
        $secret = (string) config('services.carrier.webhook_secret');
        $provided = (string) $request->header('X-Carrier-Signature', '');

        if ($secret === '' || $provided === '') {
            abort(401, 'Missing webhook signature.');
        }

        $expected = hash_hmac('sha256', $request->getContent(), $secret);

        if (! hash_equals($expected, $provided)) {
            abort(401, 'Invalid webhook signature.');
        }

        return $next($request);
    }
}
```

### 4. XSS・オープンリダイレクト・SSRF を遮断する
- **ルール**:
  - **XSS**: Blade ではユーザーデータをエスケープ付きの `{{ $value }}` で描画する。許可リスト型 HTML サニタイザを通さない限り、ユーザー入力文字列に対して `{!! $html !!}` を決して使わない。
  - **オープンリダイレクト**: リクエストパラメータを直接 `redirect()->to($request->query('next'))` へ渡さない。`redirect()->intended(route('dashboard'))` を使うか、パスが単一の `/` で始まること（`str_starts_with($path, '/') && ! str_starts_with($path, '//')`）を検証する。
  - **SSRF**: ユーザーが設定した URL（カスタム Webhook、RSS フィード、アバター取込）を取得する前に `https://` を必須とし、`dns_get_record()` / `gethostbynamel()` でホスト IP を解決してプライベート・予約済み・ループバック・リンクローカル範囲（`FILTER_FLAG_NO_PRIV_RANGE | FILTER_FLAG_NO_RES_RANGE`）を拒否し、クロスホストの自動リダイレクトを無効化する（`Http::withoutRedirecting()`）。
- **理由**: 無検査の外部 URL 取得は、攻撃者が内部 Redis/DB ポートを探索したり `169.254.169.254` からクラウドインスタンス認証情報を読み取ったりする経路になるため。

### 5. 機密情報の非出力と名前付きレート制限の強制
- **ルール**:
  - トークン、ハッシュ、API キーはモデルの `$hidden` に含め、`$request->headers->all()`（`Authorization`、`Cookie`）全体や機密設定値を `Log::*` 呼び出しへ渡さず、新規キーは安全なプレースホルダ付きで `.env.example` に記載する。
  - 認証、OTP、パスワードリセット、公開検索、高コスト書き込みエンドポイント向けに `AppServiceProvider::boot()` へ名前付き `RateLimiter::for(...)` を登録し、正規化済み識別子と `$request->ip()` の双方をキーにする。
- **理由**: IP のみでログインや OTP を制限すると共有 NAT/プロキシ配下で誤遮断が起き、メールのみで制限すると攻撃者が特定ユーザーをロックアウトしたり 1 つのパスワードを数千アカウントへ総当たりしたりできるため。

```php
RateLimiter::for('login', function (Request $request): array {
    $email = mb_strtolower(trim((string) $request->input('email')));

    return [
        Limit::perMinute(5)->by($email.'|'.$request->ip()),
        Limit::perMinute(30)->by((string) $request->ip()),
    ];
});
```

## アンチパターン

```php
// BAD: Runtime env() call, SQL string interpolation, open redirect, loose signature check
public function callback(Request $request)
{
    if ($request->header('X-Sig') == md5($request->getContent().env('WEBHOOK_KEY'))) {
        DB::statement("UPDATE shipments SET state = '{$request->input('state')}' WHERE ref = '{$request->input('ref')}'");
    }

    return redirect($request->query('return_url', '/'));
}
```

- `env('WEBHOOK_KEY')` は `config:cache` 下で `null` となり、ハッシュ秘密鍵が空文字列になる。
- 緩い `==` は PHP のマジックハッシュ（`0e...`）による署名バイパスを許し、生 SQL 文字列補間は完全な SQL インジェクションを許し、`redirect($request->query('return_url'))` はフィッシングリンクに信頼ドメインのリダイレクトを与える。

## 検証チェックリスト

- [ ] `grep -rn "env(" app/ routes/ database/ resources/` が 0 件であり、すべての環境変数参照が `config/*.php` 経由になっている。
- [ ] 新規追加されたすべての `.env` 変数に対応する `config/*.php` エントリと `.env.example` の非機密プレースホルダが存在する。
- [ ] `DB::raw()`、`whereRaw()`、`selectRaw()`、`orderByRaw()` の内部へ変数が文字列補間されていない。
- [ ] Webhook 署名ミドルウェアが `$request->getContent()` の HMAC を `hash_equals()` で比較している。
- [ ] ユーザー入力の影響を受けるリダイレクト、Blade 出力、外部 URL 取得にオープンリダイレクト・XSS・SSRF 防御が適用されている。
- [ ] 認証、OTP、パスワードリセット、公開更新エンドポイントに明示的な `throttle:<name>` ミドルウェアが付与されている。
