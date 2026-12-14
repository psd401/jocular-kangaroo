---
type: architecture
title: System Overview
description: Layered architecture and runtime topology of Jocular Kangaroo, a K-12 intervention tracking app. It covers the Next.js App Router with public and protected route groups, server actions, lib adapters, the RDS Data API, Cognito, S3, and the CDK stacks that provision them.
tags: [architecture, overview, nextjs, aws, amplify, rds-data-api, cognito, s3, cdk]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:11:50.794Z
sources:
  - id: openwiki-source-7b6be5f0e669bc81a6053061
    resource: repo://__tests__/auth-config.test.ts
  - id: openwiki-source-05472e17244d1211466582cd
    resource: repo://__tests__/field-mapper.test.ts
  - id: openwiki-source-d55eb2763e4ba4f3ecabe28d
    resource: repo://__tests__/middleware-auth.test.ts
  - id: openwiki-source-13247b880207ec955861fc37
    resource: repo://__tests__/server-session.test.ts
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-ea70eb6c045047448e446296
    resource: repo://.gitignore
  - id: openwiki-source-03f9da4fd530a6b534a74727
    resource: repo://actions/db/get-current-user-action.ts
  - id: openwiki-source-802ca9af6046e0eb17eecbd4
    resource: repo://actions/db/intervention-programs-actions.ts
  - id: openwiki-source-7eb3baf3e9deaac32df9d548
    resource: repo://amplify.yml
  - id: openwiki-source-87f48d942897d22c1e1e63b3
    resource: repo://app/(protected)/layout.tsx
  - id: openwiki-source-cb8dbb28d49f672186ae4f68
    resource: repo://app/api/health/route.ts
  - id: openwiki-source-85c9a9c199e2e42be5f81466
    resource: repo://app/api/interventions/%5Bid%5D/documents/route.ts
  - id: openwiki-source-850cd942fe1e04537aa0d1df
    resource: repo://app/layout.tsx
  - id: openwiki-source-f1b1f400cd530c11899cffa3
    resource: repo://auth.ts
  - id: openwiki-source-a2371d6362e5db4bc834ad03
    resource: repo://CLAUDE.md
  - id: openwiki-source-12549a5c2fef9555bc37f86a
    resource: repo://docs/SPECIFICATION.md
  - id: openwiki-source-67809c57c7abcab768f6a330
    resource: repo://infra/bin/infra.ts
  - id: openwiki-source-1df17e93819caeccc77ddeaf
    resource: repo://infra/database/lambda/index.ts
  - id: openwiki-source-591ec619e0b2dcbc67aee4a0
    resource: repo://infra/database/schema/002-tables.sql
  - id: openwiki-source-ef8e28861e5fd42c923f3530
    resource: repo://infra/database/schema/005-initial-data.sql
  - id: openwiki-source-8240e7db6c1aef2fa5435f82
    resource: repo://infra/database/schema/008-intervention-data.sql
  - id: openwiki-source-bc200f84daee9756cd4829df
    resource: repo://infra/lib/auth-stack.ts
  - id: openwiki-source-64c01987a2506e27af756285
    resource: repo://infra/lib/database-stack.ts
  - id: openwiki-source-443c7e390095ef6eae3b13e2
    resource: repo://infra/lib/frontend-stack.ts
  - id: openwiki-source-911cc9327b29db84c96867d9
    resource: repo://infra/lib/infra-stack.ts
  - id: openwiki-source-7c26eda6905cdd063aa42311
    resource: repo://infra/lib/storage-stack.ts
  - id: openwiki-source-7f4275ed0671c1a0d5f920da
    resource: repo://infra/test/ci-cdk.context.json
  - id: openwiki-source-e6b0c2d89000a48d203cba43
    resource: repo://lib/auth/server-session.ts
  - id: openwiki-source-cf7913a70aae40c94c6a11ba
    resource: repo://lib/auth/tool-helpers.ts
  - id: openwiki-source-ee2b055a9532efcc0820c7a3
    resource: repo://lib/aws/auth.ts
  - id: openwiki-source-ebe86b508a7c85c5f15d9b97
    resource: repo://lib/aws/s3-client.ts
  - id: openwiki-source-634ab3028e7034b380a8cdde
    resource: repo://lib/db/data-api-adapter.ts
  - id: openwiki-source-7b0442ccd9c611c800a20e5b
    resource: repo://lib/db/drizzle-client.ts
  - id: openwiki-source-c477884f980cd47ee5222c18
    resource: repo://lib/env-validation.ts
  - id: openwiki-source-b8ede4d5392657fa082ef6c5
    resource: repo://lib/error-utils.ts
  - id: openwiki-source-f95c8c0860d320891c9861d1
    resource: repo://lib/settings-manager.ts
  - id: openwiki-source-9166d99273c429f447e8e564
    resource: repo://middleware.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-a44228f6f984e27ca015d987
    resource: repo://types/auth-types.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:11:50.794Z" }
