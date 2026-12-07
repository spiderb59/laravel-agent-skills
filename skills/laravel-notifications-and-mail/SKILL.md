---
name: laravel-notifications-and-mail
description: >-
  Enforces reliable email and multi-channel notifications in Laravel:
  ShouldQueue and ShouldDispatchAfterCommit delivery, deterministic recipient
  locales via HasLocalePreference, minimal serialized payloads, canonical named
  route URLs, duplicate-suppression guards, and Notification::fake()/Mail::fake()
  assertions. Use when creating Mailables, Notifications, transactional emails,
  Slack/webhook alerts, or testing outbound messages. Triggers on Mailable,
  Notification, Mail::to, Notification::send, transactional email, or localized
  notifications.
---

# Transactional Mail & Multi-Channel Notifications

Never block an HTTP response on an SMTP or notification API handshake, and never send an email confirming a database change that has not yet committed.

## Core Rules

### 1. Implement `ShouldQueue` and `ShouldDispatchAfterCommit`
- **Rule**: Every user-triggered or state-triggered `Mailable` and `Notification` implements both `ShouldQueue` and `ShouldDispatchAfterCommit`. Assign notifications to a dedicated queue (`onQueue('notifications')` or `viaQueues()`) so bulk export jobs never delay password-reset or OTP messages.
- **Why**: Synchronous mail adds hundreds of milliseconds (or a 30-second SMTP timeout) to HTTP requests, while dispatching before transaction commit emails users receipts for orders that subsequently rolled back.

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

### 2. Resolve Recipient Locale Deterministically (`HasLocalePreference`)
- **Rule**: Implement `Illuminate\Contracts\Translation\HasLocalePreference` (`public function preferredLocale(): string`) on `User` / `Customer` models, and pass `->locale($locale)` explicitly when notifying anonymous on-demand recipients (`Notification::route('mail', $email)->notify((new InviteNotification($id))->locale($invite->locale))`).
- **Why**: Queue workers boot in the server's default `config('app.locale')`; without `HasLocalePreference` or `->locale()`, non-English users receive emails rendered in whatever language the admin or worker happened to run.

### 3. Pass Minimal Data, Build Canonical URLs & Never Leak Secrets
- **Rule**:
  - Pass scalar IDs and small display primitives into constructors — re-query fresh model state inside `toMail()` / `content()` and guard against cancelled/deleted state before sending (`shouldSend()` hook).
  - Build every link via named `route('...', [...], absolute: true)` or `URL::temporarySignedRoute(...)` backed by a verified `APP_URL` (`config('app.url')`) — **never** inspect `request()->getHost()` or concatenate raw strings inside a queued message.
  - Never embed plaintext passwords, permanent API keys, or unredacted PII in email bodies or database notification JSON payloads.
- **Why**: Inside a queue worker `request()` points to `localhost`, producing broken links in customer inboxes, and `notifications.data` JSON rows are routinely exposed directly to frontend UI dropdowns.

### 4. Guard High-Frequency Alerts With `shouldSend()` & Transition Checks
- **Rule**: Implement `public function shouldSend(object $notifiable, string $channel): bool` on notifications whose underlying state may be cancelled or superseded while waiting in the queue (e.g., skipping a "New unread message" email if the recipient already read the thread before the delayed job executed).
- **Why**: Sending stale reminders for already-cancelled bookings or already-paid invoices erodes user trust and generates support tickets.

### 5. Assert Recipient, Channel, Locale & Suppression With Fakes
- **Rule**: Test every notification and mailable trigger in Pest using `Notification::fake()` or `Mail::fake()`, asserting:
  - Expected recipients received the exact class (`Notification::assertSentTo($user, BookingConfirmedNotification::class, fn ($n, $channels) => ...)`).
  - Unauthorized, opted-out, or rolled-back branches sent nothing (`Notification::assertNothingSent()`).
- **Why**: Unfaked tests either skip verifying message dispatch completely or leak test emails through real mail transports.

## Anti-Patterns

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

## Verification Checklist

- [ ] Every transactional `Mailable` and `Notification` implements `ShouldQueue` and `ShouldDispatchAfterCommit`, routed to a dedicated notification/mail queue.
- [ ] Notifiable models implement `HasLocalePreference` (or on-demand notifications call `->locale(...)` explicitly).
- [ ] All message links use `route(..., absolute: true)` or `URL::temporarySignedRoute()`, never `request()->getHost()`.
- [ ] Delayed or state-sensitive notifications implement `shouldSend()` so cancelled/resolved items do not trigger stale messages.
- [ ] Feature tests use `Notification::fake()` / `Mail::fake()` to assert both positive delivery (recipient, channels, payload) and negative suppression (`assertNothingSent()`).
