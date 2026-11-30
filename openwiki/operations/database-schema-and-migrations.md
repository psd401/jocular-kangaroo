---
type: operations guide
title: Database Schema and Migrations
description: How the Aurora PostgreSQL schema is created and evolved. Covers the ordered SQL files 001-010, the db-init custom-resource Lambda that applies them, the rules for adding 011 and later, and why Drizzle's journal and config do not apply migrations.
tags: [database, migrations, schema, aurora, cdk, lambda, drizzle, operations]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:11:49.873Z
sources:
  - id: openwiki-source-0ec504d4b2bc48a669486a67
    resource: repo://drizzle.config.ts
  - id: openwiki-source-3a0a7bce5d28ded4e01431f0
    resource: repo://drizzle/meta/_journal.json
  - id: openwiki-source-645a4d7913fd03cc4404c954
    resource: repo://infra/database/lambda/db-init-handler.ts
  - id: openwiki-source-1df17e93819caeccc77ddeaf
    resource: repo://infra/database/lambda/index.ts
  - id: openwiki-source-2ab03355043091f3ab576bf3
    resource: repo://infra/database/README.md
  - id: openwiki-source-2cf30a3374a4fe75331cc19a
    resource: repo://infra/database/schema/001-enums.sql
  - id: openwiki-source-6cf39cf530479c6317b35a47
    resource: repo://infra/database/schema/006-intervention-tables.sql
  - id: openwiki-source-0172b45ab94b03c75118aa97
    resource: repo://infra/database/schema/009-intervention-tools.sql
  - id: openwiki-source-a7aeefa0cda5d77220a14cd4
    resource: repo://infra/database/schema/010-navigation-tool-link.sql
  - id: openwiki-source-64c01987a2506e27af756285
    resource: repo://infra/lib/database-stack.ts
  - id: openwiki-source-5b84bd23166999666c4b830d
    resource: repo://src/db/schema.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:11:49.873Z" }
---

# Database Schema and Migrations

The deployed database schema is owned by hand-written SQL files in `infra/database/schema/`. A CloudFormation custom-resource Lambda in the database stack applies them whenever the stack is deployed. Drizzle is configured in the repository but plays no part in applying schema. The application's access paths are described in [Data Layer](../architecture/data-layer.md), and the stack that hosts all of this in [Infrastructure (CDK)](../architecture/infrastructure-cdk.md).

## Components at a glance

| Piece | Location | Role |
| --- | --- | --- |
| Schema SQL | `infra/database/schema/001-…010-*.sql` | The only source of truth for deployed DDL and seed data |
| Init Lambda | `infra/database/lambda/index.ts` (handler `index.handler`) | Detects fresh versus existing databases, runs SQL files, and records migrations |
| Stack wiring | `infra/lib/database-stack.ts` | Bundles the Lambda and schema, then creates the Provider and `DbInit` custom resource |
| Drizzle config | `drizzle.config.ts`, `drizzle/meta/_journal.json`, `src/db/schema.ts` | Tooling scaffold for a future ORM migration. The journal currently has no entries |

## The SQL files

The files split into two lists, hard-coded as arrays in `infra/database/lambda/index.ts`.

**Initial setup (`INITIAL_SETUP_FILES`, run only on an empty database):**

| File | Contents |
| --- | --- |
| `001-enums.sql` | Drops (`DROP TYPE … CASCADE`) and recreates the original enums (`tool_status`, `job_status`, `execution_status`, `field_type`, `navigation_type`). It also defines the intervention-domain enums `grade_level`, `intervention_type`, `intervention_status` and `student_status` |
| `002-tables.sql` | Core tables: `users`, `roles`, `user_roles`, `tools`, `role_tools`, `navigation_items`, `documents`, `jobs`, `settings`, `migration_log` |
| `003-constraints.sql` | Foreign keys for those tables, added with `ALTER TABLE … ADD CONSTRAINT` |
| `004-indexes.sql` | Indexes for the core tables |
| `005-initial-data.sql` | Seeds the roles and system settings. Secret-valued settings such as `GITHUB_ISSUE_TOKEN` are inserted empty and marked `is_secret` |

**Additive migrations (`MIGRATION_FILES`, tracked individually):**

