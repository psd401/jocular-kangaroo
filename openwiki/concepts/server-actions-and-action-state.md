---
type: concept
title: Server Actions and ActionState
description: The server action convention in this Next.js app. It covers the ActionState<T> result union, the documented request-ID/timer/logger template, how error helpers and auth checks fit in, and where actions live. It also records how far the existing actions in /actions/db follow the template.
tags: [server-actions, action-state, error-handling, authorization, rds-data-api]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:11:49.873Z
sources:
  - id: openwiki-source-03f9da4fd530a6b534a74727
    resource: repo://actions/db/get-current-user-action.ts
  - id: openwiki-source-72219865902c7e8a99fc05c5
    resource: repo://actions/db/navigation-actions.ts
  - id: openwiki-source-a4c97f2521fe58d8dd712282
    resource: repo://actions/db/roles-actions.ts
  - id: openwiki-source-061b67e7ba2a204c327e540a
    resource: repo://actions/db/schools-actions.ts
  - id: openwiki-source-d497515c8ae7378c81bb6087
    resource: repo://actions/db/settings-actions.ts
  - id: openwiki-source-1f2dac74af5495e0ff2029d6
    resource: repo://actions/db/students-actions.ts
  - id: openwiki-source-b2d8ea87ca4eaa468498620f
    resource: repo://app/(protected)/students/page.tsx
  - id: openwiki-source-1058130e70cd51b7f991ef1e
    resource: repo://app/actions/auth.ts
  - id: openwiki-source-a2371d6362e5db4bc834ad03
    resource: repo://CLAUDE.md
  - id: openwiki-source-5358ae6c48eb9914cde06ffc
    resource: repo://eslint-plugin-logging/index.js
  - id: openwiki-source-2fda883e9b76745f69f487f7
    resource: repo://eslint.config.mjs
  - id: openwiki-source-ef8e28861e5fd42c923f3530
    resource: repo://infra/database/schema/005-initial-data.sql
  - id: openwiki-source-40dd7bf0f9276bedad96fc03
    resource: repo://lib/api-utils.ts
  - id: openwiki-source-d523ace424534fea1056d26f
    resource: repo://lib/auth/role-helpers.ts
  - id: openwiki-source-cf7913a70aae40c94c6a11ba
    resource: repo://lib/auth/tool-helpers.ts
  - id: openwiki-source-634ab3028e7034b380a8cdde
    resource: repo://lib/db/data-api-adapter.ts
  - id: openwiki-source-b8ede4d5392657fa082ef6c5
    resource: repo://lib/error-utils.ts
  - id: openwiki-source-6d13b2806b2e0a721db3836a
    resource: repo://lib/validations/api-schemas.ts
  - id: openwiki-source-cb712da9f7adbe006a096a39
    resource: repo://types/actions-types.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:11:49.873Z" }
---

# Server Actions and ActionState

Server actions are the application layer between React pages and the Aurora database. Every action returns the same `ActionState<T>` result, so UI code branches on `isSuccess` and never needs to catch exceptions. This page describes the contract, the template that `CLAUDE.md` documents, and the ways the code actually deviates from that template.

Related pages: [Data Layer](../architecture/data-layer.md) (`executeSQL` and the RDS Data API), [Logging and Error Handling](./logging-and-error-handling.md) (logger, `handleError`, lint rules) and [Adding a Feature](../workflows/adding-a-feature.md).

## Where actions live

| Location | Contents |
|---|---|
| `actions/db/*-actions.ts` | Database-backed actions, one file per domain: students, interventions, intervention programs, schools, users, roles, settings, navigation, jobs, and `get-current-user-action.ts`. |
| `actions/create-github-issue-action.ts` | A non-database action. It reads the GitHub token from settings and calls the GitHub API. |
| `app/actions/auth.ts` | `signOutAction`. It is a `"use server"` function but is not an `ActionState` action. It signs out of NextAuth and then calls `redirect(...)` to the Cognito logout URL, or to `/` when there is no session. |

Each file starts with a `"use server"` directive. Pages under `app/(protected)/...` import the actions directly, for example `getStudentsAction` from `@/actions/db/students-actions`. The `actions/**` glob is also the scope of the custom logging lint rules (see [Logging and Error Handling](./logging-and-error-handling.md)). `CLAUDE.md` describes the folder as `*.actions.ts`, but the files in the repo are named `*-actions.ts`.

## The `ActionState<T>` contract

`types/actions-types.ts` defines a discriminated union:

```ts
type ActionState<T = unknown> =
  | { isSuccess: true;  message: string; data: T }
  | { isSuccess: false; message: string; error?: Error | unknown; data?: never }
```

