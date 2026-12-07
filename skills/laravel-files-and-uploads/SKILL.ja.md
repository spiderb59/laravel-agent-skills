---
name: laravel-files-and-uploads
description: >-
  Laravel における安全なファイルアップロード処理とストレージ抽象化を強制する。
  File::types()->max() によるサーバー側 MIME 検証、UUID/ハッシュ生成パス、生ファイル
  システム呼び出しを排した名前付き Storage::disk() 利用、認可または temporaryUrl()
  を伴うデフォルト非公開ディスク、ストリーム転送、キュー後処理、コミット後クリーンアップを
  扱う。ファイルアップロード、添付ファイル、エクスポート、S3/ローカルディスク、ダウンロード
  時に使用する。UploadedFile、Storage::disk、File::types、temporaryUrl、ファイルダウン
  ロード、メディア添付時に発動する。
---

# ファイルアップロード・ストレージディスク・安全なダウンロード

HTTP クライアントから送られたファイル名、拡張子、`Content-Type` ヘッダを決して信用せず、ローカル POSIX ディスクパスを前提としたアプリケーションコードも書かない。

## 基本ルール

### 1. マジックバイト MIME 型を検証し、生成キー配下に保存する
- **ルール**:
  - アップロード検証は `FormRequest::rules()` 内で `Illuminate\Validation\Rules\File`（`File::types(['pdf', 'png', 'jpg'])->max(10 * 1024)` や `File::image()->dimensions(...)`）を使用する。
  - アップロードされたバイナリはサーバー側で生成した UUID またはコンテンツハッシュ名（`$file->store("organizations/{$orgId}/documents", 'private')` または `Str::uuid().'.'.$file->extension()`）で保存する。ストレージパスに `$file->getClientOriginalName()` や `$file->getClientOriginalExtension()` を**決して**渡さない。元の表示名が必要な場合はサニタイズした表示文字列を別の DB カラムへ保存する。
- **理由**: クライアントのファイル名には `../../` ディレクトリトラバーサル、null バイト、上書き衝突、`.php` / `.html` ポリグロット拡張子が含まれうる一方、`getClientMimeType()` は未検証の HTTP ヘッダをオウム返しするだけだからである。

```php
// Inside StoreInvoiceAttachmentRequest::rules()
use Illuminate\Validation\Rules\File;

return [
    'attachment' => [
        'required',
        File::types(['pdf', 'png', 'jpeg'])
            ->min(1)
            ->max(15 * 1024),
    ],
];
```

### 2. 常に名前付き `Storage` ディスクを経由する
- **ルール**: すべての読み取り、書き込み、存在確認、削除は `config/filesystems.php` に定義された `Storage::disk('<named-disk>')` 経由で行い、`file_put_contents()`、`fopen(storage_path(...))`、`unlink()`、`move_uploaded_file()` を**決して**直接呼び出さない。
- **理由**: ローカルファイルシステムへの直接呼び出しは S3/R2/GCS を利用する水平スケール構成で破綻し、自動テストにおける `Storage::fake()` 分離もすり抜けるため。

### 3. デフォルトで非公開ディスクを使い、すべてのダウンロードを認可する
- **ルール**: ユーザー書類、請求書、エクスポート、契約書、メッセージ添付ファイルは**非公開（private）ディスク**（`public/` 外のローカル `private` ルート、またはパブリックアクセス遮断済み S3 バケット）に配置する。非公開ファイルの提供は Policy 検証（`Gate::authorize('view', $document)`）を通過した後にのみ、`Storage::disk('private')->download($document->storage_path, $document->display_name)` または短命な `Storage::disk('s3-private')->temporaryUrl($document->storage_path, now()->addMinutes(5))` で行う。`public` ディスクは意図的に全世界公開するアセットのみに限定する。
- **理由**: 顧客の添付ファイルを `public` ディスクへ置くと、ユーザー権限剥奪後も有効なまま残る未認証 URL が露出し、リファラや検索インデックス経由で漏洩するため。

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Document;

use App\Models\Document;
use Illuminate\Http\RedirectResponse;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Storage;
use Symfony\Component\HttpFoundation\StreamedResponse;

final class DownloadDocumentController
{
    public function __invoke(Document $document): StreamedResponse|RedirectResponse
    {
        Gate::authorize('view', $document);

        $disk = Storage::disk($document->disk);

        if ($disk->providesTemporaryUrls()) {
            return redirect()->away(
                $disk->temporaryUrl($document->storage_path, now()->addMinutes(5))
            );
        }

        return $disk->download($document->storage_path, $document->original_filename);
    }
}
```

### 4. 大容量ファイルはストリーム転送し、重い後処理はキューへ逃がす
- **ルール**: 数 MB 以上のエクスポート、バックアップ、インポートは `$disk->get($path)` でファイル全体を文字列へ読み込むのではなくストリーム（`$disk->readStream($path)`、`$disk->writeStream($path, $stream)`、`$disk->putFile(...)`）で扱う。画像リサイズ、サムネイル生成、PDF レンダリング、ウイルススキャンは `ShouldQueue` ジョブ（`ShouldDispatchAfterCommit`）へ逃がす。
- **理由**: HTTP ワーカー内で 100 MB のファイルを `$disk->get()` でバッファリングすると、わずかな同時接続数で `memory_limit` を枯渇させるため。

### 5. ファイルのライフサイクルを DB コミットと協調させる
- **ルール**:
  - ファイル実体のストレージ書き込みはそれを指す DB 行のコミット**前**に行い、`DB::transaction()` が例外を投げた場合は `catch` ブロックで新規アップロードキーを削除して孤立ファイルを防ぐ。
  - 保存済みファイルを所有する DB レコードを削除する際は、`DELETE` トランザクションのコミット**前**に物理ファイルを決して消さず、`DB::afterCommit(fn () => Storage::disk($disk)->delete($path))`（またはキュー投入クリーンアップジョブ）内で削除する。
- **理由**: 未コミットのトランザクション内で S3 オブジェクトを削除すると、後続の外部キー制約チェックで DB 削除がロールバックされた際にユーザーファイルが永久消失するため。

## アンチパターン

```php
// BAD: Client filename stored on public disk, raw unlink before DB commit, no MIME magic-byte rule
public function store(Request $request, Invoice $invoice)
{
    $file = $request->file('doc');
    $path = $file->storeAs('invoices', $file->getClientOriginalName(), 'public');
    $invoice->update(['attachment_path' => $path]);
}

public function destroy(Invoice $invoice)
{
    unlink(storage_path('app/public/'.$invoice->attachment_path));
    $invoice->delete();
}
```

## 検証チェックリスト

- [ ] すべてのアップロード項目が `File::types([...])->max(...)` でマジックバイト MIME 型とサイズ上限を検証している。
- [ ] 保存キーに `getClientOriginalName()` や `getClientOriginalExtension()` ではなく生成 UUID または `store()` ハッシュを使用している。
- [ ] すべてのファイル操作が `Storage::disk(...)` を経由し、Pest テストが `Storage::fake('<disk>')` でファイルシステム書き込みを分離している。
- [ ] 非公開ドキュメントが private ディスクに配置され、ストリーム配信または短命 `temporaryUrl()` 発行前に Policy 検証を要求している。
- [ ] 大容量ファイルに `readStream()`/`writeStream()` を使い、重い変換をキュー実行し、物理ファイル削除を `DB::afterCommit()` 経由で発火している。