| File | Contents |
| --- | --- |
| `006-intervention-tables.sql` | K-12 intervention tables: `schools`, `students`, `intervention_programs`, `interventions`, `intervention_sessions`, `intervention_team`, `intervention_goals`, `intervention_attachments`, `student_guardians`, `communication_log` |
| `007-intervention-indexes.sql` | Indexes for those tables |
| `008-intervention-data.sql` | Seeds roles, ten intervention programs and sample schools |
| `009-intervention-tools.sql` | Inserts tool rows (`students`, `interventions`, `programs`, `reports`, `schools`, `calendar`, `settings`, `users`) and grants them to roles through `role_tools` |
| `010-navigation-tool-link.sql` | Adds `navigation_items.tool_identifier`, backfills it from `link`, and adds the Schools, Settings and Users navigation rows |

`jockular-kangaroo-schema.sql` sits in the same folder, but it is in neither list. Nothing loads it, so treat it as a reference snapshot, not as something deployed.

## How the Lambda applies them

The stack creates a `NODEJS_20_X` Lambda (5-minute timeout, 1024 MB). Its code is built with `npm install && npm run build`, and the `schema/` folder is copied into the bundle. Local bundling is tried first, with a Docker fallback. The Lambda is not placed in the VPC because it talks to the database only through the RDS Data API. It is granted `cluster.grantDataApiAccess` and read access to the DB secret. `cr.Provider` wraps it, and a `cdk.CustomResource` named `DbInit` passes `ClusterArn`, `SecretArn`, `DatabaseName` and `Environment`. The resource depends on the cluster. It also receives `Timestamp: new Date().toISOString()` and a hand-edited `ForceRun` string, so the properties change on every synth and the handler runs on every deploy, not only the first.

```mermaid
flowchart TD
  A["Deploy: DbInit custom resource"] --> B{"RequestType is Delete?"}
  B -- yes --> C["Return SUCCESS, no-op"]
  B -- no --> D{"users table missing?"}
  D -- yes --> E["Run 001-005 in order"]
  D -- no --> F["Skip initial files"]
  E --> G["Create migration_log if absent"]
  F --> G
  G --> H["For each file in MIGRATION_FILES"]
  H --> I{"migration_log has success=true?"}
  I -- yes --> J["Skip"]
  I -- no --> K["Run statements"]
  K --> L{"Error?"}
  L -- no --> M["Record success row"]
  L -- yes --> N["Record failure row, return FAILED"]
```

The diagram shows the `index.ts` handler's control flow on each stack deployment.

Key behaviours:

- **Fresh-versus-existing detection.** `checkIfDatabaseEmpty` looks in `information_schema.tables` for `public.users`. If the table is absent, or the check itself errors, the database is treated as empty and `001`-`005` run. An existing database never re-runs them.
- **Migrations always run.** `006`-`010` are processed on every invocation, including on a fresh database straight after `001`-`005`. For each file the Lambda asks `migration_log` whether a row exists with `success = true`. If one does, the file is skipped. Otherwise the file runs, and the Lambda records its duration and outcome.
- **Failure semantics.** A failing migration inserts a row with `success = false` and the error message. The handler then throws, and the custom resource reports `FAILED`, which fails the stack deployment. Because only `success = true` rows count, the next deploy retries the file.
- **Delete is a no-op.** Tearing down the resource never touches data.
- **Idempotency tolerance.** `executeFileStatements` swallows errors whose message contains "already exists" or "duplicate key" and carries on with the next statement. This is why plain `CREATE INDEX` in `007` and `INSERT` seeds are safe to re-run after a partial failure. It also means a typo that happens to produce such a message is silently skipped.
- **Statement splitting.** `splitSqlStatements` strips `--` and `/* */` comments, then splits on every `;`. Anything containing a semicolon inside the statement body is therefore unsupported. That covers `DO $$ … $$` blocks, function bodies and string literals with `;`. Each statement is sent separately via the Data API `ExecuteStatement`, so there is no per-file transaction. A file that fails midway leaves the earlier statements applied.
- **`migration_log` shape.** `002-tables.sql` creates the table without a unique constraint on `migration_name`. Records are plain inserts, and the table is created in `ensureMigrationTable` only if absent.

