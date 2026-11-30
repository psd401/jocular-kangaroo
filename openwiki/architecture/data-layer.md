---
type: architecture
title: Data Layer
description: How the app talks to Aurora PostgreSQL through the AWS RDS Data API. Covers the hand-written executeSQL adapter, the newer Drizzle client and schema, snake_case to camelCase mapping, column allow-lists, database env config, and the current dual-access state during the Drizzle migration.
tags: [database, rds-data-api, drizzle, data-access, architecture, security]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:11:49.873Z
sources:
  - id: openwiki-source-05472e17244d1211466582cd
    resource: repo://__tests__/field-mapper.test.ts
  - id: openwiki-source-51e5b9ce32fa315f227379af
    resource: repo://actions/db/jobs-actions.ts
  - id: openwiki-source-5ba0fc15c2105203e8417cf0
    resource: repo://app/api/admin/users/route.ts
  - id: openwiki-source-1678ab35cb12515d351ef8c1
    resource: repo://app/api/db/test-connection/route.ts
  - id: openwiki-source-ce0bf4df3c3d53b82422bac1
    resource: repo://docs/PRD-drizzle-migration.md
  - id: openwiki-source-0ec504d4b2bc48a669486a67
    resource: repo://drizzle.config.ts
  - id: openwiki-source-cf7913a70aae40c94c6a11ba
    resource: repo://lib/auth/tool-helpers.ts
  - id: openwiki-source-187f1168847e69c6205624bd
    resource: repo://lib/db/column-validation.ts
  - id: openwiki-source-634ab3028e7034b380a8cdde
    resource: repo://lib/db/data-api-adapter.ts
  - id: openwiki-source-7b0442ccd9c611c800a20e5b
    resource: repo://lib/db/drizzle-client.ts
  - id: openwiki-source-181900f7b01200012424ef27
    resource: repo://lib/db/field-mapper.ts
  - id: openwiki-source-0edddd6d176845a270c9d342
    resource: repo://lib/db/queries/index.ts
  - id: openwiki-source-c477884f980cd47ee5222c18
    resource: repo://lib/env-validation.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-4ece1f2832367b3b044ad7cb
    resource: repo://scripts/test-drizzle-connection.ts
  - id: openwiki-source-5b84bd23166999666c4b830d
    resource: repo://src/db/schema.ts
  - id: openwiki-source-bb3c172aca8f4babb4f07231
    resource: repo://types/db-types.ts
  - id: openwiki-source-9e0ce8d25299f7cc13e7f702
    resource: repo://types/schema-types.ts
  - id: openwiki-source-332d01f75f1145e9c6107e5e
    resource: repo://utils/roles.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:11:49.873Z" }
---

# Data Layer

All persistent data lives in Aurora PostgreSQL and is reached **only through the AWS RDS Data API** (HTTPS calls signed with AWS credentials, with no TCP connection pool). Two access paths exist side by side while a migration to Drizzle ORM is underway:

| Path | Entry point | Status |
| --- | --- | --- |
| Raw SQL adapter | `lib/db/data-api-adapter.ts` (`executeSQL`, `executeTransaction`, domain helpers) | Used by nearly all server actions, API routes and auth/role helpers |
| Drizzle ORM | `lib/db/drizzle-client.ts` (`getDb`, `db`) with `src/db/schema.ts` | Wired up and connection-tested, but not yet used for application queries |

Related pages: [Server Actions and ActionState](../concepts/server-actions-and-action-state.md) (the main consumers), [Database Schema and Migrations](../operations/database-schema-and-migrations.md) (DDL and migration operations), and [Testing Strategy](../testing/testing-strategy.md).

## Raw adapter: `lib/db/data-api-adapter.ts`

