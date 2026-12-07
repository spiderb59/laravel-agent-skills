---
name: laravel-notifications-and-mail
description: >-
  Laravel における信頼性の高いメールとマルチチャネル通知を強制する。ShouldQueue と
  ShouldDispatchAfterCommit による配信、HasLocalePreference による決定的な受信者
  ロケール解決、最小限のシリアライズペイロード、名前付きルートによる正規 URL、重複
  抑止ガード、および Notification::fake()/Mail::fake() アサーションを扱う。Mailable、
  Notification、トランザクションメール、Slack/Webhook アラートの作成や送信テスト時に
  使用する。Mailable、Notification、Mail::to、Notification::send、トランザクション
  メール、多言語通知時に発動する。
---

# トランザクションメールとマルチチャネル通知

SMTP や通知 API のハンドシェイクで HTTP レスポンスをブロックしてはならず、未コミットの DB 変更を確定済みとして通知メールを送信してもならない。

## 基本ルール

### 1. `ShouldQueue` と `ShouldDispatchAfterCommit` を実装する
- **ルール**: ユーザー操作や状態遷移を契機とするすべての `Mailable` と `Notification` は `ShouldQueue` と `ShouldDispatchAfterCommit` の双方を実装する。一括エクスポートジョブがパスワードリセットや OTP メッセージを遅延させないよう、通知は専用キュー（`onQueue('notifications')` または `viaQueues()`）へ振り分ける。
- **理由**: 同期メール送信は HTTP リクエストに数百ミリ秒（あるいは 30 秒の SMTP タイムアウト）を加算し、トランザクション確定前のディスパッチは後にロールバックされた注文の領収書をユーザーへ送ってしまうため。

```php
<?php

declare(strict_types=1);

namespace App\Notifications;

use App\Models\Booking;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Events\ShouldDispatchAfterCommit;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Messages\MailMessage;
use Illuminate\Notifications\Notification;

final class BookingConfirmedNotification extends Notification implements ShouldDispatchAfterCommit, ShouldQueue
{
    use Queueable;

    public function __construct(
        public readonly int $bookingId,
        public readonly string $referenceCode,
    ) {
        $this->onQueue('notifications');
    }

    /**
     * @return list<string>
     */
    public function via(object $notifiable): array
    {
        return ['mail', 'database'];
    }

    public function toMail(object $notifiable): MailMessage
    {
        $booking = Booking::query()->findOrFail($this->bookingId);
        $url = route('bookings.show', ['booking' => $booking->public_id], absolute: true);

        return (new MailMessage)
            ->subject(__('notifications.booking_confirmed.subject', ['ref' => $this->referenceCode]))
            ->line(__('notifications.booking_confirmed.intro', ['date' => $booking->starts_at->toFormattedDateString()]))
            ->action(__('notifications.booking_confirmed.cta'), $url);
    }

    /**
     * @return array<string, int|string>
     */
    public function toArray(object $notifiable): array
    {
        return [
            'booking_id' => $this->bookingId,
            'reference_code' => $this->referenceCode,
        ];
    }
}
```

### 2. 受信者ロケールを決定的に解決する（`HasLocalePreference`）
- **ルール**: `User` / `Customer` モデルに `Illuminate\Contracts\Translation\HasLocalePreference`（`public function preferredLocale(): string`）を実装し、匿名のオンデマンド受信者へ通知する場合は `->locale($locale)` を明示的に渡す（`Notification::route('mail', $email)->notify((new InviteNotification($id))->locale($invite->locale))`）。
- **理由**: キューワーカーはサーバーのデフォルト `config('app.locale')` で起動するため、`HasLocalePreference` や `->locale()` がないと非英語圏ユーザーへ管理画面やワーカーのデフォルト言語でメールがレンダリングされるため。

### 3. 最小データ渡し・正規 URL 構築・シークレット非漏洩
- **ルール**:
  - コンストラクタにはスカラー ID と小さな表示プリミティブのみを渡し、`toMail()` / `content()` 内で最新モデルを再取得して送信前にキャンセル・削除済み状態を確認する（`shouldSend()` フック）。
  - すべてのリンクは検証済み `APP_URL`（`config('app.url')`）に基づく名前付き `route('...', [...], absolute: true)` または `URL::temporarySignedRoute(...)` で構築し、キュー投入されたメッセージ内で `request()->getHost()` を参照したり生文字列を連結したり**決して**しない。
  - メール本文や DB 通知 JSON ペイロードに平文パスワード、恒久 API キー、未マスクの PII を埋め込まない。
- **理由**: キューワーカー内の `request()` は `localhost` を指すため顧客の受信箱に壊れたリンクが届き、`notifications.data` JSON 行はフロントエンド UI ドロップダウンへそのまま露出されることが多いため。

### 4. `shouldSend()` と状態遷移チェックで高頻度アラートを抑制する
- **ルール**: キュー待機中に元状態がキャンセルまたは解消されうる通知（例: 遅延ジョブ実行前に受信者がスレッドを既読にしていた場合の「未読メッセージ通知」スキップ）には `public function shouldSend(object $notifiable, string $channel): bool` を実装する。
- **理由**: すでにキャンセル済みの予約や支払済みの請求書に対する古いリマインダー送信は、ユーザーの信頼を損ないサポート問い合わせを増やすため。

### 5. Fake を使って受信者・チャネル・ロケール・抑止を検証する
- **ルール**: すべての通知・メールトリガーを Pest で `Notification::fake()` または `Mail::fake()` を用いてテストし、以下を検証する:
  - 期待する受信者が正確なクラスを受信したこと（`Notification::assertSentTo($user, BookingConfirmedNotification::class, fn ($n, $channels) => ...)`）。
  - 無権限・オプトアウト・ロールバック分岐で一切送信されないこと（`Notification::assertNothingSent()`）。
- **理由**: Fake なしのテストは送信検証を丸ごとスキップするか、実メールトランスポート経由でテストメールを誤配信する危険があるため。

## アンチパターン

```php
// BAD: Synchronous send inside HTTP request, uses request()->getHost(), embeds raw API secret
public function store(Request $request)
{
    $token = Str::random(40);
    $key = ApiKey::create(['user_id' => $request->user()->id, 'secret' => $token]);

    Mail::to($request->user()->email)->send(
        new RawTextMail("Manage key at https://{$request->getHost()}/keys — secret: {$token}")
    );
}
```

## 検証チェックリスト

- [ ] すべてのトランザクション系 `Mailable` と `Notification` が `ShouldQueue` と `ShouldDispatchAfterCommit` を実装し、専用の通知・メールキューへ振り分けられている。
- [ ] 通知対象モデルが `HasLocalePreference` を実装している（またはオンデマンド通知が `->locale(...)` を明示呼び出ししている）。
- [ ] すべてのメッセージリンクが `request()->getHost()` ではなく `route(..., absolute: true)` または `URL::temporarySignedRoute()` を使用している。
- [ ] 遅延または状態依存の通知が `shouldSend()` を実装し、キャンセル・解決済み項目で古いメッセージが飛ばないようになっている。
- [ ] Feature テストが `Notification::fake()` / `Mail::fake()` を使用し、正常配信（受信者・チャネル・ペイロード）と抑止（`assertNothingSent()`）の双方を検証している。
