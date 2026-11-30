---
type: concept
title: Settings and Configuration
description: How runtime configuration works. It covers DB-backed settings with a 5-minute cache and environment-variable fallback, the env validation helpers, the environment variables the deployment needs, and the admin APIs for managing, importing and testing settings.
tags: [settings, configuration, environment-variables, admin, caching, amplify]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:11:49.873Z
sources:
  - id: openwiki-source-3f56f02102fa8ab13b62807d
    resource: repo://actions/create-github-issue-action.ts
  - id: openwiki-source-d497515c8ae7378c81bb6087
    resource: repo://actions/db/settings-actions.ts
  - id: openwiki-source-7eb3baf3e9deaac32df9d548
    resource: repo://amplify.yml
  - id: openwiki-source-65130f20687a0197297743cc
    resource: repo://app/api/admin/settings/import/route.ts
  - id: openwiki-source-abf8f5e57db63dd05800a931
    resource: repo://app/api/admin/settings/route.ts
  - id: openwiki-source-36e61bacf14bdab673e1ce83
    resource: repo://app/api/admin/settings/test/route.ts
  - id: openwiki-source-cc9e80c5ad880342a0d4489e
    resource: repo://docs/ENVIRONMENT_VARIABLES.md
  - id: openwiki-source-ebe86b508a7c85c5f15d9b97
    resource: repo://lib/aws/s3-client.ts
  - id: openwiki-source-c477884f980cd47ee5222c18
    resource: repo://lib/env-validation.ts
  - id: openwiki-source-f95c8c0860d320891c9861d1
    resource: repo://lib/settings-manager.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:11:49.873Z" }
---

# Settings and Configuration

Configuration has two layers:

1. **Environment variables** are baked in at build and deploy time. They cover authentication, database access and AWS region. They are written to `.env` by [`amplify.yml`](../../amplify.yml) and checked by [`lib/env-validation.ts`](../../lib/env-validation.ts).
2. **DB-backed settings** are rows in the `settings` table. They hold operational values such as AI provider keys, the S3 bucket and the GitHub token. Administrators can change them at runtime without a redeploy. They are read through [`lib/settings-manager.ts`](../../lib/settings-manager.ts).

For the admin UI that edits settings, see [Admin Console](../domains/admin-console.md). For how environments are built and deployed, see [Deployment and Environments](../operations/deployment-and-environments.md).

## DB-backed settings

### Storage model

Settings live in a `settings` table. It has a unique `key`, a `value`, `description`, `category`, an `is_secret` flag, and timestamps (`infra/database/schema/002-tables.sql`). The TypeScript `Setting` shape and all CRUD live in [`actions/db/settings-actions.ts`](../../actions/db/settings-actions.ts). It is a `"use server"` module that talks to the database through `executeSQL` (the RDS Data API adapter).

The schema declares `value TEXT NOT NULL`, but the upsert action writes SQL `NULL` when the input value is empty. Check the deployed schema before relying on null values.

### Read path: `getSetting`

`getSetting(key)` in `lib/settings-manager.ts` resolves a value in this order:

1. **In-process cache.** A module-level `Map` holds entries with a 5-minute TTL (`CACHE_TTL`). A fresh entry is returned immediately. This includes a cached "not found" (`null`).
2. **Database.** `getSettingValueAction(key)` runs `SELECT value FROM settings WHERE key = :key`. The result is cached, including `null`. This function has no auth check because it is for internal use. It swallows DB errors and returns `null`.
3. **Environment fallback.** If the DB value is `null` (missing row, empty, or an error), the code returns `process.env[key] || null`. The env value is never cached. The `process.env` lookup runs again on every call after a cache hit on `null`.

Consequences:

- A DB value always wins over an env var of the same name.
- Because a `null` DB result is cached, a newly added DB row is not seen until the cache is invalidated or expires.
- The cache is per server process. A write on one instance invalidates only that instance's cache. Other instances can serve stale values for up to 5 minutes.
- `getSettings(keys)` fetches several keys in parallel. `getRequiredSetting(key)` throws `Required setting <key> is not configured` when neither source has a value.

The `Settings` object offers typed bundles built on `getSetting`: Azure OpenAI, Bedrock, Google AI, OpenAI, Latimer, Google Vertex, S3 (`S3_BUCKET`, `AWS_REGION`) and GitHub (`GITHUB_ISSUE_TOKEN`). In the current code only two consumers use them: `Settings.getS3()` in `lib/aws/s3-client.ts` and `Settings.getGitHub()` in `actions/create-github-issue-action.ts`. The AI-provider getters have no callers in the repository. Provider keys can be stored and imported, but the settings manager does not currently feed them to any provider code.