### Client and configuration
- `getRDSClient()` lazily creates a single `RDSDataClient`. Credentials come from `fromNodeProviderChain()`, and `maxAttempts` is 3. The region is taken from `AWS_REGION`, then `AWS_DEFAULT_REGION`, then `NEXT_PUBLIC_AWS_REGION`, then falls back to `us-east-1`.
- `getDataApiConfig()` runs on every `executeSQL` attempt. It requires `RDS_RESOURCE_ARN` and `RDS_SECRET_ARN` and some region variable. It throws an error that lists the missing names, and logs which `AWS`/`RDS` env var names exist. `RDS_DATABASE_NAME` is passed through but not checked here. The adapter's own `getDataApiConfig` treats it as optional; the app-level validation in `lib/env-validation.ts` marks it required.
- `validateDataAPIConnection()` checks config, creates the client, and runs `SELECT 1 as test`. It returns a `{ success, message, ... }` result instead of throwing. `app/api/health/route.ts` uses it.

### Executing statements
`executeSQL<T>(sql, parameters = [])` sends an `ExecuteStatementCommand` with `includeResultMetadata: true`. Then it:

1. Reads `columnMetadata` for column names.
2. Unwraps each `Field` in this order: `isNull`, `stringValue`, `longValue`, `doubleValue`, `booleanValue`, `blobValue`, `arrayValue`. A field that matches none of these becomes `null`.
3. Runs every column name through `snakeToCamel`, so callers get camelCase row objects (`FormattedRow`) and cast them to a caller-supplied type `T`.

Retry behaviour: up to 3 attempts. Only `InternalServerErrorException`, `ServiceUnavailableException`, `ThrottlingException`, or HTTP 500/503 are retried. The delay is exponential (1s, 2s, 4s, capped at 5s). Any other error is rethrown immediately. SQL text is deliberately not logged ("SQL execution logging removed for security"). Retry-delay debug lines are suppressed when `SQL_LOGGING=false`.

Values have no type inference from the database. Callers must remember that numeric aggregates such as `COUNT(*)` can arrive as `longValue` numbers (helpers wrap them in `Number(...)`), and that timestamps arrive as strings even though `types/db-types.ts` declares `Date`.

### Parameters: parameterized queries only
Every query value is passed as a Data API `SqlParameter` bound to a **named placeholder** in the SQL text (`:id`, `:cognitoSub`, `:roleName`). Values are never concatenated into SQL. There are no `$1`-style positional placeholders in this adapter. Two conventions appear:

- **Hand-named placeholders**: `:userId`, `:status::job_status`. A trailing `::type` cast is used for Postgres enums such as `navigation_type` and `job_status`.
- **Index-generated placeholders** for dynamic updates: `:param0`, `:param1`, … built in a loop (`updateUser`, `updateNavigationItem`). Column names in these dynamic `SET` clauses come from `Object.keys` converted with a local `toSnakeCase`, and are **not** checked against an allow-list (see below).

`createParameter(name, value)` maps JS values to Data API fields: `null` or `undefined` becomes `{ isNull: true }`, boolean becomes `booleanValue`, number becomes `longValue`, `Uint8Array` becomes `blobValue`, and anything else becomes `stringValue(String(value))`. Because every number is sent as `longValue`, fractional numbers need explicit handling by callers. Many actions (for example `actions/db/jobs-actions.ts`) skip the helper and build `{ name, value: { longValue } }` literals by hand.

### Transactions
`executeTransaction(statements)` calls `BeginTransaction`, loops over `executeSQL` for each statement, then `CommitTransaction`. On any error it calls `RollbackTransaction` and rethrows. `updateUserRole` uses it to delete and re-insert `user_roles`.

**Caveat:** `executeSQL` does not accept or forward a `transactionId`. The statements issued inside `executeTransaction` are therefore sent as independent auto-committed statements, and the begin/commit/rollback calls wrap an empty Data API transaction. Do not rely on atomicity from this helper until a `transactionId` is threaded through `ExecuteStatementCommand`. The Drizzle migration PRD lists "all transactions use Drizzle's transaction API" as a P1 goal.

### Domain helpers
The adapter also bundles hand-written SQL for navigation items (`getNavigationItems`, `create/update/deleteNavigationItem`), users (`getUsers`, `createUser` with `ON CONFLICT (cognito_sub) DO UPDATE`, `updateUser`, `deleteUser`, `getUserByCognitoSub`), roles and tool access (`getRoles`, `createRole`, `updateRole`, `deleteRole`, `assignToolToRole`, `getUserRolesByCognitoSub`, `hasToolAccess`, `getUserTools`, `checkUserRole*`). `updateRole` and `deleteRole` add `is_system = false` to the `WHERE` clause, so system roles cannot be modified or deleted through them. `assignToolToRole` does a check-then-insert instead of relying on a constraint.

