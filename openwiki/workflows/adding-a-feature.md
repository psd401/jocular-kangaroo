---
type: workflow
title: Adding a Feature End to End
description: Step-by-step checklist for adding a new domain feature to this Next.js and Aurora app. It covers the SQL migration, shared types, server actions, tool and navigation registration, the protected page, tests, and the lint and typecheck gates. The students feature is the reference implementation.
tags: [workflow, how-to, migrations, server-actions, tools, navigation, protected-routes, testing]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-07T08:10:40.919Z
sources:
  - id: openwiki-source-13247b880207ec955861fc37
    resource: repo://__tests__/server-session.test.ts
  - id: openwiki-source-1f2dac74af5495e0ff2029d6
    resource: repo://actions/db/students-actions.ts
  - id: openwiki-source-9752705b2b49ade0cf269221
    resource: repo://app/(protected)/schools/page.tsx
  - id: openwiki-source-0744019acd531e853de31527
    resource: repo://app/(protected)/students/_components/student-form.tsx
  - id: openwiki-source-62a634c0a2d2fb845a2d7426
    resource: repo://app/(protected)/students/layout.tsx
  - id: openwiki-source-b2d8ea87ca4eaa468498620f
    resource: repo://app/(protected)/students/page.tsx
  - id: openwiki-source-55e1b3f2a71369219b8f901a
    resource: repo://app/api/navigation/route.ts
  - id: openwiki-source-a2371d6362e5db4bc834ad03
    resource: repo://CLAUDE.md
  - id: openwiki-source-1df17e93819caeccc77ddeaf
    resource: repo://infra/database/lambda/index.ts
  - id: openwiki-source-0172b45ab94b03c75118aa97
    resource: repo://infra/database/schema/009-intervention-tools.sql
  - id: openwiki-source-a7aeefa0cda5d77220a14cd4
    resource: repo://infra/database/schema/010-navigation-tool-link.sql
  - id: openwiki-source-64c01987a2506e27af756285
    resource: repo://infra/lib/database-stack.ts
  - id: openwiki-source-827e7e3d0b1e5569b0a4c3da
    resource: repo://jest.config.js
  - id: openwiki-source-9166d99273c429f447e8e564
    resource: repo://middleware.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
generated: { by: "openwiki/0.9.0", at: "2026-12-07T08:10:40.919Z" }
---

# Adding a Feature End to End

A "feature" here is a new domain area, such as the existing `students`, `interventions` or `programs`. It has its own tables, server actions, a tool identifier that roles can be granted, a sidebar entry and pages under `app/(protected)/`. This page is the ordered checklist. The students feature (`infra/database/schema/006-intervention-tables.sql`, `009-intervention-tools.sql`, `actions/db/students-actions.ts`, `app/(protected)/students/`) is the model to copy. It also shows where the codebase falls short of its own documented conventions, so those gaps are called out step by step.

```mermaid
flowchart TD
    A["1 Migration SQL file"] --> B["2 Register in MIGRATION_FILES"]
    B --> C["3 Types in types/"]
    C --> D["4 Server actions in actions/db/"]
    D --> E["5 Tool row and role grants"]
    E --> F["6 Navigation item"]
    F --> G["7 Protected pages and layout"]
    G --> H["8 Tests"]
    H --> I["9 lint, typecheck, test, PR to main"]
```

Caption: build from the data layer outward. Each step depends on the one above it, and the tool in step 5 is what ties actions, nav and pages together.

Related pages: [Authorization: Roles and Tools](../architecture/authorization-roles-and-tools.md), [Server Actions and ActionState](../concepts/server-actions-and-action-state.md), [Dynamic Navigation System](../domains/navigation-system.md), [Database Schema and Migrations](../operations/database-schema-and-migrations.md), [Testing Strategy](../testing/testing-strategy.md), [Conventions and Quality Gates](../operations/conventions-and-quality-gates.md).

## 1. Write the migration

Schema changes are additive SQL files in `infra/database/schema/`.

