---
type: concept
title: Logging and Error Handling
description: How the app logs (Winston-based @/lib/logger with request context and redaction), converts errors into ActionState, enforces logging standards with a custom ESLint plugin, contains React render errors, and rate-limits API handlers.
tags: [logging, error-handling, eslint, rate-limiting, winston, observability]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:11:49.873Z
sources:
  - id: openwiki-source-5b3f4a5807fc77718bd87c6e
    resource: repo://components/error-boundary.tsx
  - id: openwiki-source-5358ae6c48eb9914cde06ffc
    resource: repo://eslint-plugin-logging/index.js
  - id: openwiki-source-2fda883e9b76745f69f487f7
    resource: repo://eslint.config.mjs
  - id: openwiki-source-40dd7bf0f9276bedad96fc03
    resource: repo://lib/api-utils.ts
  - id: openwiki-source-b8ede4d5392657fa082ef6c5
    resource: repo://lib/error-utils.ts
  - id: openwiki-source-67fe8c9957b40a6568bbb452
    resource: repo://lib/logger.ts
  - id: openwiki-source-12fbefb700934184b6ad9bb2
    resource: repo://lib/rate-limit.ts
  - id: openwiki-source-cb712da9f7adbe006a096a39
    resource: repo://types/actions-types.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:11:49.873Z" }
---

# Logging and Error Handling

This page covers the cross-cutting infrastructure that keeps server code observable and failures uniform:

- `lib/logger.ts` is the single logger (`@/lib/logger`).
- `lib/error-utils.ts` turns exceptions into typed `ActionState` results.
- `eslint-plugin-logging/` and `eslint.config.mjs` enforce the conventions.
- `components/error-boundary.tsx` handles client render failures.
- `lib/rate-limit.ts` provides an in-memory rate limiter for API handlers.

Server actions return the `ActionState` shape described in [Server Actions and ActionState](./server-actions-and-action-state.md). The lint gates run as part of [Conventions and Quality Gates](../operations/conventions-and-quality-gates.md).

## Logger (`lib/logger.ts`)

The module exports a default Winston `logger` plus helpers. All output goes to a single `Console` transport. The format depends on `NODE_ENV`:

| Environment | Level | Format |
|---|---|---|
| development | `debug` | Colorized, human-readable line. It starts with the timestamp and `[requestId]`, and any metadata follows as pretty-printed JSON. |
| production | `info` | One JSON object per line (CloudWatch-friendly). It carries `timestamp`, `level`, `message`, merged context and metadata, `environment`, `version` (`APP_VERSION`), `region` (`AWS_REGION`), and `stack` when present. |
| test | `error` | Same format as development, but only errors are emitted. |

`exitOnError` is `false` in production so a logging failure doesn't kill the process.

### Request context

Context lives in an `AsyncLocalStorage<LogContext>`. `LogContext` has well-known fields (`requestId`, `userId`, `userEmail`, `action`, `route`, `method`, `duration`, and so on) and accepts arbitrary keys.

- `withLogContext(context, fn)` runs `fn` inside a scoped context.
- `setLogContext` merges into the current context via `enterWith`.
- `getLogContext()` reads the current context. Both formatters merge it into every line automatically.

### Entrypoints used by callers

- `generateRequestId()` returns a 10-character `nanoid`.
- `createLogger(context)` returns a child-style logger. Its `info`, `warn`, `error` and `debug` methods merge the ambient async context, then the bound context, then per-call meta. Only those four methods are overridden. The rest of the returned object is a spread of the Winston instance. `withRequestId` is a deprecated wrapper over it.
- `startTimer(operation)` returns a function. Calling it as `timer({ status: "success" })` logs `Performance: <operation>` with the elapsed `duration` in milliseconds through `logPerformance`.
- `sanitizeForLogging(data)` exposes the same redaction used internally, for data that is serialized somewhere other than the logger.

### Sensitive-data filtering

Redaction runs on every line in both formats, through `filterSensitiveData`. It does two things:

