---
type: integration
title: S3 Storage and Document Processing
description: How the app stores documents in Amazon S3 (client wrapper, CDK bucket, intervention attachment route), how text is extracted from PDF/DOCX/TXT files, and the current 10 MB upload limit versus the planned pre-signed-URL large-upload design.
tags: [s3, storage, document-processing, pdf-parse, mammoth, uploads, aws]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:11:49.873Z
sources:
  - id: openwiki-source-85c9a9c199e2e42be5f81466
    resource: repo://app/api/interventions/%5Bid%5D/documents/route.ts
  - id: openwiki-source-d1b44891c200eb9caf198d2e
    resource: repo://docs/project-plan-s3-large-uploads.md
  - id: openwiki-source-67809c57c7abcab768f6a330
    resource: repo://infra/bin/infra.ts
  - id: openwiki-source-7c26eda6905cdd063aa42311
    resource: repo://infra/lib/storage-stack.ts
  - id: openwiki-source-ebe86b508a7c85c5f15d9b97
    resource: repo://lib/aws/s3-client.ts
  - id: openwiki-source-43989b60fdf931cb335d8bad
    resource: repo://lib/document-processing.ts
  - id: openwiki-source-f95c8c0860d320891c9861d1
    resource: repo://lib/settings-manager.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:11:49.873Z" }
---

# S3 Storage and Document Processing

This page covers three cooperating pieces: the S3 client wrapper in `lib/aws/s3-client.ts`, the S3 bucket provisioned by `infra/lib/storage-stack.ts`, and the text-extraction helpers in `lib/document-processing.ts`. It also covers the only current consumer of the S3 wrapper (the intervention documents API route) and the unimplemented plan for large uploads.

Related pages: [Infrastructure (CDK)](../architecture/infrastructure-cdk.md) and [Intervention document upload](../workflows/intervention-document-upload.md).

## Overview

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: an unescaped angle bracket inside a label breaks rendering; rephrase the label. -->
```text
flowchart LR
  Browser -->|multipart form, max 10 MB| Route["POST /api/interventions/:id/documents"]
  Route --> S3Client["lib/aws/s3-client.ts<br/>uploadDocument / deleteDocument"]
  S3Client --> Bucket[("S3 DocumentsBucket<br/>StorageStack")]
  Route --> DB[("intervention_attachments")]
  Settings["Settings.getS3()<br/>S3_BUCKET, AWS_REGION"] --> S3Client
  Extract["lib/document-processing.ts<br/>pdf-parse / mammoth / utf-8"]
```

Text extraction is not wired into the upload route; `lib/document-processing.ts` has no importers elsewhere in the repository (a search for `extractTextFrom*` finds only the file itself). Treat it as a standalone utility available to future callers.

## S3 client (`lib/aws/s3-client.ts`)

### Configuration and caching
- Bucket and region come from `Settings.getS3()`, which reads the `S3_BUCKET` and `AWS_REGION` settings via `getSetting` (database setting first, with a 5-minute in-memory cache, then fallback to the process environment variable of the same name) — see `lib/settings-manager.ts`.
- If neither is configured, defaults are bucket `jocular-kangaroo-documents` and region `us-east-1`.
- The resolved config and the `S3Client` instance are cached in module-level variables. `revalidateSettingsCache()` in the settings manager dynamically imports and calls `clearS3Cache()`, so changing settings resets both the config and the client.
- The `S3Client` is created with only a region; no explicit credentials. In deployed environments it relies on the IAM role, locally on `~/.aws/credentials` or environment variables (per the code comments).
- Note that `lib/env-validation.ts` lists `S3_BUCKET_NAME` as a required variable, whereas the S3 client reads `S3_BUCKET`. These names differ, so check both when configuring an environment.