- Files `001`–`005` are immutable. They are the initial setup set and run only against an empty database. Create the next number up (currently `011-…`). `006`–`010` are the current migrations.
- Make every statement idempotent: `CREATE TABLE IF NOT EXISTS`, `ADD COLUMN IF NOT EXISTS`, and `INSERT … ON CONFLICT DO NOTHING`. `009-intervention-tools.sql` and `010-navigation-tool-link.sql` show the style.
- Use snake_case columns. Add `created_at`, `updated_at`, `created_by` and `updated_by` where the entity is user-edited. The students table is the template, and `created_by` and `updated_by` point at `users(id)`.
- Verify the live schema before coding against it. `CLAUDE.md` tells contributors to use the Postgres MCP tools (`get_table_schema`, `run_query`) rather than trusting app code.

The migration runner has behaviours that constrain how you write SQL:

- **Statements are split naively.** `splitSqlStatements` in `infra/database/lambda/index.ts` strips `--` and `/* */` comments, then splits on every `;`. A semicolon inside a string literal or a `$$` function body will break the statement. A `--` inside a string literal is also treated as a comment.
- **"already exists" and "duplicate key" errors are skipped per statement.** Any other error fails the migration.
- **Order and tracking.** After the initial-setup check, each name in `MIGRATION_FILES` runs only if `migration_log` has no row with `success = true` for it. Success or failure is recorded with the elapsed time. A failure throws, and the custom resource reports `FAILED`. Only a `success = true` row counts as done, so a failed file is attempted again on the next deploy. However, `migration_log.migration_name` is `UNIQUE` and the recorder always inserts a new row. A leftover failed row can therefore make the retry's record step fail too. Test the SQL against a scratch database first, and be ready to clean up that row by hand if a deploy fails.

## 2. Register the migration

A SQL file that is not listed never runs. Append the filename to the `MIGRATION_FILES` array in `infra/database/lambda/index.ts`. The array is the only registry. The CDK database stack copies the whole `infra/database/schema` directory into the Lambda bundle (`infra/lib/database-stack.ts`), so no other list needs changing.

The migration is applied when the database stack is deployed, not when you run the app locally. The documented flow is `cd infra && bun run cdk deploy JocularKangaroo-DatabaseStack-Dev` (or `--all`). Run `cdk diff` first. `infra/database/lambda/` is the one place that keeps npm and its own `package-lock.json`. See [Infrastructure (CDK)](../architecture/infrastructure-cdk.md).

## 3. Add types

- Put domain types in `types/` and export them from `types/index.ts`. That barrel re-exports `actions-types`, `schema-types`, `auth-types`, `intervention-types` and `db-types`. Import with `import type { … } from "@/types"` or the specific file, as `students-actions.ts` does with `@/types/intervention-types`.
- Prefer `interface` over `type` for object shapes, and use string-literal unions for enum-like columns (`GradeLevel`, `StudentStatus`).
- Define a `Create<Thing>Input` for form payloads and a `<Thing>WithDetails` for joined reads.
- `ActionState<T>` is the return type for every action. It comes from `@/types/actions-types`.
- There is a field-name mismatch to plan for. `executeSQL` returns camelCase keys, such as `row.firstName`. The existing `intervention-types.ts` interfaces use snake_case properties, such as `first_name`. `students-actions.ts` therefore maps each row by hand. Decide your property casing deliberately, and don't call `snakeToCamel` on results that are already camelCase.

## 4. Write server actions

Create `actions/db/<feature>-actions.ts` with `'use server'` at the top. Each exported function returns `Promise<ActionState<T>>` and follows this sequence, which is what `students-actions.ts` does:

1. **Authenticate.** Call `getCurrentUserAction()`. If `!isSuccess || !data`, return `{ isSuccess: false, message: 'Unauthorized' }`.
2. **Authorize mutations.** Call `hasToolAccess(currentUser.data.user.id, '<tool>')` from `@/lib/auth/tool-helpers`. Return a permission message on `false`. In the students file, reads require only a signed-in user and writes require the `students` tool. Decide whether your feature's reads should also be tool-gated. Sensitive data such as student records arguably should be.
3. **Validate.** Parse the input with a file-local Zod schema using `safeParse`, and return the first issue's message on failure. For updates, derive the schema with `.partial().extend({ id: z.number() })`.
4. **Query.** Use `executeSQL(sql, parameters)` from `@/lib/db/data-api-adapter` with typed Data API parameters (`stringValue`, `longValue`, `isNull`). Never interpolate user input into SQL. Dynamic filters are built by appending `AND …` clauses and parameters. Wrap multi-table writes in `executeTransaction()`.
5. **Revalidate.** After a successful mutation, call `revalidatePath('/<feature>')`. Detail and edit pages need their own path as well, as `updateStudentAction` does with `/students/${id}`.
6. **Return** `{ isSuccess: true, message, data }`, or a failure message from a `catch`. Never throw to the client.

