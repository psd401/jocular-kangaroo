---
type: operations guide
title: Conventions and Quality Gates
description: The repository's enforced coding rules (strict TypeScript, no `any`, no `console.*`, custom logging ESLint plugin), the lint, typecheck and test gates required before commit and in CI, security practices (parameterized Data API queries, PII redaction, secrets), naming conventions, and known pitfalls and doc drift.
tags: [conventions, eslint, typescript, quality-gates, security, contributing, bun]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-07T08:10:40.919Z
sources:
  - id: openwiki-source-1e075575622e1a77a3dc46e6
    resource: repo://.github/pull_request_template.md
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-2ec11422580d5c42b11b6396
    resource: repo://.github/workflows/security-scan.yml
  - id: openwiki-source-f1b1f400cd530c11899cffa3
    resource: repo://auth.ts
  - id: openwiki-source-a2371d6362e5db4bc834ad03
    resource: repo://CLAUDE.md
  - id: openwiki-source-f317ee207e1653d2033c81a4
    resource: repo://CONTRIBUTING.md
  - id: openwiki-source-4045caed1696dae2de6a99f3
    resource: repo://docs/TYPESCRIPT_GUIDELINES.md
  - id: openwiki-source-5358ae6c48eb9914cde06ffc
    resource: repo://eslint-plugin-logging/index.js
  - id: openwiki-source-2fda883e9b76745f69f487f7
    resource: repo://eslint.config.mjs
  - id: openwiki-source-1df17e93819caeccc77ddeaf
    resource: repo://infra/database/lambda/index.ts
  - id: openwiki-source-634ab3028e7034b380a8cdde
    resource: repo://lib/db/data-api-adapter.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-98d5ddb014a0fd4d678f6f2a
    resource: repo://tsconfig.json
  - id: openwiki-source-bf999e1f430997cfbf63be9b
    resource: repo://types/errors.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-07T08:10:40.919Z" }
---

# Conventions and Quality Gates