- **String content.** Regexes replace `password`, `token`, `api_key`, `secret`, `authorization: bearer …` and `cognito_sub` key/value text with `[REDACTED]`. Email addresses are masked to `***@domain`.
- **Object keys.** It recurses through arrays and objects. Keys containing `password`, `token`, `secret`, `apikey` or `api_key` have their whole value replaced with `[REDACTED]`. Keys containing `email` have only their string value masked.

This is pattern-based, so it is a safety net and not a guarantee. Don't rely on it to scrub arbitrary free text.

## Error utilities (`lib/error-utils.ts`)

The types come from `types/actions-types.ts`:

- `ActionState<T>` is a success/failure union.
- `ErrorLevel` is `info | warn | error | fatal`.
- `AppError` is an `Error` with `code`, `level` and `details`.

- `createError(message, { code, level = ERROR, details, cause })` builds an `AppError` and preserves `cause`.
- `handleError(error, userMessage?, { context, includeErrorInResponse })` is the standard catch-block helper. It always logs and always returns `{ isSuccess: false, message: userMessage }`, where the default message is `"An unexpected error occurred"`. The raw error is attached only if `includeErrorInResponse` is true. Logging depends on the error type:
  - An `AppError` that has a `level` is logged at the matching level. `FATAL` is logged via `logger.error` with a `FATAL:` prefix, since Winston has no fatal level here.
  - Any other `Error` is logged with `logger.error`.
  - A non-`Error` value is logged as `"Unknown error"`.
- `createSuccess(data, message?)` builds the success `ActionState`.

Callers therefore see a generic, user-safe message while the detailed cause goes only to the logs. `withErrorHandling` in `lib/api-utils.ts` reuses `handleError` for API routes. It calls `handleError(error, "API request failed", { context: "API" })`, and the raw error is included only when `NODE_ENV === "development"`. It also maps `error.code` to an HTTP status: `UNAUTHORIZED` 401, `FORBIDDEN` 403, `NOT_FOUND` 404, `VALIDATION` 400, `CONFLICT` 409, anything else 500. It checks the `code` property rather than `instanceof`, to avoid cross-module class identity problems.

```mermaid
flowchart LR
  A[Server action / route] -->|generateRequestId, createLogger, startTimer| L[Winston logger]
  A -->|throws| H[handleError]
  H -->|level-based log| L
  H --> S["ActionState { isSuccess: false, message }"]
  L -->|redact + merge ALS context| O[(Console: pretty or JSON)]
```

## Lint enforcement (`eslint-plugin-logging` and `eslint.config.mjs`)

`eslint.config.mjs` loads the local plugin as `logging` and layers rules by path:

- **Everywhere:** `no-console: error`.
- **`actions/**` and `app/api/**`:** `no-console: error` plus these `logging/*` rules:
  - `no-console-in-server`: error
  - `require-request-id`: error
  - `require-timer`: error
  - `require-logger-in-server-actions`: error
  - `no-generic-error-messages`: error
  - `use-error-factories`: warn
- **`components/**` and `lib/hooks/**`:** `console.error` is allowed. All other `console.*` calls are errors.
- **`lib/env-validation.ts` and `middleware.ts`:** `no-console` is off, for Edge Runtime compatibility.

The plugin rules, which are AST checks over filenames:

- `no-console-in-server` flags `console.log|error|warn|info|debug`. It applies under `/actions/`, `/app/api/`, `/lib/db/` and `/lib/auth/`. It skips tests and `env-validation.ts`.
- `require-request-id` applies to files under `/actions/` or named `.actions.`, and to `route.*` files under `/app/api/`. Such a file must import and call `generateRequestId` from `@/lib/logger`. It is exempt if it uses `withErrorHandling` from `@/lib/api-utils` or `createAuthHandlers` from `@/auth`, and NextAuth `[...nextauth]` routes are skipped.
- `require-timer` applies to server actions. Importing `startTimer` without calling it is an error, and creating a timer without ever calling it is also an error.
- `require-logger-in-server-actions` requires importing and calling `createLogger`.
- `no-generic-error-messages` flags string literals such as `"error"`, `"failed"`, `"something went wrong"` and `"db error"`. It only fires when the literal is the value of a `message` property or an argument to `handleError`.
- `use-error-factories` warns on `throw new Error(...)` in actions, API routes and `lib/`, and suggests a factory based on keywords in the message.