---

# System Overview

Jocular Kangaroo ("K-12 Intervention Tracking System", see `app/layout.tsx` metadata) is a single Next.js 15 App Router application server-rendered on **AWS Amplify (WEB_COMPUTE)**. It stores relational data in **Aurora Serverless v2 PostgreSQL** reached only via the **RDS Data API**, authenticates users through **NextAuth v5 with Amazon Cognito** (Google as the federated identity provider), and keeps uploaded documents in **S3**. All AWS resources are defined with **AWS CDK** under `infra/`.

This page is the map. Each layer has a deeper page:

- [Frontend and Routing](./frontend-and-routing.md): route groups, layouts, components.
- [Authentication and Sessions](./authentication-and-sessions.md): NextAuth, JWT, middleware, sign-out.
- [Authorization, Roles and Tools](./authorization-roles-and-tools.md): RBAC and tool access.
- [Data Layer](./data-layer.md): `executeSQL`, Drizzle, field mapping.
- [Infrastructure (CDK)](./infrastructure-cdk.md): stack-by-stack detail.

## Runtime topology

```mermaid
flowchart LR
  B["Browser"] --> MW["Next.js middleware auth gate"]
  subgraph AMP["AWS Amplify SSR compute"]
    MW --> PG["App Router pages: public and protected"]
    MW --> API["Route handlers app/api"]
    PG --> SA["Server actions actions/db"]
    API --> LIB["lib adapters"]
    SA --> LIB
  end
  LIB -->|"rds-data ExecuteStatement"| DA["RDS Data API"]
  DA --> AUR["Aurora PostgreSQL via Secrets Manager"]
  LIB -->|"PutObject GetObject presign"| S3["S3 documents bucket"]
  B <-->|"OAuth code flow with PKCE"| COG["Cognito hosted UI"]
  COG --> GOO["Google identity provider"]
  MW -.->|"NextAuth session JWT cookie"| COG
```

Caption: browser requests pass the middleware auth gate, run in Amplify SSR compute (pages, route handlers, server actions), and reach Aurora (Data API) and S3 through `lib` adapters. Sign-in is a redirect round trip to Cognito.

There is no application server outside Amplify and no database connection pool. Server code talks to Aurora with signed HTTPS calls, and the Amplify compute role supplies AWS credentials.

## Layers

Project guidance (`CLAUDE.md`) describes a layered flow of presentation, application, then infrastructure. In the repository it maps like this:

| Layer | Location | Responsibility |
| --- | --- | --- |
| Edge gate | `middleware.ts`, `auth.ts` | Wraps NextAuth `auth()`. Redirects requests without a session user id to `/api/auth/signin?callbackUrl=...`. |
| Presentation | `app/`, `components/` | Pages, layouts, client components, shadcn/ui. |
| Application | `actions/db/*.ts`, `app/api/**/route.ts`, `app/actions/` | Server actions (`"use server"`) and route handlers that hold business logic, validation (zod) and authorization checks. |
| Adapters | `lib/` | Session, DB, S3, logging, error and settings utilities. |
| Infrastructure | `infra/` | CDK app and the Lambda that initializes the database schema. |

### Presentation: App Router and route groups

