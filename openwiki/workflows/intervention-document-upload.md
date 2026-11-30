---
type: workflow
title: Intervention Document Upload Flow
description: End-to-end flow for uploading, listing and deleting intervention documents through the Documents tab and /api/interventions/[id]/documents route, including auth checks, validation, S3 upload, database record, and what happens on failure. Also clarifies that text extraction is not part of this flow.
tags: [interventions, documents, upload, s3, api-route, authorization, workflow]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:11:49.873Z
sources:
  - id: openwiki-source-c694d995079212d965a5ac14
    resource: repo://actions/db/interventions-actions.ts
  - id: openwiki-source-11f439c54c2574ce5d231b7b
    resource: repo://app/(protected)/interventions/_components/documents-tab.tsx
  - id: openwiki-source-e6592f7b543e88d9fe2385f7
    resource: repo://app/(protected)/interventions/%5Bid%5D/page.tsx
  - id: openwiki-source-85c9a9c199e2e42be5f81466
    resource: repo://app/api/interventions/%5Bid%5D/documents/route.ts
  - id: openwiki-source-6cf39cf530479c6317b35a47
    resource: repo://infra/database/schema/006-intervention-tables.sql
  - id: openwiki-source-cf7913a70aae40c94c6a11ba
    resource: repo://lib/auth/tool-helpers.ts
  - id: openwiki-source-ebe86b508a7c85c5f15d9b97
    resource: repo://lib/aws/s3-client.ts
  - id: openwiki-source-43989b60fdf931cb335d8bad
    resource: repo://lib/document-processing.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:11:49.873Z" }
---

# Intervention Document Upload Flow

Users attach files to an intervention from the **Documents & Attachments** tab. The browser talks to a single route handler, `app/api/interventions/[id]/documents/route.ts`. That handler exposes `POST` (upload), `GET` (list) and `DELETE` (remove). Each one runs the same guard chain, then coordinates two stores: S3 for the bytes and the `intervention_attachments` table for metadata.

Related pages: [Students, Programs and Interventions](../domains/students-programs-interventions.md) for the domain, and [S3 Storage and Document Processing](../integrations/s3-and-document-processing.md) for the S3 wrapper and extraction utilities.

## Participants

| Piece | Role |
| --- | --- |
| `app/(protected)/interventions/_components/documents-tab.tsx` | Client component: upload dialog, document table, delete and download buttons. |
| `app/(protected)/interventions/[id]/page.tsx` | Server page. It runs the same attachment query as `GET` to give `DocumentsTab` its initial documents. |
| `app/api/interventions/[id]/documents/route.ts` | Auth, validation, orchestration, and SQL. |
| `lib/aws/s3-client.ts` | `uploadDocument`, `deleteDocument`, and the bucket and client config cache. |
| `lib/auth/tool-helpers.ts` | `hasToolAccess(userId, "interventions")`. It joins `user_roles`, `role_tools` and `tools`. |

## Upload sequence

```mermaid
sequenceDiagram
  participant UI as DocumentsTab
  participant API as documents route
  participant Auth as Session and user
  participant DB as intervention_attachments
  participant S3 as S3 bucket

  UI->>API: POST multipart (file, description)
  API->>Auth: getServerSession
  Auth-->>API: session or 401
  API->>Auth: getCurrentUserAction
  Auth-->>API: user or 500
  API->>Auth: hasToolAccess interventions
  Auth-->>API: allowed or 403
  API->>API: parse id (400), file present (400), size at most 10 MB (400)
  API->>S3: uploadDocument (HeadBucket, PutObject, presign)
  S3-->>API: key and 1h signed url
  API->>DB: INSERT row RETURNING id
  DB-->>API: attachment id
  API-->>UI: success with id, key, url, size
  UI->>API: GET list (refresh)
  API-->>UI: attachments newest first
```

Caption: the `POST` path, with the status code returned at each guard.

### Step by step

1. **Client.** The dialog posts a `FormData` with `file` and the optional `description`. The `<input>` has `accept=".pdf,.doc,.docx,.txt,.png,.jpg,.jpeg"` and the dialog text says "max 10MB". These are only browser hints. On success it shows a toast, closes the dialog, and re-fetches the list. Failures surface `error.error` from the JSON body in a toast.
2. **Session.** `getServerSession()` returns nothing when the user is unauthenticated, so the route responds `401 Unauthorized`.
3. **Current user.** `getCurrentUserAction()` must succeed with data. Otherwise the route returns `500 Failed to get user data`.
4. **Tool access.** `hasToolAccess(user.id, "interventions")` must be true, otherwise `403`. The helper swallows query errors and returns `false`, so a database failure during the check also surfaces as a 403.
5. **Validation.** The `[id]` segment goes through `parseInt`, and `NaN` gives `400 Invalid intervention ID`. A missing `file` form field gives `400 No file provided`. A file over `10 * 1024 * 1024` bytes gives `400 File size exceeds 10MB limit`. That is the only server-side content rule. The route doesn't check MIME type or extension, and it doesn't check that the intervention exists.
6. **S3 upload.** The file is read into a `Buffer` and passed to `uploadDocument` with `userId: "intervention-<id>"`. The object key is `intervention-<id>/<Date.now()>-<originalFileName>`. Object metadata carries `interventionId`, `uploadedBy` and `description`, plus `userId` and `uploadedAt` added by the wrapper. `uploadDocument` calls `ensureDocumentsBucket()` first, which may create the bucket and its CORS rules. It then runs `PutObject` and returns the key plus a 1-hour pre-signed GET URL. Bucket name and region come from `Settings.getS3()`, defaulting to `jocular-kangaroo-documents` and `us-east-1`. The config and client are cached until `clearS3Cache()` is called.
7. **Database record.** One parameterised `INSERT INTO intervention_attachments (intervention_id, file_name, file_key, file_size, content_type, description, uploaded_by, uploaded_at) ... RETURNING id` runs through `executeSQL`. The S3 `key` is stored as `file_key`. The signed URL is not stored.
8. **Response.** The route returns `{ success: true, data: { id, fileName, key, url, size, contentType } }`.

