---
type: workflow
title: Sign-in and Sign-out Flow
description: End-to-end walkthrough of how an unauthenticated request is redirected to Cognito (authorization code with PKCE), turned into a JWT session, resolved to a database user via getCurrentUserAction, and later ended by local or Cognito federated sign-out or token expiry.
tags: [authentication, sign-in, sign-out, cognito, nextauth, middleware, session, workflow]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:11:49.873Z
sources:
  - id: openwiki-source-7b6be5f0e669bc81a6053061
    resource: repo://__tests__/auth-config.test.ts
  - id: openwiki-source-d55eb2763e4ba4f3ecabe28d
    resource: repo://__tests__/middleware-auth.test.ts
  - id: openwiki-source-03f9da4fd530a6b534a74727
    resource: repo://actions/db/get-current-user-action.ts
  - id: openwiki-source-a51a46bba4ff646eb914c57c
    resource: repo://app/(public)/page.tsx
  - id: openwiki-source-ed3b97e925f974b9cf6a299e
    resource: repo://app/(public)/signout/page.tsx
  - id: openwiki-source-81c481409b76c9f5d278397c
    resource: repo://app/api/auth/federated-signout/route.ts
  - id: openwiki-source-cb73b5c436aa65f8c02a11ae
    resource: repo://app/api/auth/me/route.ts
  - id: openwiki-source-0dd0bd54c06ca50efe9ecefa
    resource: repo://app/api/auth/signout/route.ts
  - id: openwiki-source-f1b1f400cd530c11899cffa3
    resource: repo://auth.ts
  - id: openwiki-source-f1676978ec538b55b7820fc3
    resource: repo://components/auth/user-provider.tsx
  - id: openwiki-source-e47e74066d762bc2536d1152
    resource: repo://components/user/user-button.tsx
  - id: openwiki-source-e6b0c2d89000a48d203cba43
    resource: repo://lib/auth/server-session.ts
  - id: openwiki-source-9166d99273c429f447e8e564
    resource: repo://middleware.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:11:49.873Z" }
---

# Sign-in and Sign-out Flow

This page follows one user through the whole authentication lifecycle: an unauthenticated request, the middleware redirect, the Cognito login, the JWT session, the database user record, and sign-out. For the configuration of each building block see [Authentication and Sessions](../architecture/authentication-and-sessions.md). For what a signed-in user may do, see [Authorization, Roles and Tools](../architecture/authorization-roles-and-tools.md).

## Participants

| Piece | Role in the flow |
| --- | --- |
| `middleware.ts` | Wraps NextAuth's `auth()`. It lets public paths and static assets through and redirects everything else when there is no session user. |
| `app/(public)/page.tsx` | Public landing page at `/`. It has the "Sign In with Cognito" button and bounces already-signed-in users onward. |
| `auth.ts` | NextAuth v5 config with the Cognito provider and the `jwt`, `session` and `redirect` callbacks. |
| `lib/auth/server-session.ts` | `getServerSession()` wraps `auth()` and returns `{ sub, email, ... }` or `null`. |
| `actions/db/get-current-user-action.ts` | Server action that maps the session's Cognito `sub` to a row in the `users` table, creating or linking it when needed. |
| `components/auth/user-provider.tsx` | Client context that calls `getCurrentUserAction` once on mount and exposes `user` and `roles`. |
| `app/(public)/signout/page.tsx` and `app/api/auth/federated-signout/route.ts` | The sign-out path the UI actually uses. |
| `app/api/auth/signout/route.ts` | An alternative server-side sign-out route. Nothing in the UI links to it. |
| `app/api/auth/me/route.ts` | A small session probe that returns `{ userId, email }` or 401. |

## Sequence

```mermaid
sequenceDiagram
    actor U as Browser
    participant MW as middleware.ts
    participant NA as NextAuth (auth.ts)
    participant CG as Cognito hosted UI
    participant UP as UserProvider
    participant GA as getCurrentUserAction
    participant DB as users and roles tables
    participant FS as federated-signout route

    U->>MW: GET /dashboard (no session)
    MW-->>U: 307 to /api/auth/signin?callbackUrl=/dashboard
    U->>NA: /api/auth/signin
    NA-->>U: Redirect to Cognito (code, PKCE, nonce, prompt=login)
    U->>CG: Authenticate
    CG-->>U: Redirect to /api/auth/callback/cognito?code=...
    U->>NA: Callback with code
    NA->>CG: Token request (public client, PKCE verifier)
    CG-->>NA: id, access and refresh tokens
    NA->>NA: jwt callback builds token, expiresAt
    NA-->>U: Set authjs.session-token, redirect to callbackUrl
    U->>MW: GET /dashboard (session cookie)
    MW-->>U: next()
    U->>UP: Page mounts
    UP->>GA: getCurrentUserAction()
    GA->>DB: find by sub, else email, else create plus student role
    GA->>DB: set last_sign_in_at, load roles
    GA-->>UP: user and roles
    Note over U,FS: Sign-out
    U->>FS: Sign out button, /signout, then GET federated-signout
    FS-->>U: Expire auth cookies, redirect to Cognito /logout
    CG-->>U: Redirect to AUTH_URL/
```

