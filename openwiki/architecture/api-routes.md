---
type: architecture
title: API Route Handlers
description: Inventory and conventions of the Next.js app/api route handlers, including how each group authorizes requests (requireAdmin, session plus hasToolAccess, inline hasRole, or public probes), the response shapes they return, how middleware.ts treats /api paths, and the rate limiter that no route uses.
tags: [api, route-handlers, next-js, authorization, middleware, response-shapes, rate-limiting]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:11:50.794Z
sources:
  - id: openwiki-source-d55eb2763e4ba4f3ecabe28d
    resource: repo://__tests__/middleware-auth.test.ts
  - id: openwiki-source-7758803a0a76b036e929d23c
    resource: repo://app/api/admin/roles/%5BroleId%5D/tools/route.ts
  - id: openwiki-source-71f1aa83c3cccfed4fde5fe7
    resource: repo://app/api/admin/roles/route.ts
  - id: openwiki-source-abf8f5e57db63dd05800a931
    resource: repo://app/api/admin/settings/route.ts
  - id: openwiki-source-8e2b0eb984fb0fe5b3376374
    resource: repo://app/api/admin/tools/route.ts
  - id: openwiki-source-eba3b118e82ef4f0d5bf8e8a
    resource: repo://app/api/admin/users/%5BuserId%5D/role/route.ts
  - id: openwiki-source-5ba0fc15c2105203e8417cf0
    resource: repo://app/api/admin/users/route.ts
  - id: openwiki-source-81c481409b76c9f5d278397c
    resource: repo://app/api/auth/federated-signout/route.ts
  - id: openwiki-source-cb73b5c436aa65f8c02a11ae
    resource: repo://app/api/auth/me/route.ts
  - id: openwiki-source-0dd0bd54c06ca50efe9ecefa
    resource: repo://app/api/auth/signout/route.ts
  - id: openwiki-source-0599725b0ca7abe38817926d
    resource: repo://app/api/auth/user-tools/route.ts
  - id: openwiki-source-1678ab35cb12515d351ef8c1
    resource: repo://app/api/db/test-connection/route.ts
  - id: openwiki-source-cb8dbb28d49f672186ae4f68
    resource: repo://app/api/health/route.ts
  - id: openwiki-source-85c9a9c199e2e42be5f81466
    resource: repo://app/api/interventions/%5Bid%5D/documents/route.ts
  - id: openwiki-source-55e1b3f2a71369219b8f901a
    resource: repo://app/api/navigation/route.ts
  - id: openwiki-source-1a763d5d7cd8417037d1fb2b
    resource: repo://app/api/ping/route.ts
  - id: openwiki-source-204827fd4b3d7acc0502af7b
    resource: repo://app/api/user/groups/route.ts
  - id: openwiki-source-cdca765d5c734bc28090d51d
    resource: repo://app/api/users/promote/route.ts
  - id: openwiki-source-1e01375cdbb2a0e08c8bc542
    resource: repo://app/api/users/role/route.ts
  - id: openwiki-source-40dd7bf0f9276bedad96fc03
    resource: repo://lib/api-utils.ts
  - id: openwiki-source-be8d02d42f3173288417043f
    resource: repo://lib/auth/admin-check.ts
  - id: openwiki-source-cf7913a70aae40c94c6a11ba
    resource: repo://lib/auth/tool-helpers.ts
  - id: openwiki-source-12fbefb700934184b6ad9bb2
    resource: repo://lib/rate-limit.ts
  - id: openwiki-source-6d13b2806b2e0a721db3836a
    resource: repo://lib/validations/api-schemas.ts
  - id: openwiki-source-9166d99273c429f447e8e564
    resource: repo://middleware.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:11:50.794Z" }
---

# API Route Handlers

The application's HTTP API is a set of Next.js App Router route handlers under `app/api`. This page inventories them, groups them by area, and records the authorization pattern and response shape each group actually uses. It also explains how `middleware.ts` affects `/api` paths and why a handler's own `401` is often not what a browser sees. Session mechanics are in [Authentication and Sessions](authentication-and-sessions.md). Role and tool rules are in [Authorization: Roles and Tools](authorization-roles-and-tools.md).

## Inventory

There are 26 `route.ts` files under `app/api`. Each file exports one or more HTTP method handlers (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).

| Group | Route files | Authorization pattern | Notable routes |
| --- | --- | --- | --- |
| Admin | 14 | `requireAdmin()` at the top of every handler | `admin/users`, `admin/roles`, `admin/roles/[roleId]/tools`, `admin/tools`, `admin/navigation`, `admin/settings`, `admin/settings/test`, `admin/settings/import` |
| Auth | 4 | Session only (`/me`, `/user-tools`) or none (`/signout`, `/federated-signout`) | `auth/me`, `auth/user-tools`, `auth/signout`, `auth/federated-signout` |
| Navigation | 1 | Session, then tool-filtered results | `navigation` |
| Users | 3 | Session plus inline `hasRole('administrator')`, or session only | `users/role`, `users/promote`, `user/groups` |
| Intervention documents | 1 | Session, then `hasToolAccess(userId, "interventions")` | `interventions/[id]/documents` (GET, POST, DELETE) |
| Health and probes | 2 | None | `health`, `ping` |
| Database test | 1 | Session only | `db/test-connection` |