## List flow

`GET` repeats the session, user and tool-access guards (`401`, `500`, `403`). It then validates the id and selects attachments for that intervention, left-joined to `users` for the uploader name, ordered by `uploaded_at DESC`. It returns metadata only (`id`, `fileName`, `fileKey`, `fileSize`, `contentType`, `description`, `uploadedAt`, `uploadedBy`). It never returns signed URLs. The Documents tab downloads a file by calling `/api/documents/download?key=<fileKey>`. No route file exists at that path in the repository, so that call has no handler to serve it.

The intervention detail page runs the same SQL on the server for the initial render instead of calling the API. That makes the query a duplicated definition, and any change to it must be made in both places.

## Delete flow

`DELETE /api/interventions/[id]/documents?attachmentId=<n>` goes through the same three guards. It then:

1. Rejects a missing or non-numeric `attachmentId` with `400`.
2. Selects `file_key, uploaded_by` where the attachment id **and** the intervention id match. A miss returns `404 Attachment not found`.
3. Allows the delete only when the caller is the uploader or has the `Administrator` role (`currentUser.roles`). Otherwise it returns `403 You can only delete your own attachments`.
4. Calls `deleteDocument(fileKey)` on S3.
5. Runs `DELETE FROM intervention_attachments WHERE id = $1`.

The client asks for `confirm()` before sending the request, and it disables the row's button while the delete is in flight.

## Failure and cleanup semantics

All three handlers wrap their work in `try/catch` and return a generic `500` (`Failed to upload document`, `Failed to fetch documents`, `Failed to delete document`). The details go to the request-scoped logger, which carries a generated `requestId`. S3 wrapper errors are thrown through `createError` with codes such as `S3_UPLOAD_ERROR`, `S3_DELETE_ERROR`, `S3_BUCKET_CHECK_ERROR` and `S3_BUCKET_CREATE_ERROR`.

There is **no transaction and no compensating action** across S3 and the database:

- **Upload.** If the S3 `PutObject` fails, nothing is written to the database and the client sees a 500. If S3 succeeds but the `INSERT` fails, the object stays in the bucket with no row pointing to it. The route doesn't delete it.
- **Delete.** S3 is deleted first. If that fails, the database row is kept and the user can retry. If S3 succeeds but the SQL `DELETE` fails, the row remains and points to a missing object.
- **Intervention deletion.** `actions/db/interventions-actions.ts` deletes `intervention_attachments` rows when it deletes an intervention. It doesn't call `deleteDocument`, so the S3 objects are left behind.
- Upload keys include a millisecond timestamp, so re-uploading the same file name does not overwrite an earlier object.

## Text extraction is not part of this flow

Despite what an "upload, then extract" model might suggest, the route never reads the file's text. `lib/document-processing.ts` (`extractTextFromDocument` for pdf, docx and txt, with ppt and pptx throwing "not implemented") has no callers in the repository. Uploaded files are only stored and listed. Anyone adding extraction (for example for search or AI summaries) would hook in after the S3 upload and before or after the insert. They would also have to decide how a failed extraction affects the already-stored object.

## Things to watch when changing this flow

- **Schema drift.** The SQL under `infra/database/schema/` (`006-intervention-tables.sql`, `jockular-kangaroo-schema.sql`) defines `intervention_attachments` with `document_id` and `created_by`. The route and the detail page use `file_name`, `file_key`, `file_size`, `content_type`, `uploaded_by` and `uploaded_at`. The checked-in schema files do not contain the columns the code reads and writes, so the live database must have been altered by some other means. Reconcile this before relying on a fresh schema build. See [Database Schema and Migrations](../operations/database-schema-and-migrations.md).
- **Server-side type enforcement.** To restrict file types, add a check in the route. The `accept` attribute in the UI is the only restriction today.
- **Size ceiling.** The 10 MB limit exists in the route and in the dialog copy. The request body is fully buffered in memory.
- **Bucket permissions.** Because `uploadDocument` calls `ensureDocumentsBucket()` on every upload, the app's IAM identity needs bucket head, create and CORS permissions as well as object access (unless the bucket is pre-provisioned).