### Operations
| Function | Behavior |
| --- | --- |
| `ensureDocumentsBucket()` | `HeadBucket`; on 404/`NotFound` creates the bucket (adding a `LocationConstraint` when region is not `us-east-1`) and sets a CORS rule allowing GET/PUT/POST/DELETE/HEAD from `NEXT_PUBLIC_APP_URL` (default `http://localhost:3000`). Other errors raise `S3_BUCKET_CHECK_ERROR`; creation failures raise `S3_BUCKET_CREATE_ERROR`. |
| `uploadDocument()` | Calls `ensureDocumentsBucket()` first, then `PutObject` with key `${userId}/${Date.now()}-${fileName}`. Object metadata carries caller metadata plus `userId` and `uploadedAt`. Returns `{ key, url }` where `url` is a 1-hour pre-signed GET URL. Failures raise `S3_UPLOAD_ERROR`. |
| `getDocumentSignedUrl()` | Pre-signed GET URL, default expiry 3600 s (`S3_SIGNED_URL_ERROR` on failure). |
| `deleteDocument(key)` | `DeleteObject` (`S3_DELETE_ERROR`). |
| `documentExists(key)` | `HeadObject`; returns `false` for 404, throws `S3_HEAD_ERROR` otherwise. |
| `listUserDocuments(userId, maxKeys=1000)` | `ListObjectsV2` with prefix `${userId}/` (`S3_LIST_ERROR`); a single page only, no continuation handling. |
| `extractKeyFromUrl(url)` | Parses path-style or virtual-hosted-style URLs for the configured bucket back into an object key; returns `null` if it does not match. |

Errors are wrapped with `createError(..., { code, details })` from `lib/error-utils`.

Important behaviours to keep in mind when changing this module:
- `uploadDocument` does a bucket existence check on every upload (an extra `HeadBucket` round trip), and auto-creation of the bucket means the application's IAM identity needs create/CORS permissions in addition to object access, unless the bucket already exists via CDK.
- The first argument is named `userId`, but it is just a key prefix. The intervention route passes `intervention-<id>`, so objects are grouped by intervention rather than by user.
- `fileName` is used verbatim in the key, with no sanitization.

## Intervention documents route

`app/api/interventions/[id]/documents/route.ts` is the only caller of `uploadDocument` and `deleteDocument`. All three handlers authenticate with `getServerSession`, load the current user via `getCurrentUserAction`, and require `hasToolAccess(userId, "interventions")` (401 / 500 / 403 respectively). See [Intervention document upload](../workflows/intervention-document-upload.md) for the end-to-end workflow.

- **POST** — parses multipart `FormData` (`file`, optional `description`), rejects files above **10 MB** (`10 * 1024 * 1024`) with a 400, buffers the whole file in memory, uploads to S3, and then inserts a row into `intervention_attachments` (`intervention_id`, `file_name`, `file_key`, `file_size`, `content_type`, `description`, `uploaded_by`) through `executeSQL` (RDS Data API adapter). It returns the attachment id, key, and the 1-hour pre-signed URL.
- **GET** — lists attachments for the intervention from the database joined with `users` for the uploader name. It returns metadata including `fileKey` but does not generate download URLs; clients needing a link must obtain a signed URL elsewhere (`getDocumentSignedUrl` exists for that).
- **DELETE** — requires `?attachmentId=`; looks up the attachment scoped to the intervention (404 if missing), allows deletion only by the uploader or a user with the `Administrator` role (403 otherwise), deletes the S3 object first and then the database row.

Failure semantics: the S3 upload and DB insert are not transactional. If the insert fails after a successful upload, the S3 object is orphaned (no compensating delete). Conversely, in DELETE, if the S3 delete throws, the DB row remains; if the DB delete fails after S3 deletion, the row is left pointing at a missing object. Any unexpected error yields a generic 500.

## Bucket infrastructure (`infra/lib/storage-stack.ts`)