This page collects the rules contributors must follow and the automated gates that enforce them. The rules come from `CLAUDE.md`, `CONTRIBUTING.md` and `docs/TYPESCRIPT_GUIDELINES.md`. The gates are in `package.json`, `tsconfig.json`, `eslint.config.mjs`, the local `eslint-plugin-logging/` plugin and `.github/workflows/`. Where the prose docs and the code disagree, the code is authoritative. See [Known drift and pitfalls](#known-drift-and-pitfalls).

Related pages: [Logging and Error Handling](../concepts/logging-and-error-handling.md) (the logger and the lint rules in depth), [CI/CD](./ci-cd.md) (the workflows), [Testing Strategy](../testing/testing-strategy.md) (Jest setup).

## The gates at a glance

| Gate | Command | What it checks |
|---|---|---|
| Lint | `bun run lint` (`next lint`) | ESLint 9 flat config: `next/core-web-vitals`, `next/typescript`, plus the custom `logging` plugin. |
| Typecheck | `bun run typecheck` (`tsc --noEmit`) | `strict: true` over the whole repo. |
| Tests | `bun run test` (`jest`) | Jest via `next/jest` in a `jsdom` environment. |
| Build | `bun run build` | `next build`. CI does not run it (see below). |

`CLAUDE.md` and `CONTRIBUTING.md` require lint and typecheck to pass with zero errors on the **entire codebase** before any commit, and `CONTRIBUTING.md` adds `bun run test`. They also ask contributors to update `CLAUDE.md` and the relevant docs when architecture or APIs change.

CI repeats the same three gates. `.github/workflows/ci.yml` runs on pull requests to `main` and `dev`, with no push trigger. Its `test` job runs `bun install --frozen-lockfile`, then `bun run lint`, `bun run typecheck` and `bun run test`. A second job, `cdk-validate`, builds and synthesizes the CDK app in `infra/`. A separate `psd-ci.yml` calls an organization reusable workflow with `build-command: ""`, so `next build` is skipped. `security-scan.yml` also calls an org reusable workflow, on pull requests, on pushes to `main` and on a weekly schedule. PRs must pass CI and get at least one reviewer approval, and `.github/pull_request_template.md` carries the checklist. Pull requests target `main`. `CLAUDE.md` marks `dev` as stale and not a PR target, but `ci.yml` still lists `dev` as a trigger branch.

```mermaid
flowchart LR
  Dev[Local change] --> L[bun run lint]
  L --> T[bun run typecheck]
  T --> J[bun run test]
  J --> PR[PR to main]
  PR --> CI["CI: lint + typecheck + jest, CDK synth"]
  PR --> SEC[Security scan]
  CI --> R[Review and merge]
  SEC --> R
```

## Tooling conventions

- **Package manager is bun.** Use `bun install`, and commit `bun.lock`. Don't use npm, yarn or pnpm, and don't commit `package-lock.json`, `yarn.lock` or `pnpm-lock.yaml`. CI uses `--frozen-lockfile`. The one exception is `infra/database/lambda/`, which keeps npm and its own `package-lock.json` because CDK bundles it with npm in the Lambda bundling image.
- **TypeScript is strict.** `tsconfig.json` sets `strict`, `noEmit` and `isolatedModules`, with the `next` plugin. Path aliases `@/*` and `~/*` map to the repo root. `infra` and `amplify` are excluded from the app typecheck, so `infra/` has its own build (`cd infra && bun run build`).
- **Imports.** Use the `@` alias, `import type { ... }` for type-only imports, and `@/types` for shared types. DB types come from `@/db/schema` per `CONTRIBUTING.md`. The TypeScript guidelines point to `@/types/schema-types` instead.
- **Environment variables.** Never expose secrets to the frontend. Use the `NEXT_PUBLIC_` prefix only for values the browser needs. Keep secrets in `.env.local`, which is never committed, and update `.env.example` when variables change. SSR auth flows need `AMPLIFY_APP_ORIGIN`. Setting `DB_LOG_QUERIES=true` turns on Drizzle query logging in dev.

## TypeScript and the no-`any` policy

Policy: no `any` anywhere, with full type coverage under strict mode. Enforcement:

- `eslint.config.mjs` extends `next/typescript`, which turns on `@typescript-eslint/no-explicit-any`, `no-unused-vars` and `no-empty-object-type` as errors, as `docs/TYPESCRIPT_GUIDELINES.md` states. The PR template also asks for justification of any `as any`.
- Patterns from the guidelines:
  - Use `unknown` plus narrowing instead of `any`.
  - In `catch` blocks, use the helpers in `types/errors.ts`: `isError`, `hasMessage` and `getErrorMessage`.
  - Use `Record<string, unknown>` for open-shaped objects.
  - Constrain generics with `unknown[]`.
  - Use React event types such as `React.MouseEvent<HTMLButtonElement>`.
  - Use `SqlParameter` from `@aws-sdk/client-rds-data` for query parameters.
  - Define interfaces for API responses (`types/api.ts` has `ApiResponse<T>`).
- Prefer interfaces over type aliases, and export shared types from `types/index.ts`.
- When the adapter's output doesn't match a target interface, `CONTRIBUTING.md` allows a double cast: `result as unknown as YourType[]`.

## Logging rules and their lint enforcement

The core rule is to never call `console.*` in production or shared code. Server code uses `@/lib/logger`. The details of the logger itself are on the [Logging and Error Handling](../concepts/logging-and-error-handling.md) page. The gate side works like this:

- `no-console` is `error` globally.
- For `actions/**` and `app/api/**`, the custom `logging/*` rules are errors:
  - `no-console-in-server`.
  - `require-request-id`.
  - `require-timer`.
  - `require-logger-in-server-actions`.
  - `no-generic-error-messages`.
  - `use-error-factories` is only a warning.
- `components/**` and `lib/hooks/**` may call `console.error` only, for actionable development errors. Never import `@/lib/logger` in client components or hooks, because that breaks the build.
- `lib/env-validation.ts` and `middleware.ts` have `no-console` turned off for Edge Runtime compatibility.

In practice every server action needs this skeleton: `generateRequestId()`, `startTimer()` (called as `timer({ status })` on both success and error paths), `createLogger({ requestId, action })`, a `try/catch` that ends in `handleError(...)`, and a session check. The full template is in `CLAUDE.md` and is detailed in [Server Actions and ActionState](../concepts/server-actions-and-action-state.md). Error messages must be specific, so literals such as `"error"`, `"failed"` or `"DB error"` in a `message` property or a `handleError` call are rejected. Don't log routine permission checks or queries.

## Security practices

- **Parameterized queries only.** Pass values through the RDS Data API parameter list (`stringValue`, `longValue`, `booleanValue`, `doubleValue`, `isNull`), for example `executeSQL("... WHERE id = :id", [{ name: "id", value: { longValue: id } }])`. Never interpolate user input into SQL. The database is reached only via `executeSQL` and `executeTransaction` in `lib/db/data-api-adapter.ts`, never over a direct connection.
- **PII and secrets in logs.** Wrap user-supplied or personal data with `sanitizeForLogging()` before logging. The logger also redacts by pattern, but that is a backstop, not a guarantee. Per the contributor guide, don't log passwords, tokens or full emails.
- **Secrets.** Store them in AWS Secrets Manager (infrastructure) or `.env.local` (development). Never hardcode them or expose them through `NEXT_PUBLIC_`.
- **Auth.** Routes under `/(protected)` require authentication. NextAuth is configured with `session: { strategy: "jwt" }`. Check permissions with `hasToolAccess("tool-name")`, and check `getServerSession()` at the start of each action.
- **Infrastructure (CDK).** Use least-privilege security groups and IAM, encryption at rest, SSL-enforced S3 with TLS 1.2 minimum, and no `0.0.0.0/0` unless unavoidable.
- **Automation.** `security-scan.yml` runs the org security scan, and `dependabot.yml` plus `dependabot-auto-merge.yml` keep dependencies current.

## Database and migration rules

- Migration files `001`–`005` in `infra/database/schema/` are immutable. The database-init Lambda (`infra/database/lambda/index.ts`) treats them as `INITIAL_SETUP_FILES`, which run only on an empty database.
- New schema changes go in a new numbered file (`006` and up) that is appended to the `MIGRATION_FILES` array in that Lambda, or it will never run. Migrations must be additive. At present `006`–`010` are registered.
- Verify the live schema with the Postgres MCP tools (`get_table_schema`, `run_query`) rather than trusting app code.
- Column names are snake_case in the database. `formatDataApiResponse` in the adapter already converts result keys to camelCase.
- Use `executeTransaction()` for writes that span multiple tables.

## Naming and structure

- Files and folders use **kebab-case**. Server actions live in `/actions` in `*.actions.ts` files, shared components in `/components`, and one-off route components in a route-local `/_components`.
- Business logic lives in `/actions`, not in UI components. Infrastructure and external services are reached only through adapters in `/lib`. Prefer server components and server actions.
- Every server action returns `ActionState<T>`. Use `AppError` with error levels (USER, SYSTEM, EXTERNAL) for structured errors.
- Performance guidance: import icons from specific paths instead of whole libraries, and use `next/image` with explicit dimensions or `fill`.
- Configure Amplify with `ssr: true`, and import server-side APIs from the `/server` sub-paths.

## Known drift and pitfalls

- **`ErrorFactories` does not exist.** `CLAUDE.md`, `CONTRIBUTING.md` and the `use-error-factories` rule message all point to `ErrorFactories` in `@/lib/error-utils`, but no module in `lib/` exports it. Use `createError` and `handleError` from `lib/error-utils.ts`. That is why the rule is only a warning.
- **Logger import styles differ.** `CLAUDE.md` and the lint plugin use the named `createLogger`. `CONTRIBUTING.md` shows the default `logger` import. Server actions must satisfy the plugin, so they need `createLogger`, `generateRequestId` and `startTimer`.
- **Manual `snakeToCamel`.** The `CLAUDE.md` example maps results through `snakeToCamel`, but `executeSQL` already returns camelCase keys. `CONTRIBUTING.md` says never to transform manually. Don't double-convert.
- **`executeTransaction` and the transaction id.** The helper begins a transaction and runs each statement through `executeSQL`, but that function doesn't receive the `transactionId`. Don't assume a rollback undoes earlier statements without checking the adapter.
- **Stale ESLint header comment.** `eslint.config.mjs` names rules such as `require-error-handling-in-async` that the plugin doesn't define. The effective rules are the ones configured in the file.
- **Lint scope caveat.** The `logging` rules match filenames by substring such as `/actions/` and `/app/api/`. A server action elsewhere isn't covered unless its name contains `.actions.`. The infra Lambda in `infra/database/lambda/` uses `console.log` and `any`, but `infra` is outside the app typecheck.
- **Wrong target branch.** PRs should target `main`. `CLAUDE.md` says the `dev` branch is stale (last commit 2025-09-26) and is not a PR target, so don't open PRs against `dev`. `ci.yml` still lists `dev` as a trigger, so a PR against `dev` still runs CI; that does not make `dev` the right base.
- **Skipping gates.** Typecheck covers the whole repo, so a type error in unrelated code still blocks the commit. `next build` isn't a CI gate, so run it locally when changing build-sensitive code, such as imports of Node modules like `fs` in client code.
- **Dependency pins.** Installed versions in `package.json` (for example `next` 15.5.x and `next-auth` 5.0.0-beta.32) are newer than those quoted in `CLAUDE.md`. Trust `package.json`.