`app/layout.tsx` is the root layout. It wraps every page in `AuthSessionProvider`, renders `GlobalHeader` and mounts the `sonner` `Toaster`. Route groups attach layouts without affecting URLs:

- `app/(public)/` holds the landing page `/` and `/signout`.
- `app/(protected)/` holds every authenticated screen (`dashboard`, `students`, `programs`, `interventions`, `users`, `admin`, `page/[pageId]`, ...). Its `layout.tsx` is a client layout that only wraps children in `UserProvider`, which loads the current user and roles once.
- `app/auth/error` and `app/api/**` sit outside both groups.

The group name does not protect anything. Authentication is enforced by `middleware.ts`, using an explicit `PUBLIC_PATHS` list (`/`, `/signout`, `/api/auth`, `/api/public`, `/api/health`, `/api/ping`, `/auth/error`, ...) and static-asset exemptions. A new public route must be added to that list, not only placed under `(public)`. Authorization is a separate per-page and per-action check, covered in [Authorization, Roles and Tools](./authorization-roles-and-tools.md). Details are in [Frontend and Routing](./frontend-and-routing.md).

### Application: server actions and route handlers

Most reads and writes go through server actions in `actions/db/` (users, roles, students, schools, interventions, intervention programs, jobs, navigation, settings), called from server components or client components. Route handlers in `app/api/` cover cases that need HTTP semantics, such as the NextAuth and sign-out endpoints, admin CRUD, the permission-filtered navigation feed, multipart intervention document upload, and operational probes. The HTTP surface is described in [API Routes](./api-routes.md), so this page does not repeat the route list.

Conventions repeated across the codebase (from `CLAUDE.md` and the action sources):

- The `CLAUDE.md` action template has actions return `ActionState<T>` (`isSuccess`, `message`, optional `data`), built with `handleError` and `createSuccess` from `lib/error-utils.ts`. `handleError` logs by error level and returns a user-safe failure state.
- Actions typically start by resolving the caller. `getCurrentUserAction()` reads the NextAuth session through `getServerSession()`, looks up the user by `cognito_sub`, falls back to matching by email and relinking the `cognito_sub`, and otherwise creates the user. It assigns the role named `student` only if a `roles` row with that exact name exists, and it updates `last_sign_in_at`. Authorization then uses `hasToolAccess(userId, toolIdentifier)` from `lib/auth/tool-helpers.ts`, which joins `user_roles`, `role_tools` and `tools`.
- Logging goes through `lib/logger` (`createLogger`, `generateRequestId`, `startTimer`). `console.*` is banned by ESLint.

Style varies in practice: some actions (for example `intervention-programs-actions.ts`) return plain `{ isSuccess, message }` objects, and `getCurrentUserAction()` returns plain objects with a `"DB error"` message instead of `handleError`. Treat `CLAUDE.md` as the target and the actions as a mixed implementation.

### Adapters: `lib/`

| Area | Files | Role |
| --- | --- | --- |
| Session | `lib/auth/server-session.ts` | `getServerSession()` wraps NextAuth `auth()` and returns `{ sub, email, ... }` or `null`. It never throws. |
| Database | `lib/db/data-api-adapter.ts` | `executeSQL`, `executeTransaction` and hand-written helpers over `RDSDataClient`. `field-mapper.ts` converts snake_case columns to camelCase. `drizzle-client.ts` is a second path, currently used only for connection testing. |
| Storage | `lib/aws/s3-client.ts` | Upload, delete, presigned URL and bucket-ensure helpers over `S3Client`. Bucket name and region come from `Settings.getS3()`. |
| Config | `lib/settings-manager.ts` | `getSetting(key)` reads the database `settings` table through `getSettingValueAction` with a 5-minute in-memory cache, then falls back to `process.env`. `revalidateSettingsCache` also clears the S3 client cache. |
| Cross-cutting | `lib/logger.ts`, `lib/error-utils.ts`, `lib/env-validation.ts`, `lib/api-utils.ts` | Logging, error handling, environment checks. |

`lib/aws/auth.ts` is an older Cognito verifier that returns a placeholder user. It is not the session source. The session source is NextAuth via `auth.ts`.