- The success branch always carries `data`. Actions with nothing to return use `ActionState<void>`.
- The failure branch carries a human-readable `message`. `error` is optional and is normally omitted so internal details are not sent to the client.
- The same file defines `ErrorLevel` (`info | warn | error | fatal`) and `AppError`, an `Error` with `code`, `level` and `details`.
- `types/errors.ts` holds small helpers (`isError`, `hasMessage`, `getErrorMessage`) and the `ApiErrorResponse` shape used by API routes.
- `ActionState` is importable from both `@/types/actions-types` and the `@/types` barrel. Existing actions use both paths.

## The documented template

`CLAUDE.md` ("Server Action Template") is the intended shape for new actions:

1. `"use server"` at the top of the file.
2. `generateRequestId()`, `startTimer("actionName")` and `createLogger({ requestId, action })` from `@/lib/logger`.
3. A `try` block that logs "Action started" with `sanitizeForLogging(params)`, which redacts passwords, tokens and secrets and masks emails.
4. An auth check with `getServerSession()` from `@/lib/auth/server-session`. If it returns null, the action logs a warning and throws.
5. Business logic through `executeSQL(...)`. The adapter converts snake_case columns to camelCase.
6. `timer({ status: "success" })` and `return createSuccess(result, "message")`.
7. A `catch` that calls `timer({ status: "error" })` and returns `handleError(error, "user-friendly message", { context, ... })`.

```mermaid
flowchart TD
  A["Client component / page"] --> B["Server action"]
  B --> C["getServerSession / getCurrentUserAction"]
  C -->|no session| F["failure ActionState"]
  C --> D["role or tool check"]
  D -->|denied| F
  D --> E["Zod validation, then executeSQL"]
  E -->|ok| G["createSuccess / isSuccess: true"]
  E -->|throws| H["handleError: log + generic message"]
  H --> F
```

### Helpers the template relies on

- `lib/error-utils.ts` exports `createError(message, { code, level, details, cause })`, `handleError(error, userMessage?, { context, includeErrorInResponse })` and `createSuccess(data, message?)`.
- `handleError` always returns `{ isSuccess: false, message: userMessage }`, with the default `"An unexpected error occurred"`. The original exception message goes only to the logs, and the raw error is attached only when `includeErrorInResponse` is true. A specific message such as `createError("Only administrators can view settings", { code: "FORBIDDEN" })` therefore never reaches the caller. The user sees the generic `userMessage` unless the action passes a custom one.
- `lib/logger.ts` supplies `generateRequestId` (a 10-character nanoid), `startTimer` (logs `Performance: <operation>` with the elapsed `duration`), `createLogger` and `sanitizeForLogging`.

### Differences between the template and the code

- **`ErrorFactories` does not exist.** `CLAUDE.md` imports it from `@/lib/error-utils`, and the `logging/use-error-factories` lint rule refers to it, but `lib/error-utils.ts` has no such export. Use `createError` with a `code` (for example `UNAUTHORIZED`, `FORBIDDEN`) until factories are added.
- **`handleError` takes fewer options than the template passes.** The template passes `requestId` and `operation`. The real third parameter accepts only `context` and `includeErrorInResponse`, so copying the template verbatim will not type-check.
- **Most actions do not use the full template.** Only `settings-actions.ts` uses `createError`, `createSuccess` and `handleError`. It still logs with the default `logger` rather than `createLogger`, and it does not use `generateRequestId` or `startTimer`. No file under `actions/` calls `generateRequestId`, `startTimer` or `createLogger`, so the `logging/require-request-id`, `require-timer` and `require-logger-in-server-actions` rules (configured as errors for `actions/**`) describe a standard the existing actions do not meet.

## How existing actions actually behave

Older actions return plain object literals. They do not use `createSuccess` or `handleError`:

```ts
return { isSuccess: false, message: 'Unauthorized' }
...
return { isSuccess: true, message: 'Schools fetched successfully', data: schools }
...
} catch (error) {
  // Error logged: Error fetching schools
  return { isSuccess: false, message: 'Failed to fetch schools' }
}
```

- **Logging is inconsistent.** The students, interventions, intervention-programs, roles, schools and users actions swallow errors with a comment such as `// Error logged: ...` and no logger call. The failure then appears only in the Data API adapter's own `logger.error`. Navigation and jobs actions call the default `logger.error(...)`. `get-current-user-action.ts` does too, and it returns the generic message `"DB error"`.
- **Failure messages are mostly fixed per action** (`'Failed to fetch students'`). Validation failures return the first Zod issue message directly.
- **`create-github-issue-action.ts` attaches the raw caught `error`** to the failure result, unlike the template, which omits it.

When touching an old action, you can migrate it incrementally. Keep the `ActionState` shape, add the logger, request ID and timer, and replace the literal returns with `createSuccess` and `handleError`.

## Authentication and authorization

There is no single guard. Actions compose these building blocks:

- **`getServerSession()`** (`lib/auth/server-session.ts`) wraps NextAuth's `auth()`. It returns `{ sub, email, ... }` or `null`. A failure while reading the session is logged and also returns `null`.
- **`getCurrentUserAction()`** (`actions/db/get-current-user-action.ts`) is the most common gate in the domain actions. It returns `ActionState<{ user, roles }>`. It also provisions users:
  - It looks up the user by `cognito_sub`.
  - If that fails, it looks up by email and re-links the `cognito_sub`.
  - Otherwise it creates the user and assigns the default `student` role.
  - Each call updates `last_sign_in_at`.

  Other actions treat `!isSuccess || !data` as "Unauthorized". `hasRole` and `requireRole` in `lib/auth/role-helpers.ts` call it too, so a role check costs several queries.
- **`hasRole(name | names)`** returns a boolean. The comparison is case-sensitive. The seeded role is `Administrator`, and `roles-actions.ts` checks `'Administrator'`. `settings-actions.ts` checks lowercase `"administrator"`. Keep the casing consistent with the `roles` table when adding checks.
- **`hasToolAccess(userId, toolIdentifier)`** in `lib/auth/tool-helpers.ts` joins `user_roles`, `role_tools` and `tools`. It returns `false` on any error. The mutating student, intervention and program actions use it with a tool identifier such as `'students'`. Read actions in those files only require a signed-in user.
- **`requireRole` and `requireToolAccess`** call `redirect(...)` instead of returning an `ActionState`. They suit pages and layouts. Inside actions, the convention is to return a failure.

Authorization is performed inside each action. Route protection by `/(protected)` does not apply to a server action that is called directly, so every action must check for itself. Several do not: for example `createNavigationItemAction` and the jobs actions do not check a session.

## Data access

Actions talk to the database through `executeSQL(sql, parameters)` in `lib/db/data-api-adapter.ts`. The adapter:

- calls the RDS Data API with the credential provider chain and the `RDS_RESOURCE_ARN`, `RDS_SECRET_ARN` and `RDS_DATABASE_NAME` configuration, and fails with a descriptive error if required variables are missing;
- retries up to three times with exponential backoff (1s, 2s, capped at 5s) on `InternalServerErrorException`, `ServiceUnavailableException`, `ThrottlingException`, and HTTP 500/503;
- returns rows with camelCase keys, so actions read `row.firstName` for a `first_name` column.

SQL must be parameterized with typed Data API values (`stringValue`, `longValue`, `booleanValue`, `isNull`). Both `:name` and positional `$1` styles appear in the existing actions. Dynamic filters are built by appending clauses and parameters, not by interpolating user input. More detail is in [Data Layer](../architecture/data-layer.md).

## Validation

- Domain actions that accept free-form input (students, interventions, intervention programs) validate with Zod inside the action. They call `safeParse` and return the first issue's message on failure. The file-local schemas, such as `createStudentSchema`, are not shared.
- `lib/validations/api-schemas.ts` holds shared Zod schemas for API routes (users, roles, navigation, settings, jobs, pagination, ID params) and helpers: `validateRequest(request, schema)` and `validateSearchParams(params, schema)`. Both return `{ data, error }`. In `app/`, only the admin user-role route currently imports it. Actions do not use it.
- `lib/api-utils.ts` is the API-route counterpart to the action helpers. `withErrorHandling` wraps a handler and reuses `handleError`. It maps `error.code` to an HTTP status (`UNAUTHORIZED` 401, `FORBIDDEN` 403, `NOT_FOUND` 404, `VALIDATION` 400, `CONFLICT` 409, otherwise 500). Server actions do not use it. Actions return an `ActionState` and no HTTP status.

## Cache revalidation

After a successful mutation, the students, interventions and programs actions call `revalidatePath(...)` (for example `revalidatePath('/students')`) before returning the success state. A new mutating action that feeds a server-rendered page should do the same. Settings changes call `revalidateSettingsCache()` from `lib/settings-manager`.

## Extending

- Add the action to the matching `actions/db/<domain>-actions.ts` file, or create a new file with `"use server"`.
- Declare the return type as `Promise<ActionState<T>>`.
- Follow the template for logging and error handling.
- Check the session, then the role or tool access.
- Validate input with Zod.
- Use parameterized `executeSQL`.
- Call `revalidatePath` on mutations.
- Never throw to the client. Convert every failure into an `isSuccess: false` result.

## Tests and gates

There are no unit tests for the actions themselves. Related tests in `__tests__/` cover `server-session.test.ts`, `field-mapper.test.ts`, `auth-config.test.ts` and `middleware-auth.test.ts`. `bun run lint` and `bun run typecheck` are mandatory before commit, per `CLAUDE.md`. They are the main automated check on action conventions. Because the logging lint rules are configured as errors for `actions/**` and most existing actions do not satisfy them, check lint output for the file you touch.