### Invalidation

`revalidateSettingsCache(key?)` deletes one key or clears the whole map. It also dynamically imports and calls `clearS3Cache()` from `lib/aws/s3-client.ts`. The S3 module keeps its own cache of bucket/region and a built `S3Client` with no TTL, so those are only refreshed through this call. The S3 module defaults to bucket `jocular-kangaroo-documents` and region `us-east-1` when neither source supplies a value.

`upsertSettingAction` and `deleteSettingAction` call `revalidateSettingsCache()` with no key, so any write clears the entire cache.

```mermaid
flowchart TD
  A[getSetting key] --> B{Fresh cache entry?}
  B -- yes --> R[Return cached value]
  B -- no --> C[getSettingValueAction: SELECT from settings]
  C --> D[Cache result, including null]
  D --> E{DB value non-null?}
  E -- yes --> R
  E -- no / DB error --> F[process.env key or null]
  F --> R2[Return env value, not cached]
```

### Secrets handling

- `getSettingsAction` (list) replaces `value` with `••••••••` for rows where `is_secret = true`. It adds a computed `has_value` flag so the UI can show whether a secret is set. Rows are ordered by `category, key`.
- `upsertSettingAction` returns the same masked projection. When an existing secret is updated with an empty value, the stored value is kept and only description, category and `is_secret` change. This lets the edit form re-save without re-entering the secret.
- `getSettingActualValueAction(key)` is the only path that returns an unmasked value to the UI. It is admin-only.

### Authorization

Every public action (`getSettingsAction`, `upsertSettingAction`, `deleteSettingAction`, `getSettingActualValueAction`, `testSettingConnectionAction`) requires a session and the `administrator` role through `hasRole`. It returns `UNAUTHORIZED` or `FORBIDDEN` errors otherwise. `getSettingValueAction` is the exception: it has no checks and must only be called from server code such as the settings manager.

## Admin API

All routes under `app/api/admin/settings` start with `requireAdmin()` and are wrapped in `withErrorHandling`. They delegate to the actions above, so the role is checked twice.

| Route | Behavior |
|-------|----------|
| `GET /api/admin/settings` | Lists all settings, with secrets masked. |
| `POST /api/admin/settings` | Upserts a setting from the JSON body (`CreateSettingInput`). |
| `DELETE /api/admin/settings?key=…` | Deletes a setting. Returns 400 if `key` is missing. |
| `POST /api/admin/settings/import` | Copies known env vars into the DB. See below. |
| `POST /api/admin/settings/test` | Calls `testSettingConnectionAction(key, value)`. Returns 400 if `key` is missing. |

The admin page under `app/(protected)/admin/settings/_components` (`settings-client.tsx`, `settings-form.tsx`, `settings-table.tsx`) groups settings by `category` (`uncategorized` if empty) and calls these routes.

### Import from environment

The import route holds a fixed allow-list, `IMPORTABLE_SETTINGS`. It has 15 keys in three categories:

- `ai_providers`: Azure OpenAI (key, endpoint, resource name), Bedrock (access key, secret, region), `GOOGLE_API_KEY`, `OPENAI_API_KEY`, `LATIMER_API_KEY`, and the Google Vertex project, location and credentials.
- `storage`: `S3_BUCKET`, `AWS_REGION`.
- `external_services`: `GITHUB_ISSUE_TOKEN`.

Each entry carries a description, a category and an `isSecret` flag. For every key whose `process.env` value is non-empty, the route calls `upsertSettingAction`. This overwrites any existing DB value. It responds with `{ imported, errors }`.

Failure semantics: `upsertSettingAction` reports failures as an `ActionState` result and does not throw. The route's `try/catch` therefore rarely fires, and `imported` counts attempted upserts rather than confirmed successes. Keys not in the allow-list cannot be imported.

### Connection tests

`testSettingConnectionAction` branches on the key (`AZURE_OPENAI_KEY`, `GOOGLE_API_KEY`, `S3_BUCKET`, `GITHUB_ISSUE_TOKEN`). Each branch is a TODO stub that returns a success message saying the test is "not yet implemented". Other keys return "Connection test not available for this setting". A "successful" test response therefore does not mean the credential is valid.