Authorization-sensitive code (`utils/roles.ts`, `lib/auth/tool-helpers.ts`, `app/api/user/groups/route.ts`) calls these helpers, so changes here affect access control.

## snake_case to camelCase mapping
`lib/db/field-mapper.ts` provides `snakeToCamel`, `camelToSnake`, a shallow key transformer `transformSnakeToCamel` (it maps over arrays but does not recurse into nested objects), and a static `fieldMap` constant listing common column renames. In practice only `snakeToCamel` is used at runtime (inside `formatDataApiResponse`). `transformSnakeToCamel` and `fieldMap` have no callers outside the file. `__tests__/field-mapper.test.ts` covers the two string converters, including single words and empty strings.

Consequences for SQL authors:
- Alias columns in snake_case, or let the mapper convert them. For example `prompt_chain_tool_id as assistant_architect_id` in `getTools` surfaces as `assistantArchitectId`.
- Conversion is purely textual (`_x` becomes `X`). Names containing digits after an underscore (such as `col_1`) are not converted.
- The adapter and column-validation module each define their own `toSnakeCase`, and `camelToSnake` in the mapper is a third copy of the same logic.

## Column validation: `lib/db/column-validation.ts`
This module is an allow-list defence against SQL injection through dynamic column names. `ALLOWED_UPDATE_COLUMNS` maps table names (`users`, `navigation_items`, `ai_models`, `roles`, `assistant_architects`, `tools`, `jobs`, `settings`, `conversations`, `messages`) to updatable snake_case columns. `validateColumns` silently **filters out** unlisted columns (warning in `NODE_ENV=development` only) and throws only if the table has no configuration. `sanitizeUpdateData(table, data)` converts camelCase keys to snake_case and returns only the allowed pairs.

Current state: nothing in the repository imports this module. The dynamic `UPDATE` builders in the adapter (`updateUser`, `updateNavigationItem`) build column names from caller-supplied object keys with no allow-list. Callers must therefore pass trusted, typed keys. When adding or changing dynamic updates, route data through `sanitizeUpdateData` first. Values stay parameterized either way.

## Drizzle client and schema

### `lib/db/drizzle-client.ts`
- Uses `drizzle-orm/aws-data-api/pg` over its own lazily built `RDSDataClient`, configured like the adapter's client. It is a second client instance, and the two paths share no connection state.
- `getDataApiConfig()` is stricter than the adapter's. It requires `RDS_RESOURCE_ARN`, `RDS_SECRET_ARN`, `RDS_DATABASE_NAME`, and a region. It also validates both ARNs against `^arn:aws:[a-z0-9-]+:[a-z0-9-]*:[0-9]{12}:.+$`, and reports missing and invalid variables separately.
- `getDb()` memoizes the Drizzle instance (query logging when `DRIZZLE_LOG_LEVEL === 'debug'`). `db` is a `Proxy` that calls `getDb()` on first property access, so importing the module never touches the network or throws on missing env at import time (important for Next.js builds). The Drizzle instance is created **without** passing `schema`, so relational `db.query.*` is not available. Use the core query builder.
- `testDrizzleConnection()` runs `SELECT 1 as test, NOW() as timestamp` via the `sql` template and returns `{ success, message, ... }`. It backs `GET /api/db/test-connection`, which requires an authenticated session (401 otherwise) and returns 500 on failure. `scripts/test-drizzle-connection.ts` also calls it.

Drizzle's `sql` template and query builder emit parameterized statements through the Data API driver, so the "parameters only" rule carries over.

### `src/db/schema.ts` and `drizzle.config.ts`
`src/db/schema.ts` is currently a **placeholder**: it defines only `navigationTypeEnum` (`page`, `tool`, `link`) and a `users` table, with a comment that it will be replaced by introspection (`bun run db:pull`). It does not yet reflect the roughly 20 tables the adapter queries, so Drizzle cannot yet replace the adapter.