## Data flow: a typical request

1. The browser requests a protected page. `middleware.ts` runs NextAuth `auth()`. With no session it redirects to `/api/auth/signin`. Otherwise it continues.
2. The page, usually an async server component, calls one or more server actions.
3. Each action gets the session through `getServerSession()`, resolves the app user with `getCurrentUserAction()`, and checks tool access.
4. SQL runs through `executeSQL` with named Data API parameters. The adapter signs an `ExecuteStatement` call to RDS, retries transient errors up to 3 attempts, and returns camelCase rows.
5. The action wraps results as `ActionState<T>` and may call `revalidatePath`. The page renders.

Document uploads (`POST /api/interventions/[id]/documents`) follow a similar chain: session, current user, `hasToolAccess(..., "interventions")` (403 on failure), a 10 MB size cap, `uploadDocument` to S3 under a key of the form `<userId>/<timestamp>-<fileName>`, then a metadata row written through `executeSQL`.

## Authentication topology

`auth.ts` configures a single Cognito OIDC provider with PKCE and nonce, a public client (no client secret at the token endpoint), `prompt: "login"`, and a stateless JWT session with a 24-hour `maxAge` in an `httpOnly` cookie. The `jwt` callback stores the Cognito tokens and an `expiresAt`. Once expired, the token resolves to `null`. Cognito itself federates to Google (the CDK `AuthStack` registers only Google as a supported identity provider and disables self-sign-up). Sign-out goes to `/api/auth/federated-signout`, which clears auth cookies and redirects to the Cognito `/logout` endpoint. Full detail is in [Authentication and Sessions](./authentication-and-sessions.md).

## Infrastructure: CDK stacks

`infra/bin/infra.ts` is the CDK app entrypoint. It instantiates stacks per environment, named `JocularKangaroo-<Kind>Stack-<Dev|Prod>`, and tags them with `Project`, `Owner` and `Environment`.

| Stack | Provisions |
| --- | --- |
| `DatabaseStack` (dev and prod) | VPC (public and isolated subnets), Secrets Manager credentials, an Aurora PostgreSQL 15.3 Serverless v2 cluster with `enableDataApi: true`, an RDS Proxy, and a db-init Lambda wired as a CloudFormation custom resource. Prod uses larger capacity (2 to 8 ACU plus a reader), 7-day backups, deletion protection and `RETAIN`. Dev uses 0.5 to 2 ACU and `DESTROY`. |
| `AuthStack` (dev and prod) | Cognito User Pool (email sign-in, no self sign-up), the Google identity provider, a hosted-UI domain, and a public web client using the authorization-code grant. Callback and logout URLs are computed in `infra.ts` (localhost plus the dev domain for dev, `prod.<baseDomain>` for prod). The Google secret comes from Secrets Manager, or a dummy value when `-c ci=true`. |
| `StorageStack` (dev and prod) | Private, encrypted, versioned S3 documents bucket with a 30-day expiration lifecycle. |
| `FrontendStack` (dev and prod) | Amplify app (`WEB_COMPUTE`), an SSR compute role and a service role, both granted `rds-data:*` and Secrets Manager read, and a WAF web ACL (rate limit of 2000 requests per 5 minutes per IP). It is created only when `-c baseDomain=...` is supplied. |
| `InfraStack` | An empty placeholder stack from the CDK template. |

Stacks are independent: `infra.ts` passes no cross-stack references. Values flow to the app as environment variables that an operator sets in the Amplify console (`AUTH_URL`, `AUTH_SECRET`, `AUTH_COGNITO_*`, `NEXT_PUBLIC_COGNITO_*`, `RDS_RESOURCE_ARN`, `RDS_SECRET_ARN`, and so on). The `FrontendStack` output prints this checklist. The Amplify build copies variables matching `AUTH_`, `NEXT_PUBLIC_`, `RDS_` and `SQL_` (plus `S3_` and `NODE_ENV` in `amplify.yml`) into `.env` before `bun run build`, so values must exist at build time. The S3 bucket is likewise not wired by CDK. The app resolves its name from the `S3_BUCKET` setting, and `S3_BUCKET_NAME` is checked by `lib/env-validation.ts`.