Two directories look similar but are separate: `app/api/user` (singular, currently only `groups`) and `app/api/users` (plural, `promote` and `role`). There is no `app/api/public` directory, even though `/api/public` appears in the middleware allow list.

## Middleware and `/api` paths

`middleware.ts` wraps the NextAuth `auth` function around `handleAuthRequest`. Its behavior for `/api` paths depends on two lists.

**Matcher.** The matcher is `/((?!api/auth|_next/static|_next/image|favicon.ico).*)`. Requests under `/api/auth` never run the middleware at all. Every other `/api` path does run it.

**`PUBLIC_PATHS`.** The list contains `/api/auth`, `/api/public`, `/api/health`, `/api/ping` and `/api/auth/federated-signout`, plus the non-API paths `/`, `/signout` and `/auth/error`. A path matches if it equals an entry or starts with the entry followed by `/`. A matching path passes through with `NextResponse.next()` whether or not there is a session.

**Everything else.** For any other `/api` path, the middleware checks for a session user with a non-empty `id`. If there is none, it returns a `307` redirect to `/api/auth/signin?callbackUrl=<path>`. It does not return `401`.

The consequences for the handlers:

- For a browser or any client without a session, the `401` branches in protected handlers are not reached on `/api` paths that go through the middleware. The request is redirected to sign-in first. This includes every admin route, `interventions/*/documents`, `navigation`, `user/groups`, `users/*` and `db/test-connection`.
- The middleware test covers the redirect for a non-API path (`/dashboard`) and the pass-through for `/api/health` with no session. It does not test a protected `/api` path. The redirect for `/api/admin/*` is therefore inferred from the code, not from a test.
- Requests under `/api/auth/*` bypass the middleware entirely. The `401` returned by `auth/me` and `auth/user-tools` is reachable directly.
- The `403` from `requireAdmin` is reachable for a signed-in non-administrator, because the middleware lets any session user through.

## Authorization patterns

There are four patterns in use. The one named in the brief, `requireAdmin` from `lib/auth/admin-check.ts`, is only one of them.

**1. `requireAdmin()` (admin routes).** `requireAdmin` calls `getServerSession()`. If there is no session it returns `401` with `{ isSuccess: false, message: 'Unauthorized' }`. It then calls `hasRole('administrator')` from `utils/roles.ts`. If that is false it returns `403` with `{ isSuccess: false, message: 'Forbidden - Admin access required' }`. Any thrown error becomes a `500`. It returns `null` when the caller is allowed. All 14 admin route files call it first in each handler. `withAdminAuth`, a higher-order wrapper around the same check, is defined in the same file but no route uses it.

**2. Session plus `hasToolAccess` (intervention documents).** The documents route handles `GET`, `POST` and `DELETE`. Each one calls `getServerSession()` and returns `401` with `{ error: 'Unauthorized' }` if there is no session. It then calls `getCurrentUserAction()`, which returns `500` on failure. It then calls `hasToolAccess(currentUser.user.id, "interventions")` from `lib/auth/tool-helpers.ts`, which returns `403` if the user lacks the tool. The `hasToolAccess` in `tool-helpers.ts` takes a numeric user ID and a tool identifier and joins users, roles and tools in SQL. A different `hasToolAccess(toolIdentifier)` exists in `utils/roles.ts` and is not used by this route.

**3. Session plus inline `hasRole` (user role routes).** `users/role` and `users/promote` check the session, then call `hasRole('administrator')` inline. They are the only routes that enforce the administrator rule without `requireAdmin`.

**4. Session only, or public.** `auth/me`, `auth/user-tools`, `user/groups`, `navigation` and `db/test-connection` require a session but no role. `navigation` then filters its items by tool access. `health`, `ping`, `auth/signout` and `auth/federated-signout` have no handler-level check. `health` has its session check commented out, so it is public by design.

## Request flow for an admin route

The diagram below shows a protected admin request for a signed-in administrator, with the denial branches included.