## Environment variables and validation

### Validation helpers

`lib/env-validation.ts` contains a static `ENV_VARS` list and three groups of helpers. It deliberately avoids the logger so it can run in Edge Runtime and client code.

- `validateEnv()` returns `{ isValid, missing, warnings }`. A required var that is unset goes to `missing`. An unset optional var adds a warning. It also requires at least one of `AWS_REGION`, `AWS_DEFAULT_REGION` or `NEXT_PUBLIC_AWS_REGION`. It warns if neither `ANTHROPIC_API_KEY` nor `OPENAI_API_KEY` is set.
- `requireValidEnv()` throws `EnvironmentValidationError`, which carries `missingVars` and `warnings`, when validation fails. In `development` it prints warnings with `console.warn`.
- `getRequiredEnv(name)` and `getOptionalEnv(name, default)` are small accessors.

Currently nothing in the repository calls `validateEnv` or `requireValidEnv` outside the module. Validation is available but not wired into startup. A missing variable typically shows up later as a runtime error from the component that needs it.

Required by validation: `AUTH_URL`, `AUTH_SECRET`, `AUTH_COGNITO_CLIENT_ID`, `AUTH_COGNITO_ISSUER`, `RDS_RESOURCE_ARN`, `RDS_SECRET_ARN`, `RDS_DATABASE_NAME`, `NEXT_PUBLIC_AWS_REGION`, `S3_BUCKET_NAME`. Optional: `AUTH_COGNITO_CLIENT_SECRET`, `AWS_REGION`, `AWS_DEFAULT_REGION`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `NODE_ENV`.

Note the naming difference: validation requires the env var `S3_BUCKET_NAME`, while runtime S3 code reads the setting/env key `S3_BUCKET`.

### Build and deploy

`amplify.yml` installs Node 20 and a pinned Bun, runs `bun install --frozen-lockfile`, then writes a `.env` file at build time. The command is `printenv | grep -E '^AUTH_|^NEXT_PUBLIC_|^RDS_|^SQL_|^S3_|^NODE_ENV' > .env`. Only variables with those prefixes reach the built app. Anything else, such as `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` or `GITHUB_ISSUE_TOKEN`, is not forwarded and must be supplied another way. The DB-backed settings layer is the intended route for such secrets. The build then runs `bun run build` and serves `.next`. It also sets security headers (`X-Frame-Options`, `X-Content-Type-Options`) and `Cache-Control: no-store` for `/api/*`.

[`docs/ENVIRONMENT_VARIABLES.md`](../../docs/ENVIRONMENT_VARIABLES.md) is the operator guide. Key points:

- Amplify's console forbids `AWS_`-prefixed variables, but Amplify supplies `AWS_REGION` and `AWS_DEFAULT_REGION` at runtime. `NEXT_PUBLIC_AWS_REGION` is the fallback.
- The Amplify WEB_COMPUTE platform needs an SSR Compute role with RDS Data API and Secrets Manager permissions. Without it, requests fail with "Could not load credentials from any providers".
- `SQL_LOGGING` should be off in production.
- The doc lists `NEXT_PUBLIC_COGNITO_USER_POOL_ID`, `NEXT_PUBLIC_COGNITO_CLIENT_ID` and `NEXT_PUBLIC_COGNITO_DOMAIN` as required. Code-level validation does not check them. The code also requires `RDS_DATABASE_NAME` and `S3_BUCKET_NAME`, which the doc table omits. Treat the two as complementary.
- `/api/health` is the suggested check for env, database and credentials.

## Changing configuration safely

- **New runtime-tunable value:** read it with `getSetting`. Add a typed getter to `Settings` if it is a bundle. Add it to `IMPORTABLE_SETTINGS` if admins should be able to seed it from the environment. Choose `isSecret` deliberately, because it controls masking.
- **New infrastructure variable:** make sure its prefix is matched by the `printenv | grep` filter in `amplify.yml`. Otherwise the build will not see it. Add it to `ENV_VARS` and the docs.
- **Caches that hold derived state:** any module that caches something built from a setting, as the S3 client does, must be cleared from `revalidateSettingsCache`. Otherwise it keeps serving stale values after an admin change.
- **Multi-instance deployments:** remember that cache invalidation is local to one process.

## Tests

`app/(protected)/admin/settings/_components/settings-client.test.tsx` covers the admin settings UI. Nothing in the repository tests `getSetting` caching or `env-validation` directly.