CDK context is read in `infra/bin/infra.ts`: `baseDomain` gates `FrontendStack` and sets the callback and logout URLs, and `ci=true` swaps the Google client secret for a dummy value. The context cache `infra/cdk.context.json` is gitignored at the repository root, because its lookup keys contain the real AWS account id, so it is never committed and each checkout regenerates it during synthesis. The CI `cdk-validate` job in `.github/workflows/ci.yml` therefore copies the fixture `infra/test/ci-cdk.context.json` (cached availability zones for a placeholder account) into `infra/cdk.context.json` before running `cdk synth` and `cdk diff` with `--context baseDomain=example.com --context ci=true` and placeholder `CDK_DEFAULT_ACCOUNT` and region values. Those values are for synthesis only and are not used for deployment. See [CI/CD](../operations/ci-cd.md).

### Database provisioning and migrations

The db-init Lambda (`infra/database/lambda/index.ts`) uses only the Data API (it is not in the VPC). It runs the initial files `001` to `005` only when the `users` table is absent. On every run it applies each file in `MIGRATION_FILES` (`006` to `010` today) that has no successful row in `migration_log`, recording each attempt there, so a migration that has succeeded is skipped on later runs. A failed migration is recorded and the custom resource returns `FAILED`. Hence the rules in `CLAUDE.md`: files `001`-`005` are immutable, and new migrations must be numbered `006+` **and** added to `MIGRATION_FILES`, because the Lambda runs only the files listed there. See [Infrastructure (CDK)](./infrastructure-cdk.md) for stack detail.

## Invariants and gotchas

- **Data API only.** There is no TCP pool from the app. Missing `RDS_RESOURCE_ARN` or `RDS_SECRET_ARN` makes every query fail, and `/api/health` and `/api/navigation` surface that.
- **Credentials are implicit.** On Amplify they come from the SSR compute role. Locally they come from the AWS provider chain.
- **Middleware is the only global gate.** Server actions and route handlers must still check the session themselves, since actions can be invoked outside page navigation.
- **Dual DB access.** Drizzle is wired in but the application still uses the raw adapter. See [Data Layer](./data-layer.md), including a caveat that `executeTransaction` does not currently thread a transaction id.
- **Dev database exposure.** In the dev environment the DB security group allows port 5432 from anywhere (marked DEV ONLY in the stack). Prod allows only the VPC CIDR.
- **WAF is not auto-associated.** `FrontendStack` creates the web ACL and exports its ARN, but association with the Amplify CloudFront distribution is a manual step.
- **Stale spec.** `docs/SPECIFICATION.md` still says Next.js 14+, lists `Admin`/`Staff` roles and a `users.role` column, and lists AI/chat folders. The code uses Next.js 15.5.21, and `users` has no role column. Roles live in a `roles` table linked through `user_roles`; the seed files `005` and `008` insert names such as `Administrator`, `Teacher`, `Counselor`, `Specialist`, `Nurse` and `Principal`. `getCurrentUserAction()` looks for a `student` role that no seed file creates, so new users may end up with no role. Prefer the source and the wiki pages above.

## Operations and testing

- Commands: `bun run dev`, `bun run build`, `bun run lint` and `bun run typecheck` (both must pass before commit). From `infra/`: `bun run cdk deploy --all`, or a single stack such as `JocularKangaroo-FrontendStack-Dev`.
- Probes: `GET /api/ping` and `GET /api/health` are public. `health` checks environment, auth configuration and Data API connectivity with diagnostic detail. `GET /api/db/test-connection` needs a session.
- Tests under `__tests__/` are narrow: `middleware-auth.test.ts`, `auth-config.test.ts`, `server-session.test.ts` and `field-mapper.test.ts`. The data adapter, S3 client and actions have little direct test coverage. See the testing pages for detail.
- Extension points: add a page by creating a route under `app/(protected)/` with a layout, add an action in `actions/db/`, and add a `tools` plus `navigation_items` row through a new `006+` style migration so the sidebar and `hasToolAccess` recognize it.