```mermaid
sequenceDiagram
  participant C as Client
  participant MW as middleware.ts
  participant H as Admin route handler
  participant RA as requireAdmin
  participant GS as getServerSession
  participant HR as hasRole
  participant DA as data-api-adapter
  C->>MW: GET or POST /api/admin/users
  alt no session user
    MW-->>C: 307 redirect to signin
  else session user present
    MW->>H: pass through
    H->>RA: requireAdmin
    RA->>GS: getServerSession
    GS-->>RA: session or null
    alt no session
      RA-->>H: 401 isSuccess false
    else session present
      RA->>HR: hasRole administrator
      HR-->>RA: true or false
      alt not administrator
        RA-->>H: 403 isSuccess false
      else administrator
        RA-->>H: null
        H->>DA: query or update
        DA-->>H: rows
        H-->>C: 200 isSuccess true with data
      end
    end
  end
```

Caption: a protected admin request, from middleware through `requireAdmin` and the handler's data adapter call to the response.

The `401` branch is effectively unreachable from a browser for admin routes, because the middleware has already redirected a request with no session user.

## Response shapes

Shapes are listed as found in each route. They are not uniform.

| Group | Denial (no session or not admin) | Success | Error |
| --- | --- | --- | --- |
| Admin, `requireAdmin` denial | `{ isSuccess: false, message }` with `401` or `403` | Route-specific, see below | `{ isSuccess: false, message }` with `500` |
| Admin, `users`, `tools`, `navigation`, `roles` GET, `users/[userId]/role` | Same as above | `{ isSuccess: true, message?, data }` | `{ isSuccess: false, message }` with `500` |
| Admin, `roles` POST and `roles/[roleId]` | Same as above | Bare entity, for example `{ role }` | `{ error }` with `500` |
| Admin, `roles/[roleId]/tools` | Same as above | `{ tools }` | `{ error }` with `500` |
| Admin, `settings*` (all wrapped in `withErrorHandling`) | See the note below | `{ success: true, data }` wrapping the route's result | `{ success: false, message }` with a status from the error code |
| Intervention documents | `{ error: 'Unauthorized' }` `401`, or `{ error }` `403` | GET and POST: `{ success: true, data }`. DELETE: `{ success: true, message }` | `{ error }` with `400`, `404` or `500` |
| `navigation` | `{ isSuccess: false, message: 'Unauthorized' }` `401` | `{ isSuccess: true, data }` | `{ isSuccess: false, message }` with `500` |
| `user/groups` | `{ isSuccess: false, message }` `401` | `{ isSuccess: true, groups }` | `{ isSuccess: false, message }` with `500` |
| `auth/user-tools` | `{ isSuccess: false, message }` `401` | `{ isSuccess: true, data }` | `{ isSuccess: false, message }` with `500` |
| `auth/me` | `{ error: 'Unauthorized' }` `401` | `{ userId, email }` | `{ error }` with `500` |
| `db/test-connection` | `{ error: 'Unauthorized' }` `401` | `{ success: true, message, timestamp, data }` | `{ success: false, error }` with `500` |
| `users/role` | Plain text `Unauthorized` `401` or `Forbidden` `403` | The updated user row as JSON | Plain text, for example `Invalid request` `400` or `Internal Server Error` `500` |
| `users/promote` | `{ success: false, message }` `401` or `403` | `{ success: true, data: { success, user } }` | `{ success: false, message }` with a status from the error code |
| `health` | Not applicable | Health report JSON, `200` when every check is healthy, otherwise `503` | Not applicable |
| `ping` | Not applicable | Plain text `pong` | Not applicable |

The `admin/roles` POST handler is an example of a route that does not return the admin envelope. It returns `{ role }` on success and `{ error }` on failure.

### Settings routes and the `withErrorHandling` wrapper

`admin/settings`, `admin/settings/test` and `admin/settings/import` wrap their whole body in `withErrorHandling` from `lib/api-utils.ts`. Inside it they call `requireAdmin()` and return its `NextResponse` if one comes back. `withErrorHandling` passes whatever the handler returns into `NextResponse.json({ success: true, data })`. So a `401` or `403` from `requireAdmin` is nested as the `data` field of a response whose own status is `200`. This follows from the code. No test in this repository exercises these routes, so it has not been observed at runtime. Treat it as a defect to verify and fix before relying on the settings routes' denial behavior. The helpers `unauthorized`, `forbidden`, `notFound` and `badRequest` in the same file return `{ success: false, message }` with the matching status, and `withErrorHandling` maps error `code` values (`UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `VALIDATION`, `CONFLICT`) to statuses.

## Route groups

**Admin.** All 14 handlers call `requireAdmin` first. Their success bodies are the most varied part of the API. The `users` and `tools` routes use the envelope, while role and tool-assignment routes return bare objects. The `users/[userId]/role` `PUT` handler validates its body with `validateRequest` and `updateUserRoleSchema` from `lib/validations/api-schemas.ts`. It is the only route that uses that schema. Its success and failure bodies use `{ isSuccess, message }`. The admin console that calls these routes is described in [Admin Console](../domains/admin-console.md).

