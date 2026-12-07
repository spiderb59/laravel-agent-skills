---
name: laravel-files-and-uploads
description: >-
  Enforces secure file upload handling and storage abstraction in Laravel:
  server-side MIME validation via File::types()->max(), generated UUID/hash
  storage paths, named Storage::disk() usage over raw filesystem calls,
  private-by-default disks with authorized or temporaryUrl() access, streamed
  file transfers, queued post-processing, and after-commit cleanup. Use when handling file
  uploads, attachments, exports, S3/local disks, or downloads. Triggers on
  UploadedFile, Storage::disk, File::types, temporaryUrl, file downloads, or
  media attachments.
---

# File Uploads, Storage Disks & Safe Downloads

Never trust a filename, extension, or `Content-Type` header supplied by an HTTP client, and never write application code that assumes local POSIX disk paths.

## Core Rules

### 1. Validate Magic-Byte MIME Types & Store Under Generated Keys
- **Rule**:
  - Validate uploads in `FormRequest::rules()` using `Illuminate\Validation\Rules\File` (`File::types(['pdf', 'png', 'jpg'])->max(10 * 1024)` or `File::image()->dimensions(...)`).
  - Store uploaded blobs under server-generated UUID or content-hash filenames (`$file->store("organizations/{$orgId}/documents", 'private')` or `Str::uuid().'.'.$file->extension()`). **Never** pass `$file->getClientOriginalName()` or `$file->getClientOriginalExtension()` into a storage path; if users need the original label, store a sanitized display string in a separate database column.
- **Why**: Client filenames can carry `../../` traversal sequences, null bytes, overwrite collisions, or `.php` / `.html` polyglot extensions, while `getClientMimeType()` merely echoes an unverified HTTP header.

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

### 2. Always Route Through Named `Storage` Disks
- **Rule**: Perform all reads, writes, existence checks, and deletions via `Storage::disk('<named-disk>')` defined in `config/filesystems.php` — **never** call `file_put_contents()`, `fopen(storage_path(...))`, `unlink()`, or `move_uploaded_file()` directly.
- **Why**: Direct local filesystem calls break horizontally scaled deployments backed by S3/R2/GCS and bypass `Storage::fake()` isolation in automated tests.

### 3. Private Disks by Default; Authorize Every Download
- **Rule**: Place user documents, invoices, exports, contracts, and message attachments on a **private** disk (`private` local root outside `public/`, or private S3 bucket with block-public-access). Serve private files only after passing a Policy check (`Gate::authorize('view', $document)`), returning either `Storage::disk('private')->download($document->storage_path, $document->display_name)` or a short-lived `Storage::disk('s3-private')->temporaryUrl($document->storage_path, now()->addMinutes(5))`. Reserve the `public` disk strictly for intentionally world-readable assets.
- **Why**: Putting customer attachments on the `public` disk exposes permanent, unauthenticated URLs that outlive user revocation and leak via referrers or search indexing.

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

### 4. Stream Large Blobs & Queue Heavy Post-Processing
- **Rule**: Read and write multi-megabyte exports, backups, and imports via streams (`$disk->readStream($path)`, `$disk->writeStream($path, $stream)`, `$disk->putFile(...)`) rather than loading entire files into strings with `$disk->get($path)`. Dispatch image resizing, thumbnail generation, PDF rendering, and antivirus scanning to `ShouldQueue` jobs (`ShouldDispatchAfterCommit`).
- **Why**: Buffering a 100 MB upload via `$disk->get()` inside an HTTP worker exhausts `memory_limit` under minimal concurrency.

### 5. Coordinate Blob Lifecycle With Database Commits
- **Rule**:
  - Write the blob to storage **before** committing the database row pointing to it; if the `DB::transaction()` throws, delete the newly uploaded key in the `catch` block so orphan files do not accumulate.
  - When deleting a database record that owns a stored blob, delete the blob inside `DB::afterCommit(fn () => Storage::disk($disk)->delete($path))` (or a queued cleanup job) — **never** delete the physical file before the `DELETE` transaction commits.
- **Why**: Deleting an S3 object inside an uncommitted transaction permanently destroys the user's file if a downstream foreign-key check rolls the database delete back.

## Anti-Patterns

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

## Verification Checklist

- [ ] Every upload field validates magic-byte MIME types and upper size limits via `File::types([...])->max(...)`.
- [ ] Stored keys use generated UUIDs or `store()` hashes — never `getClientOriginalName()` or `getClientOriginalExtension()`.
- [ ] All file operations use `Storage::disk(...)`, and Pest tests isolate filesystem writes with `Storage::fake('<disk>')`.
- [ ] Non-public documents reside on a private disk and require a Policy check before streaming or minting a short-lived `temporaryUrl()`.
- [ ] Large files use `readStream()`/`writeStream()`, heavy conversions run on queues, and physical blob deletions fire via `DB::afterCommit()`.