`infra/database/lambda/db-init-handler.ts` is an older, superseded draft. It is not the deployed handler (the stack uses `index.handler`). It marks initialization with a single `initial-schema` row and contains placeholder SQL helpers, so do not edit it expecting to change behaviour.

## Immutability rules

- **Never edit an existing numbered file once it has been deployed anywhere.** `001`-`005` are skipped on existing databases, and `006`-`010` are skipped once logged as successful, so edits would reach only brand-new databases. The result is environment drift.
- **Migrations must be additive and re-runnable.** Prefer `CREATE TABLE IF NOT EXISTS`, `ADD COLUMN IF NOT EXISTS`, `INSERT … ON CONFLICT DO NOTHING`, and idempotent `UPDATE`s, as `006`, `009` and `010` do. The file's own header marks the `MIGRATION_FILES` list as "additive only".
- **Do not put destructive statements in the migration list.** `001` drops enum types with `CASCADE`. That is acceptable only because it is gated to empty databases.
- **Do not hand-edit `migration_log`** to skip or force a migration unless you are deliberately repairing an environment.

## Adding migration 011 and later

1. Create `infra/database/schema/011-<descriptive-name>.sql` with additive, idempotent SQL that avoids semicolons inside statement bodies.
2. **Append the filename to the `MIGRATION_FILES` array in `infra/database/lambda/index.ts`.** The Lambda does not discover files by globbing. A file that is in the folder but not in the array is bundled and never executed.
3. Do not add it to `INITIAL_SETUP_FILES`. A fresh database already runs every entry in `MIGRATION_FILES` after the initial set, so new databases and old ones converge.
4. Keep numbering strictly increasing so the array order matches dependency order. Later files may rely on earlier enums, tables and seed rows, as `009` relies on the roles from `005` and `008`.
5. Deploy the database stack and check the `/aws/lambda/JocularKangaroo-<env>-DbInitLambda` log group for the `Running migration` and `completed successfully` lines. Check `migration_log` for a `success = true` row. Redeploy once to confirm the file is skipped.
6. Update application code that reads the new structure, including `lib/db` queries and, if relevant, `src/db/schema.ts`. See [Adding a Feature](../workflows/adding-a-feature.md).

`infra/database/README.md` is out of date. It lists only `001`-`005`, describes a future `migrations/` directory and says to edit the original files for new deployments. Follow the Lambda code and this page where they disagree.

## Drizzle config and journal

`drizzle.config.ts` loads `.env.local` and targets dialect `postgresql` with `driver: "aws-data-api"`, taking `RDS_DATABASE_NAME`, `RDS_RESOURCE_ARN` and `RDS_SECRET_ARN` as credentials. It reads the schema from `./src/db/schema.ts`, writes output to `./drizzle`, and names its history table `public.drizzle_migrations`. `package.json` exposes `db:generate`, `db:migrate`, `db:push`, `db:pull`, `db:studio` and `db:check` as `drizzle-kit` wrappers.

Currently this is scaffolding only:

- `drizzle/meta/_journal.json` holds an empty `entries` array, and there are no generated Drizzle SQL files. `drizzle-kit migrate` therefore has nothing to apply.
- `src/db/schema.ts` is a placeholder containing only the `users` table and a `navigation_type` enum. That enum's values (`page`, `tool`, `link`) differ from the deployed SQL enum (`link`, `section`, `page`), so do not treat the file as authoritative.
- The Lambda never reads the journal or `drizzle_migrations`. The two systems track state independently, in `drizzle_migrations` and `migration_log`.
- Running `db:push` against a deployed cluster would bypass the Lambda and `migration_log`, and it could conflict with the SQL-managed schema. Avoid it outside a disposable database.

If the project completes the planned Drizzle migration (`docs/PRD-drizzle-migration.md`), the journal and `drizzle_migrations` would need an explicit reconciliation with `migration_log` and the `001`-`010` baseline.

## Operational notes

- Deployments run the handler every time, so a broken migration blocks stack updates until fixed. Fix it by appending a corrective migration, or by correcting a file that has never succeeded anywhere.
- If a run times out (the limit is 5 minutes), raise the Lambda `timeout` in `database-stack.ts`.
- Permission errors usually mean the Data API grant or secret read is missing.
- For manual runs, `aws rds-data execute-statement` with the cluster ARN, secret ARN and database `jocularkangaroo` works, one statement at a time.