Sequence of a sign-in from an unauthenticated request through user-record resolution, followed by federated sign-out.

## 1. Unauthenticated request and middleware redirect

`middleware.ts` exports `auth(handleAuthRequest)`. For every request matched by its `matcher` (everything except `api/auth`, `_next/static`, `_next/image` and `favicon.ico`) it decides in this order:

1. **Public path.** A path equal to, or under, any of `/`, `/signout`, `/api/auth`, `/api/public`, `/api/health`, `/api/ping`, `/api/auth/federated-signout` or `/auth/error` passes.
2. **Static asset.** `/_next`, `/static`, or a file ending in jpg, jpeg, png, gif, ico, css or js passes.
3. **Otherwise, a session is required.** A request counts as logged in only if `auth` is an object with `user.id` as a non-empty string (`hasSessionUser`). Anything else redirects to `/api/auth/signin?callbackUrl=<encoded pathname>`.

The check is deliberately fail-closed. A truthy `auth` value without a user, such as `{ error: "Configuration" }`, or a user with a missing or empty `id` is treated as signed out (see `__tests__/middleware-auth.test.ts`). Only `nextUrl.pathname` goes into `callbackUrl`, so query strings are lost across the redirect.

The landing page at `/` is public. It builds its own sign-in link, `/api/auth/signin?callbackUrl=<callbackUrl or /dashboard>`, and uses `useSession()`. When the status becomes `authenticated`, it calls `router.push(callbackUrl)` after a 100 ms delay. The comment in the code says the delay lets a sign-out finish first. While status is `loading`, it shows a spinner instead of the sign-in card.

## 2. Cognito authorization code flow with PKCE

The provider in `auth.ts` uses `response_type: "code"`, scope `openid email profile`, and `checks: ["pkce", "nonce"]`. It sets `token_endpoint_auth_method: "none"`, so the app is a public client with no secret at the token endpoint. `prompt: "login"` makes Cognito show the login form every time. `redirect_uri` is `${AUTH_URL}/api/auth/callback/cognito` when `AUTH_URL` is set. The required environment variables are `AUTH_COGNITO_CLIENT_ID`, `AUTH_COGNITO_ISSUER` and, optionally, `AUTH_COGNITO_CLIENT_SECRET`.

The `redirect` callback then constrains where the user lands after the callback: relative URLs are prefixed with the base URL, same-origin URLs pass, and anything else falls back to `/dashboard`.

## 3. JWT callback and session

On the callback, the `jwt` callback receives the `account` with an `id_token`. It decodes the ID-token payload by hand with `Buffer` and `JSON.parse`, so it has no library dependency and can run in the Edge runtime. **It does not verify the signature itself.** Verification is left to the provider's OIDC and nonce checks. It returns a fresh token holding:

- identity: `sub`, `email`, `name` (falling back through `given_name`, `preferred_username` and `email`), `given_name`, `family_name`, `preferred_username`
- Cognito tokens: `accessToken`, `refreshToken`, `idToken`
- `expiresAt`: the account's `expires_at` converted to milliseconds, or now plus one hour if absent

The `session` callback copies this into `session.user` as `id` (the `sub`), `email` and a display `name`. The name prefers `given_name`, then the full name, `preferred_username`, `family_name` and `email`. It also puts `accessToken`, `idToken` and `refreshToken` on the session for server-side use. The session is a stateless JWT (`strategy: "jwt"`, 24-hour `maxAge`) in the `authjs.session-token` cookie, which is `httpOnly`, `sameSite: lax` and `secure` only in production.

Server code reads the session through `getServerSession()`. It returns `null` when there is no `session.user.id`, or when `auth()` throws (the error is logged). Otherwise it returns the user fields plus `sub` (set from `user.id`) and `email`.

## 4. Resolving the database user: `getCurrentUserAction`

A valid session only proves a Cognito identity. The application's own `users` row and roles are resolved by the `getCurrentUserAction` server action. `UserProvider` calls it once when it mounts. If the action returns a failure, `UserProvider` just stops loading and leaves `user` null with no roles. The action runs in this order:

1. No session from `getServerSession()` gives `{ isSuccess: false, message: "No session" }`.
2. **Look up by `cognito_sub`.**
3. **Fall back to email.** If no row matches the `sub` but the session has an email, it looks for a `users` row with that email. A match is re-linked by overwriting its `cognito_sub` with the new one. This lets an existing user keep their record when their Cognito identity changes.
4. **Create on first sign-in.** If there is still no row, it calls `createUser` with the `sub` and the email, or `<sub>@cognito.local` if the email is missing. `firstName` is the part of the email before `@`, or `"User"`. It then assigns the default `student` role, if that role exists.
5. **Stamp `last_sign_in_at`.** Every call, not only a fresh sign-in, runs an `UPDATE` that sets `last_sign_in_at` and `updated_at` to `NOW()`.
6. **Load roles.** `getUserRolesByCognitoSub` returns the role names. Each name is resolved to `{ id, name, description }` through `getRoleByName`, and unresolved names are dropped.