`StorageStack` (instantiated in `infra/bin/infra.ts` as `JocularKangaroo-StorageStack-Dev` and `-Prod`, with standard tags) defines one `DocumentsBucket`:
- All public access blocked, S3-managed encryption, versioning enabled.
- `removalPolicy` is `RETAIN` in prod; in dev it is `DESTROY` with `autoDeleteObjects`.
- Lifecycle rule `ExpireDeletedObjects`: expire current objects after 30 days and noncurrent versions after 30 days. Because the rule has no prefix filter and sets `expiration`, it applies to all objects in the bucket, not only deleted ones; attachments older than 30 days would be expired despite the rule's name. Verify this is intended before relying on long-term retention.
- Exports the bucket name as CloudFormation output `DocumentsBucketName` with export name `JocularKangaroo-<env>-DocumentsBucketName`.

The stack does not configure CORS, and the CDK-generated bucket name is not the app's default `jocular-kangaroo-documents`. The app must therefore be pointed at the deployed bucket through the `S3_BUCKET` setting/environment variable. The CORS setup in `ensureDocumentsBucket` only happens when the app itself creates a missing bucket. See [Infrastructure (CDK)](../architecture/infrastructure-cdk.md) for the surrounding stacks.

## Document text extraction (`lib/document-processing.ts`)

- `extractTextFromDocument(buffer, fileType)` dispatches on a lower-cased type string and returns `{ text, metadata }`:
  - `pdf` → `extractTextFromPDF`: lazily imports `pdf-parse/lib/pdf-parse.js` (deliberately bypassing the package's `index.js`, which runs a debug routine that reads test files). Metadata: `pageCount`, `info`.
  - `docx` → `extractTextFromDOCX`: lazily imports `mammoth` and uses `extractRawText`. Metadata: mammoth `messages`.
  - `txt` → `extractTextFromTXT`: UTF-8 decode, metadata `size`.
  - `ppt` / `pptx` → throws `PPT/PPTX parsing not implemented yet`; anything else throws `Unsupported file type: <type>`.
- `getFileTypeFromFileName(fileName)` maps extensions to those types: `doc` is mapped to `docx` (although mammoth cannot read legacy binary `.doc` files, so such files would fail at extraction), `pptx` to `ppt`, and unknown extensions pass through as-is.
- Heavy libraries are imported dynamically so Next.js does not bundle them for runtimes that cannot support them (e.g. Edge); the code must run in the Node runtime.
- Each extractor logs and rethrows a generic error (`Failed to extract text from PDF|DOCX|TXT`), so the original cause appears only in logs.
- Dependencies: `pdf-parse` 1.1.x (with `@types/pdf-parse`) and `mammoth`.

## Large uploads: plan versus reality

`docs/project-plan-s3-large-uploads.md` is a plan only; every "Next Steps" checkbox is unchecked and no `/api/s3/upload-url` route exists. The current implementation proxies files through the Next.js server and enforces the 10 MB cap. The plan proposes:
1. An API route that validates file name/type/size and returns a short-lived (about 5 minutes) pre-signed `PutObject` URL plus S3 key, with credentials scoped to `PutObject` on the target bucket.
2. A client that PUTs directly to S3 (optionally multipart/resumable for very large files) and then notifies the backend with the key.
3. Optional post-upload processing (DB record, text extraction), possibly through S3 event notifications to Lambda.
4. Hardening: validation on both sides, S3 access logging, lifecycle rules to clean up incomplete uploads, and optionally Amplify's `StorageManager`.

If implementing it, note that the existing bucket CORS configuration (created only by `ensureDocumentsBucket`; the CDK stack has none) must allow browser `PUT` from the app origin, and `ETag` is already exposed for multipart use.

## Gaps and cautions
- No automated tests cover the S3 client, route, or extractors in the files reviewed.
- `testSettingConnection` for `S3_BUCKET` in `actions/db/settings-actions.ts` is an unimplemented TODO.
- The route's 10 MB limit is checked after the framework has parsed the form data, so it does not prevent large request bodies from being received first.