Two things about the template are easy to miss:

- **Follow `CLAUDE.md`, not the older actions, for logging.** The documented skeleton uses `generateRequestId()`, `startTimer()`, `createLogger()` from `@/lib/logger`, plus `createSuccess` and `handleError` from `@/lib/error-utils`. The students actions skip all of that and only leave `// Error logged: …` comments, so errors in them are not logged by the action itself. The `logging/*` ESLint rules are errors for `actions/**`, so new code written in the old style can fail `bun run lint`. Never use `console.*` in server code.
- **`ErrorFactories` does not exist.** The template imports it, but `lib/error-utils.ts` has no such export. `handleError` also accepts only `context` and `includeErrorInResponse`, not `requestId` or `operation`. Copy the shape, not the imports and options, verbatim. See [Server Actions and ActionState](../concepts/server-actions-and-action-state.md).

Soft delete is the local convention for entities with dependants. `deleteStudentAction` refuses when active interventions exist and otherwise sets `status = 'inactive'`.

## 5. Register the tool and grant it to roles

A tool is a row in `tools` with a unique `identifier`. Roles reach it through `role_tools`. Put both in a migration so every environment gets the same grants. `009-intervention-tools.sql` is the pattern:

```sql
INSERT INTO tools (identifier, name, description, is_active) VALUES
('students', 'Student Management', 'Create, view, and manage student records', true)
ON CONFLICT (identifier) DO NOTHING;

INSERT INTO role_tools (role_id, tool_id)
SELECT r.id, t.id FROM roles r CROSS JOIN tools t
WHERE r.name = 'Teacher' AND t.identifier IN ('students')
ON CONFLICT DO NOTHING;
```

- The `identifier` string is what `hasToolAccess` checks, so it must match the action code exactly.
- Role names in the join are case-sensitive. The seeded admin role is `Administrator`.
- Grant the tool to `Administrator` explicitly. Nothing grants new tools to admins automatically. Migration `009` uses `CROSS JOIN` for that role only at the time it ran.
- Grants can also be changed at runtime through the admin roles UI. Permissions are not cached, so a change applies on the next request.
- `hasToolAccess` does not consult `tools.is_active`.

## 6. Add the navigation item

The sidebar is data. An item is a row in `navigation_items`, which you can seed in a migration (as `010-navigation-tool-link.sql` does) or create through the admin navigation manager.

- Set `tool_id` to the new tool's id. The `GET /api/navigation` filter keeps an item only when `tool_id` is null or the mapped identifier is among the user's tools.
- Migration `010` writes the `tool_identifier` column instead, and the filter ignores that column. An item with only `tool_identifier` set is shown to everyone. If you seed by SQL, set `tool_id` as well, for example with a subselect on `tools.identifier`.
- Use an icon name that exists in `components/navigation/icon-map.ts`. Unknown icons fall back to the home icon.
- Pick `link`, `section` or `page` for `type`. A `page` item is a hub at `/page/<slug>` that lists its active `link` children.
- Hiding a link is not authorization. Enforce access in the action (step 4) and, where the page itself is sensitive, in the page (step 7).

## 7. Build the protected page

Pages live under `app/(protected)/<feature>/`. The students route is the reference layout:

| File | Role |
|---|---|
| `layout.tsx` | Wraps children with `NavbarNested`, `pt-14`, and `lg:pl-[68px]` for the fixed sidebar. There is no shared `(protected)/layout.tsx`, so every feature supplies its own. |
| `page.tsx` | An async server component. It exports `dynamic = 'force-dynamic'`, loads data with `Promise.all([...Action()])`, and falls back to `[]` when `isSuccess` is false. |
| `new/page.tsx`, `[id]/page.tsx`, `[id]/edit/page.tsx` | Create, detail and edit routes. The detail page parses `params.id`, calls `notFound()` on a NaN id or a failed action. `params` is a Promise, so `await` it. |
| `_components/*.tsx` | Route-local client components, such as `StudentForm` and `StudentsTable`. |

Conventions that apply:

- **Authentication is automatic.** `middleware.ts` redirects any non-public path without a session user to `/api/auth/signin`. It does no role or tool check.
- **Tool gating is manual.** The students pages themselves have no tool check. Only the mutations do, so a user without the tool sees the page and then gets a permission message when they submit. For a gated page, follow `app/(protected)/schools/page.tsx`. It calls `getCurrentUserAction()` and then `hasToolAccess(user.id, 'schools')`, and it renders an inline "Access Denied" card. Use `requireRole(...)` from `@/lib/auth/role-helpers` for admin-only pages, which redirects.
- **Keep business logic out of components.** Client forms call the server actions directly. `StudentForm` uses `react-hook-form` with a Zod resolver and calls `createStudentAction` or `updateStudentAction`. It shows `result.message` in a `sonner` toast on failure and routes to the detail page on success. Its own Zod schema duplicates the one in the action, so change both together. The action's schema is the one that enforces the rule.
- **Client components never import `@/lib/logger`.** That breaks the build. Use `console.error` only for actionable development errors.
- Use `kebab-case` files, the `@/` alias, and shared UI from `@/components/ui`. Import icons from specific paths where practical.

If the feature calls external services or needs configuration, add settings through the existing settings store rather than new environment variables. Any new variable must be added to `.env.example`, and secrets must never use the `NEXT_PUBLIC_` prefix. See [Settings and Configuration](../concepts/settings-and-configuration.md).

## 8. Write tests

Jest runs through `next/jest` in a `jsdom` environment. `@/` maps to the repository root, and `lucide-react` and `nanoid` are mocked from `tests/mocks/`. Tests live in `__tests__/` (and next to components, such as `settings-client.test.tsx`).

- **No action tests exist today.** The existing suites cover `server-session`, `field-mapper`, `auth-config` and `middleware-auth`. A new feature should add its own.
- **Mock the boundaries.** `__tests__/server-session.test.ts` shows the style: `jest.mock("@/auth", …)` and `jest.mock("@/lib/logger", …)` before importing the module under test. For an action, mock `@/lib/db/data-api-adapter` (`executeSQL`), `./get-current-user-action` and `@/lib/auth/tool-helpers`.
- **Cases that matter:**
  - Unauthenticated callers.
  - A signed-in user without the tool.
  - The Zod validation failure message.
  - The happy path, including the `revalidatePath` call (mock `next/cache`).
  - A database error producing a failure `ActionState` rather than a throw.
  - Soft-delete or uniqueness guards.
- Add a middleware or route test only if you change `PUBLIC_PATHS` or add API routes.

`bun run test:watch` is available while iterating. CDK changes have their own test in `infra/test/infra.test.ts`.

## 9. Run the gates and open the PR

Before every commit, all three must pass for the whole repository:

```bash
bun run lint
bun run typecheck
bun run test
```

`CLAUDE.md` and `CONTRIBUTING.md` require zero errors from lint and typecheck. They also forbid `any`, so use `unknown` and narrowing. The students actions have `any[]` parameter lists and `(row: any)` casts that predate these gates, so don't copy them. CI repeats the checks on pull requests. Open the PR against `main`. `CLAUDE.md` (Git Flow) says PRs target `main`, and that the `dev` branch is stale (last commit 2025-09-26) and is not a PR target. Update `CLAUDE.md` if you changed architecture, and update the relevant docs. Use `bun`, not npm, yarn or pnpm. See [CI/CD](../operations/ci-cd.md).

## Checklist summary

- [ ] New `0NN-*.sql` file is additive and idempotent, and it avoids semicolons inside literals.
- [ ] The filename is appended to `MIGRATION_FILES` in `infra/database/lambda/index.ts`. The database stack is deployed.
- [ ] Types are exported through `types/index.ts`.
- [ ] Actions are in `actions/db/<feature>-actions.ts` and return `ActionState<T>`. They check the session, the tool and Zod validation. They use parameterized `executeSQL`, call `revalidatePath`, and use the logger instead of `console`.
- [ ] A `tools` row and `role_tools` grants exist in a migration, including `Administrator`.
- [ ] A `navigation_items` row has `tool_id` set and a valid icon.
- [ ] `layout.tsx` and `page.tsx` are under `app/(protected)/<feature>/`, with a page-level check where the content is sensitive.
- [ ] Tests cover the authorization, validation, success and error paths.
- [ ] `bun run lint`, `bun run typecheck` and `bun run test` pass, and the PR targets `main`.
