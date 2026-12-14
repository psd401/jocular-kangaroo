---
type: quickstart
title: Quickstart
description: Entry point for Jocular Kangaroo, the Peninsula SD K-12 intervention tracking app (Next.js 15, AWS Amplify, Aurora, Cognito). It lists commands, critical rules and a task-to-page routing map for the wiki.
tags: [quickstart, overview, commands, critical-rules, routing, nextjs, aws]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:11:50.794Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-ea70eb6c045047448e446296
    resource: repo://.gitignore
  - id: openwiki-source-a2371d6362e5db4bc834ad03
    resource: repo://CLAUDE.md
  - id: openwiki-source-f317ee207e1653d2033c81a4
    resource: repo://CONTRIBUTING.md
  - id: openwiki-source-47148825ef0aa9f055d542e0
    resource: repo://DEVELOPER_GUIDE.md
  - id: openwiki-source-2fda883e9b76745f69f487f7
    resource: repo://eslint.config.mjs
  - id: openwiki-source-67809c57c7abcab768f6a330
    resource: repo://infra/bin/infra.ts
  - id: openwiki-source-1df17e93819caeccc77ddeaf
    resource: repo://infra/database/lambda/index.ts
  - id: openwiki-source-02c1c3e7ce0e117f6c17565e
    resource: repo://infra/package.json
  - id: openwiki-source-634ab3028e7034b380a8cdde
    resource: repo://lib/db/data-api-adapter.ts
  - id: openwiki-source-181900f7b01200012424ef27
    resource: repo://lib/db/field-mapper.ts
  - id: openwiki-source-9166d99273c429f447e8e564
    resource: repo://middleware.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:11:50.794Z" }
---

# Quickstart

Jocular Kangaroo is Peninsula School District's K-12 Intervention Tracking System. Staff use it to track students, schools, programs and interventions, and to attach documents to interventions. It is one Next.js 15 App Router app. Amplify SSR hosts it, and Aurora Serverless v2 PostgreSQL stores the data. The app reaches the database only through the RDS Data API. Sign-in goes through NextAuth v5 with Amazon Cognito, with Google as the federated identity provider. Documents live in S3, and AWS CDK under `infra/` defines everything.

For the topology and layering, read [System Overview](architecture/system-overview.md).

## Commands

Use **bun**, not npm, yarn or pnpm. The one exception is `infra/database/lambda/`, which keeps npm.

```bash
bun install                 # CI uses --frozen-lockfile
bun run dev                 # http://localhost:3000 (add --turbo for Turbopack)
bun run build
bun run lint                # next lint + custom logging plugin; must pass
bun run typecheck           # tsc --noEmit; must pass
bun run test                # jest (also test:watch, or: bun run test -- path/to/file)

# Drizzle (see Data Layer)
bun run db:generate | db:migrate | db:push | db:pull | db:studio | db:check

# Infrastructure (run from infra/; `cdk` is a script in infra/package.json)
cd infra && bun run build                                        # tsc
cd infra && bun run cdk synth
cd infra && bun run cdk deploy --all
cd infra && bun run cdk deploy JocularKangaroo-FrontendStack-Dev
```

`package.json` and `infra/package.json` define the scripts. [Deployment and Environments](operations/deployment-and-environments.md) covers deploy runbooks.

**Environment file.** The repository has no `.env.example`, even though `README.md`, `DEVELOPER_GUIDE.md` and `CONTRIBUTING.md` tell you to copy one. Create `.env.local` by hand. `.gitignore` ignores `.env*`, so it is never committed. `AMPLIFY_APP_ORIGIN` appears only in those docs; no source file in the repository reads it.

**CDK context cache.** `infra/cdk.context.json` is an untracked, gitignored CDK lookup cache. Its keys hold the real AWS account, so it is never committed. CI does not use it. Before `synth` or `diff`, CI copies `infra/test/ci-cdk.context.json` to `infra/cdk.context.json` and runs with `--context baseDomain=example.com --context ci=true` and dummy `CDK_DEFAULT_ACCOUNT` and `CDK_DEFAULT_REGION` values. Do the same for an offline synth, or use your own account locally.

## Critical rules