`drizzle.config.ts` loads `.env.local`, targets dialect `postgresql` with `driver: "aws-data-api"`, reads schema from `./src/db/schema.ts`, writes output to `./drizzle`, and stores migration history in `public.drizzle_migrations`. It sets `strict` and `verbose`. `package.json` exposes `db:generate`, `db:migrate`, `db:push`, `db:pull`, `db:studio`, and `db:check` as `drizzle-kit` wrappers. See [Database Schema and Migrations](../operations/database-schema-and-migrations.md) for how deployed schema changes are applied.

## Types
`types/db-types.ts` hand-writes `Select*`/`Insert*` shapes (`SelectUser`, `SelectJob`, `SelectNavigationItem`, and others). `types/schema-types.ts` re-exports them and adds `Role` (`'student' | 'staff' | 'administrator'`) and `InsertUser`. These are manual contracts and are not derived from the Drizzle schema. The adapter's generics (`executeSQL<SelectJob>`) are unchecked casts, so a SQL column rename will not produce a compile error.

## Migration state (dual access)
`docs/PRD-drizzle-migration.md` describes the target: every `executeSQL` call replaced by Drizzle's query builder, type-safe schema, relations, Drizzle transactions, and Drizzle Kit migrations, while keeping the Data API as the transport and keeping parameterized queries. It plans a phased rollout (setup, schema, core migration, infrastructure, testing) and names `lib/db/data-api-adapter.ts` as the primary target and `field-mapper.ts` as possibly obsolete afterward.

What the code shows today:
- Application code (`actions/db/*`, `app/api/**`, `app/(protected)/**`, `utils/roles.ts`, `lib/auth/tool-helpers.ts`) imports from `@/lib/db/data-api-adapter`.
- `lib/db/drizzle-client.ts` is imported only by the test-connection route and the connection script.
- `lib/db/data-api-client.ts` is a third, older thin wrapper (`executeStatement`) that reads the same `RDS_*` variables. The PRD says to replace it with the Drizzle client.
- `lib/db/queries/index.ts` is an intentionally empty placeholder ("document queries were removed").

```mermaid
flowchart TD
  A["Actions, API routes, auth helpers"] --> B["data-api-adapter executeSQL"]
  A -.-> C["drizzle-client db (not yet used for app queries)"]
  B --> D["RDSDataClient"]
  C --> D
  D --> E["RDS Data API"]
  E --> F["Aurora PostgreSQL"]
```

Dual-access state: solid arrows show the live path, and the dashed arrow shows the planned one.

## Configuration summary
| Variable | Used by | Notes |
| --- | --- | --- |
| `RDS_RESOURCE_ARN` | adapter, Drizzle client, `drizzle.config.ts` | Aurora cluster ARN. Drizzle also validates the ARN format. |
| `RDS_SECRET_ARN` | same | Secrets Manager secret ARN. |
| `RDS_DATABASE_NAME` | same | Required by Drizzle and by `lib/env-validation.ts`. |
| `AWS_REGION`, `AWS_DEFAULT_REGION`, `NEXT_PUBLIC_AWS_REGION` | both clients | Checked in this order. Amplify supplies the first two at runtime. The clients fall back to `us-east-1`, but config validation requires one of them to be set. |
| `SQL_LOGGING` | adapter | `false` silences retry debug logs. |
| `DRIZZLE_LOG_LEVEL` | Drizzle client | `debug` enables Drizzle query logging. |

Credentials are never configured explicitly. The Node provider chain resolves environment keys, ECS container credentials (Amplify compute), instance metadata, or shared files.

## Extension guidance
- New query: write it in the adapter or an action with named `:param` placeholders and `SqlParameter` values. Add `::enum_type` casts for enum columns.
- New dynamic update: validate keys through `sanitizeUpdateData` and add the table to `ALLOWED_UPDATE_COLUMNS`.
- Migrating a table to Drizzle: introspect with `db:pull`, replace the placeholder schema, then switch callers from `executeSQL` to `db`. Note the Drizzle path returns the driver's native shapes, so the snake_case to camelCase mapping happens through the schema's column aliases rather than `snakeToCamel`.
- Test coverage is thin: only the string converters in `field-mapper` are unit tested. The adapter, retry logic, and transaction helper have no tests in `__tests__/`.