Any thrown error is logged and returned as `{ isSuccess: false, message: "DB error" }`. Many other server actions in `actions/db/` call `getCurrentUserAction` to identify the caller. Role semantics are covered in [Authorization, Roles and Tools](../architecture/authorization-roles-and-tools.md).

`GET /api/auth/me` is a lighter probe. It returns `{ userId, email }` from the session alone, with no database access. It returns 401 `Unauthorized` without a session and 500 on an unexpected error.

## 5. Token expiry

Expiry is enforced on the Cognito token's `expiresAt`, not only on the 24-hour cookie lifetime:

- In the `jwt` callback, a token whose `expiresAt` is in the past makes the callback return `null`, which invalidates the session. `__tests__/auth-config.test.ts` covers this.
- The `session` callback also returns the session without user fields when `expiresAt` has passed, or when the token has no `sub`.
- The effective result is that `getServerSession()` returns `null`, and `/api/auth/me` returns 401. Middleware sees no `user.id`, so protected paths redirect to sign-in again.

The code never uses `refreshToken` to renew the session. It stores the refresh token but contains no refresh logic. Once the access token's lifetime ends, the user must sign in again. The lifetime depends on the Cognito app client setting, or it defaults to one hour if the account has no `expires_at`.

## 6. Sign-out

### Path used by the UI: federated sign-out

The "Sign out" button in `components/user/user-button.tsx` calls `router.push('/signout')`. That page (public in middleware) only runs `window.location.href = '/api/auth/federated-signout'`. The code comment says this avoids client-side `signOut` problems. The route then:

1. Reads `NEXT_PUBLIC_COGNITO_DOMAIN` and `NEXT_PUBLIC_COGNITO_CLIENT_ID`, and uses `AUTH_URL` (default `http://localhost:3000`) as the base URL. If a Cognito setting is missing it logs an error and redirects to `/` with the cookies left in place.
2. Builds `https://<domain>/logout?client_id=<id>&logout_uri=<AUTH_URL>/`. The comment notes that the logout URI must match the Cognito app client's configuration exactly, including the trailing slash.
3. Issues a redirect to that URL and expires every request cookie whose name contains `auth`, `session`, `csrf`, `callback`, `pkce`, `state` or `nonce`. It also expires a fixed list of NextAuth names, including chunked `.0` and `.1` session tokens and `__Secure-` variants.
4. Cognito ends its hosted-UI session and redirects the browser back to `AUTH_URL/`, which is the public landing page.

Any exception also redirects to `/`. Because sign-out clears the cookie and also hits Cognito's `/logout`, the next sign-in does not silently reuse the old hosted-UI session. The provider's `prompt: "login"` also forces a login screen.

### Alternative: `/api/auth/signout`

This route reads `auth()` first. With a session, it builds the Cognito logout URL (from `NEXT_PUBLIC_COGNITO_DOMAIN`, `AUTH_COGNITO_CLIENT_ID` and the request origin). It calls `signOut({ redirect: false })` without awaiting it, then redirects to Cognito. With no session, or on an error, it redirects to `/`. It does not clear cookies by hand, and it relies on the un-awaited `signOut` to do so. The federated route is the more thorough, explicit version. No in-repo caller uses this route.

### Local-only sign-out

NextAuth's own sign-out, which only drops the local cookie, leaves the Cognito session alive. `auth.ts` has a `signOut` event handler, but its body is empty.

## Failure and edge behavior

- **Missing session cookie or expired token**: the redirect goes to `/api/auth/signin` with the original path. After login the user returns there, or to `/dashboard` if the redirect target is off-origin.
- **Cognito error pages**: NextAuth's `pages.error` is `/auth/error`, which is a public path.
- **Database failure**: the user is authenticated, but `getCurrentUserAction` returns `DB error`, and `UserProvider` exposes no user or roles.
- **Email-based re-linking**: a different Cognito identity with a matching email takes over an existing `users` row. Treat this as a trust assumption when changing identity providers or letting users self-register.
- **Cookie names**: the explicit cookie list covers the `__Secure-` session token, but the session cookie is configured without that prefix.
- **`/api/auth` bypasses the middleware**. The matcher excludes it, and it is also in `PUBLIC_PATHS`.

## Tests that cover this flow

- `__tests__/middleware-auth.test.ts`: redirect for unauthenticated requests, fail-closed handling of malformed auth objects, pass-through for valid sessions and public paths.
- `__tests__/auth-config.test.ts`: JWT callback mapping of Cognito tokens and invalidation of an expired token, plus session callback behavior.
- `__tests__/server-session.test.ts`: `getServerSession` behavior.