1. **No `any`.** Full strict TypeScript. Run `bun run lint` and `bun run typecheck` on the whole codebase, and both must pass before every commit. See [Conventions and Quality Gates](operations/conventions-and-quality-gates.md).
2. **No `console.*` in server code.** Use `createLogger` from `@/lib/logger`. ESLint enforces `no-console` as an error. Server actions and `app/api` routes also get custom `logging/*` rules: a request ID, a timer, a logger and no generic error messages. Client components and hooks may use `console.error` only. Never import `@/lib/logger` in client code. See [Logging and Error Handling](concepts/logging-and-error-handling.md).
3. **Files `001`-`005` are immutable.** They are the initial setup files that the db-init Lambda runs only on an empty database. Add new migrations as `006+` SQL files under `infra/database/schema/`, and register each one in the `MIGRATION_FILES` array in `infra/database/lambda/index.ts`. That array currently holds `006`-`010`. The Lambda runs each registered file once and records it in a migration-tracking table, so an unregistered file never runs. See [Database Schema and Migrations](operations/database-schema-and-migrations.md).
4. **PRs target `main`; `dev` is stale and is not a PR target.** `CLAUDE.md` says `dev` was last committed on 2025-09-26. `ci.yml` still lists `dev` as a `pull_request` trigger branch, but that does not make `dev` a PR target. See [CI/CD and Git Flow](operations/ci-cd.md).
5. **Always use parameterized queries** through `executeSQL` and the RDS Data API. Wrap `sanitizeForLogging()` around PII in logs, and keep secrets in Secrets Manager. Access control is enforced separately from authentication (see below).
6. **Add tests for new behavior** and run them. See [Testing Strategy](testing/testing-strategy.md).

## How the app is shaped

- `app/` holds pages and API routes. `(public)` and `(protected)` are route groups. The API routes and their auth patterns are described in [API Route Handlers](architecture/api-routes.md).
- `actions/` (mainly `actions/db/`) holds server actions that return `ActionState<T>`.
- `lib/` holds adapters: session, database, S3, logger, errors, settings.
- `components/` holds UI. `infra/` holds the CDK app and the database-init Lambda.
- `middleware.ts` is the real authentication gate. It redirects any non-public path without a session user to `/api/auth/signin`. A new public route must be added to its `PUBLIC_PATHS` list. Putting a page under `(public)` is not enough. Page-level and action-level authorization (`hasToolAccess`) is a separate check.

## Task routing

| I want to... | Read |
| --- | --- |
| Understand the whole system | [System Overview](architecture/system-overview.md) |
| Change sign-in, tokens, middleware public paths or sign-out | [Authentication and Sessions](architecture/authentication-and-sessions.md), [Sign-in and Sign-out Flow](workflows/sign-in-and-sign-out.md) |
| Gate a page, action or route by role or tool | [Authorization: Roles and Tools](architecture/authorization-roles-and-tools.md) |
| Add or change a server action | [Server Actions and ActionState](concepts/server-actions-and-action-state.md), [Logging and Error Handling](concepts/logging-and-error-handling.md) |
| Build a whole feature end to end | [Adding a Feature End to End](workflows/adding-a-feature.md) |
| Add a database migration or table | [Database Schema and Migrations](operations/database-schema-and-migrations.md), then [Data Layer](architecture/data-layer.md) |
| Write SQL or use Drizzle, or understand snake_case to camelCase mapping | [Data Layer](architecture/data-layer.md) |
| Add a page, layout or component | [Frontend and Routing](architecture/frontend-and-routing.md) |
| Add or change an API route handler under `app/api` | [API Route Handlers](architecture/api-routes.md) |
| Add or reorder sidebar items, or dynamic `/page/[pageId]` pages | [Dynamic Navigation System](domains/navigation-system.md) |
| Work on students, schools, programs or interventions | [Students, Programs and Interventions](domains/students-programs-interventions.md) |
| Add or change an upload, or document text extraction | [Intervention Document Upload Flow](workflows/intervention-document-upload.md), [S3 Storage and Document Processing](integrations/s3-and-document-processing.md) |
| Manage users, roles, tools or settings in the admin UI | [Admin Console](domains/admin-console.md), [Settings and Configuration](concepts/settings-and-configuration.md) |
| Change or deploy AWS infrastructure | [Infrastructure (AWS CDK)](architecture/infrastructure-cdk.md), [Deployment and Environments](operations/deployment-and-environments.md) |
| Fix or write tests | [Testing Strategy](testing/testing-strategy.md) |
| Fix a failing lint or typecheck run | [Conventions and Quality Gates](operations/conventions-and-quality-gates.md) |
| Fix CI, branch policy or Dependabot | [CI/CD and Git Flow](operations/ci-cd.md) |
| Touch the GitHub issue action or AI review workflows | [GitHub Integrations and AI Workflows](integrations/github-issue-and-ai-workflows.md) |

## Conventions at a glance

- Use kebab-case file and folder names, the `@/` import alias and `import type` for types. Prefer interfaces. Export shared types from `types/index.ts`.
- Business logic belongs in server actions, not in components. Infrastructure is reached only through `lib/` adapters.
- Document each new environment variable where contributors set up `.env.local`, since no `.env.example` is tracked. Use the `NEXT_PUBLIC_` prefix only for values the browser needs.
- Database columns are snake_case, and the app uses camelCase. The adapter maps field names, so do not rename fields by hand.