**Auth.** `auth/me` returns the caller's `sub` and `email`. `auth/user-tools` returns the tool identifiers from `utils/roles.ts`. `auth/signout` and `auth/federated-signout` are `GET` redirects. `signout` redirects to the Cognito logout URL when a session exists and to `/` otherwise. `federated-signout` builds the Cognito logout URL from environment variables, clears auth-related cookies, and redirects. Neither checks authorization. For the sign-in and sign-out flows, see [Sign In and Sign Out](../workflows/sign-in-and-sign-out.md).

**Navigation.** `navigation` requires a session and checks that the required environment variables are present, returning `500` with `isSuccess: false` if they are not. It then loads navigation items, the caller's tools via `getUserTools` from `lib/auth/tool-helpers.ts`, and a tool ID-to-identifier map. Items with a `toolId` are kept only if the caller holds that tool. Admin-only navigation is managed through `admin/navigation`. See [Navigation System](../domains/navigation-system.md).

**Users.** `users/role` and `users/promote` are administrator-only writes that use the inline `hasRole` pattern. `users/promote` sets a user's role to `administrator` and returns the updated user row. `user/groups` returns the caller's role names. The two `users` routes and `user/groups` are not part of the admin envelope.

**Intervention documents.** The `interventions/[id]/documents` route is the only route that uses the session-plus-tool pattern. `POST` validates the intervention ID and the form data, rejects files over 10 MB, uploads to S3, and inserts a row into `intervention_attachments`. `GET` lists attachments for the intervention. `DELETE` requires an `attachmentId` query parameter and allows deletion only by the uploader or a caller whose roles include the name `"Administrator"`. That check uses a capitalized name, while the rest of the API compares against `'administrator'`. The end-to-end upload is described in [Intervention Document Upload](../workflows/intervention-document-upload.md).

**Health and probes.** `ping` returns `pong` as `text/plain` with no checks. `health` is public, and its session check is commented out. It inspects environment variable presence, the presence of auth configuration, and database connectivity through `validateDataAPIConnection`. Its response includes `authentication.sessionUser`, which is the caller's session email if one exists. Operators use it as a deployment check. See [Deployment and Environments](../operations/deployment-and-environments.md).

**Database test.** `db/test-connection` requires a session, then calls `testDrizzleConnection`. The code comment marks the session check as optional, so it is a session-only route.

## Rate limiter is not used

`lib/rate-limit.ts` exports `rateLimit`, `withRateLimit` and the presets in `apiRateLimit` (`standard`, `ai`, `auth`, `upload`). No file under `app/` or `lib/` imports `@/lib/rate-limit`, and no route wraps its handler with it. The limiter is defined but not active. Route handlers are not rate limited. The logging page records the same fact in its [rate limiting section](../concepts/logging-and-error-handling.md). The limiter's store is also in-memory per process, so it would not share counts across instances even if it were wired in.

## Shared helpers

- `requireAdmin` and `withAdminAuth` in `lib/auth/admin-check.ts`. Used by all admin handlers. The wrapper is unused.
- `getServerSession` in `lib/auth/server-session.ts`. The session helper used by most routes. It returns `null` on a missing user ID or an error. See [Authentication and Sessions](authentication-and-sessions.md).
- `hasToolAccess` and `getUserTools` in `lib/auth/tool-helpers.ts`. Used by the documents route and the navigation route. See [Authorization: Roles and Tools](authorization-roles-and-tools.md).
- `withErrorHandling` and the response helpers in `lib/api-utils.ts`. Used by the settings routes and `users/promote`. See [Logging and Error Handling](../concepts/logging-and-error-handling.md).
- `generateRequestId` and `createLogger` from `lib/logger.ts`. Used by most handlers for request-scoped logging.

## Tests

The only test that touches the API surface is `__tests__/middleware-auth.test.ts`. It checks that a protected page request with no session, a truthy auth error without a user, or a session with an empty user ID is redirected to `/api/auth/signin`. It checks that a concrete session user passes, and that `/api/health` passes without a session. There are no tests for route handlers or for `requireAdmin`. Changes to the admin or document routes should be verified by hand or with new tests.

## Related pages

- [Authentication and Sessions](authentication-and-sessions.md) for the NextAuth setup and `getServerSession`.
- [Authorization: Roles and Tools](authorization-roles-and-tools.md) for role and tool checks.
- [System Overview](system-overview.md) for where API routes sit in the application.
- [Logging and Error Handling](../concepts/logging-and-error-handling.md) for logging, `withErrorHandling` and the unused rate limiter.
- [Server Actions and Action State](../concepts/server-actions-and-action-state.md) for the server-action alternative to these routes.
- [Admin Console](../domains/admin-console.md), [Navigation System](../domains/navigation-system.md) and [Intervention Document Upload](../workflows/intervention-document-upload.md) for the features these routes serve.