Known drift to be aware of:

- **`ErrorFactories` is missing.** `use-error-factories` points to `ErrorFactories` in `@/lib/error-utils`, but no such export exists. Use `createError` there.
- **Stale header comment.** The `eslint.config.mjs` header comment mentions `require-error-handling-in-async` and `require-request-id-in-server-actions`. The plugin doesn't define those rules, and the rules actually configured are the ones listed above.
- **Deprecated API.** `context.getFilename()` is used throughout the plugin, which newer ESLint versions deprecate.

## Client error boundary (`components/error-boundary.tsx`)

`ErrorBoundary` is a React class component with these parts:

- **Capture.** It captures render errors with `getDerivedStateFromError`.
- **Reporting.** `componentDidCatch` logs through `@/lib/logger` (message, stack, component stack) and then calls an optional `onError` prop.
- **Fallback.** The default fallback is an "Oops!" card with a "Try Again" button that resets state. Stack details show only when `NODE_ENV === "development"`. A custom `fallback` component receives `{ error, reset }`.
- **Helpers.** `useErrorHandler` exposes `captureError`, which rethrows the error during an effect so the nearest boundary catches it. This lets event-handler and async errors reach the boundary. `AsyncBoundary` wraps children in an `ErrorBoundary` with a static fallback node.

A second `ErrorBoundary` exists at `components/utilities/error-boundary.tsx`. Check which one a feature imports before changing either.

## Rate limiting (`lib/rate-limit.ts`)

- **Config.** `rateLimit({ interval, uniqueTokenPerInterval, skipAuth })` returns a middleware that yields `null` to allow the request or a 429 `NextResponse` to reject it.
- **Identity.** The identifier is `user:<session.sub>` when `getServerSession()` succeeds. Otherwise it is `ip:<first x-forwarded-for>`, or `ip:unknown`. `skipAuth` bypasses the session lookup.
- **Counting.** State is a module-level `Map` of `{ count, resetTime }`, with fixed windows, pruned every 60 seconds by a `setInterval`.
- **Rejection.** A rejected request gets a JSON body `{ isSuccess: false, message, error: { code: "RATE_LIMIT_EXCEEDED", retryAfter } }`. It also gets `Retry-After` and `X-RateLimit-*` headers.
- **`withRateLimit(handler, config?)`.** It assumes the handler's first argument is a `NextRequest`. Its default is 100 requests per minute. When the handler returns a `NextResponse`, it adds `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset` headers.
- **`apiRateLimit` presets.** All use a one-minute window:

  | Preset | Limit |
  |---|---|
  | `standard` | 100 |
  | `ai` | 20 |
  | `auth` | 10, with `skipAuth` |
  | `upload` | 5 |

Operational caveats:

- The store is per process. It is not shared across instances or serverless invocations, and the code's own comment suggests Redis for production.
- `x-forwarded-for` is trusted as-is.
- A search of the repository found no importer of `@/lib/rate-limit`, so the limiter is available but not currently wired into any route.

## Extending

- **New server action or route.** Create a request ID, build a logger with `createLogger({ requestId, action })`, start a timer and call it on every exit path. Catch with `handleError`, or wrap a route in `withErrorHandling`. This satisfies the lint rules.
- **New sensitive field name.** Add it to `SENSITIVE_PATTERNS` or to the key checks in `filterSensitiveData`.
- **New lint rule.** Add it to `eslint-plugin-logging/index.js`, then register it in the path-scoped blocks of `eslint.config.mjs`.
