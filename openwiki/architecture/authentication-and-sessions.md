---
type: architecture
title: Authentication and Sessions
description: How the app authenticates users with NextAuth v5 and Amazon Cognito (PKCE and nonce), keeps stateless JWT sessions, enforces token expiry, gates routes in middleware, exposes server-session helpers and performs federated sign-out.
tags: [authentication, nextauth, cognito, sessions, middleware, jwt, sign-out]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:11:49.873Z
sources:
  - id: openwiki-source-7b6be5f0e669bc81a6053061
    resource: repo://__tests__/auth-config.test.ts
  - id: openwiki-source-d55eb2763e4ba4f3ecabe28d
    resource: repo://__tests__/middleware-auth.test.ts
  - id: openwiki-source-13247b880207ec955861fc37
    resource: repo://__tests__/server-session.test.ts
  - id: openwiki-source-ed3b97e925f974b9cf6a299e
    resource: repo://app/(public)/signout/page.tsx
  - id: openwiki-source-1058130e70cd51b7f991ef1e
    resource: repo://app/actions/auth.ts
  - id: openwiki-source-81c481409b76c9f5d278397c
    resource: repo://app/api/auth/federated-signout/route.ts
  - id: openwiki-source-cb73b5c436aa65f8c02a11ae
    resource: repo://app/api/auth/me/route.ts
  - id: openwiki-source-0dd0bd54c06ca50efe9ecefa
    resource: repo://app/api/auth/signout/route.ts
  - id: openwiki-source-99b5a059b8afaf7ae63fe1aa
    resource: repo://app/utils/amplifyServerUtils.ts
  - id: openwiki-source-f1b1f400cd530c11899cffa3
    resource: repo://auth.ts
  - id: openwiki-source-be8d02d42f3173288417043f
    resource: repo://lib/auth/admin-check.ts
  - id: openwiki-source-ea2b958912000d9dd1c146e4
    resource: repo://lib/auth/cookie-utils.ts
  - id: openwiki-source-b62e69a02b72bb93ed47be65
    resource: repo://lib/auth/jwt-validator.ts
  - id: openwiki-source-7ce37b0af4288d6c6f61734d
    resource: repo://lib/auth/server-session-simple.ts
  - id: openwiki-source-e6b0c2d89000a48d203cba43
    resource: repo://lib/auth/server-session.ts
  - id: openwiki-source-ee2b055a9532efcc0820c7a3
    resource: repo://lib/aws/auth.ts
  - id: openwiki-source-9166d99273c429f447e8e564
    resource: repo://middleware.ts
  - id: openwiki-source-628de0c4343c4cacc698c1f6
    resource: repo://types/next-auth.d.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:11:49.873Z" }
---

# Authentication and Sessions

Authentication is built on **NextAuth (Auth.js) v5** with a single **Amazon Cognito** OIDC provider. Sessions are stateless JWTs stored in a cookie. There is no session database. [Middleware](#route-protection-in-middleware) gates page and API access. Server code reads the identity through [`getServerSession`](#server-side-session-helpers). Signing out also ends the Cognito hosted-UI session ([federated sign-out](#sign-out-and-cookie-clearing)).

For what a signed-in user may do, see [Authorization, Roles and Tools](./authorization-roles-and-tools.md). For the user-facing flows, see [Sign-in and Sign-out](../workflows/sign-in-and-sign-out.md). For test coverage, see [Testing Strategy](../testing/testing-strategy.md).

## Central configuration: `auth.ts`

`auth.ts` exports `authConfig` and the NextAuth outputs `handlers`, `auth`, `signIn` and `signOut`. `auth` is the main entrypoint for the rest of the app. It works as a session getter, and it wraps middleware.

**Provider.** The Cognito provider is configured from `AUTH_COGNITO_CLIENT_ID`, `AUTH_COGNITO_CLIENT_SECRET` (it defaults to an empty string), and `AUTH_COGNITO_ISSUER`. Notable settings:

- `checks: ["pkce", "nonce"]` turns on both PKCE and nonce validation.
- `client.token_endpoint_auth_method: "none"` makes it a public client, so no secret is sent at the token endpoint.
- The scope is `openid email profile`, and the response type is `code`.
- `prompt: "login"` forces Cognito to show the login screen on every sign-in instead of silently reusing a hosted-UI session.
- The `redirect_uri` is derived from `AUTH_URL` as `/api/auth/callback/cognito`.
- The `profile()` mapper uses `sub` as the user id.

**Session policy.** `session.strategy` is `"jwt"` with a 24-hour `maxAge`. The session cookie is named `authjs.session-token` (no `__Secure-` prefix). It is `httpOnly`, `sameSite: "lax"`, and `path: "/"`. It is `secure` only when `NODE_ENV === "production"`. The error page is `/auth/error`.

### Callbacks

| Callback | Behavior |
| --- | --- |
| `jwt` | On the initial sign-in (an `account` with an `id_token`), it decodes the ID-token payload by hand with `Buffer` and base64, with no JWT library, so it stays Edge-runtime compatible. It builds the app token from `sub`, `email`, name claims, and the Cognito `accessToken`, `refreshToken` and `idToken`. It also sets `expiresAt` in milliseconds, taken from `account.expires_at * 1000` or defaulting to one hour. On later calls it returns `null` when `Date.now() > token.expiresAt`, which ends the session. Otherwise it returns the token unchanged. |
| `session` | Returns the session without an identity if the token has no `sub` or is expired. Otherwise it sets `session.user` to `{ id: sub, email, name }`. The display name prefers `given_name`, then `name`, `preferred_username`, `family_name` and `email`. It also copies `accessToken`, `idToken` and `refreshToken` onto the session so server code can use them, for example for Cognito calls. |
| `redirect` | Accepts relative URLs and same-origin URLs. Anything else falls back to `${baseUrl}/dashboard`, so open redirects are blocked. |
| `signIn` | Always returns `true`. Cognito is the only gate. |

The typed session and JWT fields (`accessToken`, `idToken`, `refreshToken`, `expiresAt`, name claims) are declared in `types/next-auth.d.ts` through module augmentation.

### Token expiry semantics

The app **does not refresh tokens**. The `refreshToken` is stored, but nothing in the code uses it to renew `accessToken`. Expiry is therefore enforced as a hard cutoff, with two layers:

1. The `jwt` callback returns `null` once `expiresAt` has passed, which invalidates the session.
2. The `session` callback also refuses to project a user from an expired or `sub`-less token. The returned session then has no populated `user.id`.

Consumers must check `user.id`, not just whether a session object exists. Middleware and `getServerSession` both do this. The cookie's `maxAge` of 24 hours does not extend the token's own `expiresAt`, which comes from Cognito (typically about one hour).

## Sign-in sequence

```mermaid
sequenceDiagram
    participant B as Browser
    participant M as middleware.ts
    participant A as NextAuth (auth.ts)
    participant C as Cognito

    B->>M: GET protected page
    M->>M: no session user id
    M-->>B: redirect /api/auth/signin?callbackUrl=path
    B->>A: sign-in request
    A-->>B: redirect to Cognito (code, PKCE, nonce, prompt=login)
    B->>C: authenticate
    C-->>B: redirect /api/auth/callback/cognito?code
    B->>A: callback
    A->>C: exchange code (public client)
    C-->>A: id, access, refresh tokens
    A->>A: jwt callback builds token with expiresAt
    A-->>B: set authjs.session-token cookie, redirect
```

Caption: Redirect-based sign-in from an unauthenticated request to a JWT session cookie.

## Route protection in middleware

`middleware.ts` wraps `handleAuthRequest` with `auth(...)`, so each matched request carries the decoded `req.auth`. `handleAuthRequest` is exported separately so it can be unit tested without the NextAuth wrapper.

- **Login check.** `hasSessionUser` requires `auth.user.id` to be a non-blank string. Anything else counts as logged out. A truthy `auth` object that carries only an `error`, or a session with a missing or empty `user.id`, is therefore denied. The check fails closed.
- **Public paths.** `PUBLIC_PATHS` is `/`, `/signout`, `/api/auth`, `/api/public`, `/api/health`, `/api/ping`, `/api/auth/federated-signout` and `/auth/error`. A path is public if it equals an entry or starts with the entry plus `/`. Because of that rule, `/` matches only the root exactly. It does not make everything public.
- **Static assets.** `/_next`, `/static`, and common image, `.css` and `.js` extensions pass through.
- **Everything else.** Unauthenticated requests are redirected to `/api/auth/signin?callbackUrl=<encoded pathname>`. The callback keeps only the pathname, not the query string.
- **Matcher.** `config.matcher` skips `api/auth`, `_next/static`, `_next/image` and `favicon.ico` entirely, so middleware never runs for NextAuth's own routes.

Middleware only decides whether a user is signed in. It does not check roles. Role and admin checks happen in route handlers and server code; see [Authorization, Roles and Tools](./authorization-roles-and-tools.md).

## Server-side session helpers

- **`lib/auth/server-session.ts`** (`"use server"`) is the canonical helper. `getServerSession()` calls `auth()`. It returns `null` when there is no `session.user.id`, and it also returns `null`, after logging, if `auth()` throws. Otherwise it returns the session user plus `sub` (copied from the id) and an `email`. The `CognitoSession` shape (`sub`, optional `email`) is used by API routes such as `/api/auth/me` and `/api/auth/user-tools`. It is also used by `requireAdmin` and `withAdminAuth` in `lib/auth/admin-check.ts`. Those two return 401 when there is no session and 403 when the user lacks the `administrator` role.
- **`app/api/auth/me`** returns `{ userId, email }`, 401 when there is no session, and 500 on unexpected errors. **`app/api/auth/user-tools`** returns the user's tools after the same session check.

### Legacy and parallel helpers

Several modules predate the NextAuth migration. They read Cognito or Amplify cookies directly, and nothing in the repository's TypeScript sources imports them at present:

- `lib/auth/jwt-validator.ts` and `lib/auth/server-session-simple.ts` verify a Cognito ID token from `CognitoIdentityServiceProvider.<clientId>.idToken` (or `accessToken`, or an `auth-token` cookie) using `aws-jwt-verify`. They need `NEXT_PUBLIC_COGNITO_USER_POOL_ID` and `NEXT_PUBLIC_COGNITO_CLIENT_ID`, and they return `null` when either is missing.
- `lib/aws/auth.ts` has `getAuthenticatedUser`, which returns a placeholder user. It is not a real identity. It also has `verifyToken`.
- `app/utils/amplifyServerUtils.ts` creates an Amplify server runner from `amplifyConfig`.

Treat `getServerSession` from `lib/auth/server-session.ts` as the only supported way to learn who the user is. These legacy modules do not see the NextAuth `authjs.session-token` cookie.

## Sign-out and cookie clearing

Signing out has to clear two things: the local NextAuth cookies, and the Cognito hosted-UI session. Without the second, `prompt: "login"` aside, Cognito would still hold its own session. Several entry points exist:

| Entry point | Behavior |
| --- | --- |
| `/signout` (public client page) | Immediately sets `window.location.href = '/api/auth/federated-signout'`. It avoids client-side `signOut`. |
| `GET /api/auth/federated-signout` | The main path, and it is a public path. It builds `https://<NEXT_PUBLIC_COGNITO_DOMAIN>/logout?client_id=<NEXT_PUBLIC_COGNITO_CLIENT_ID>&logout_uri=<AUTH_URL>/` and redirects to it. It clears cookies on the redirect response. First it clears any cookie whose name contains `auth`, `session`, `csrf`, `callback`, `pkce`, `state` or `nonce`. Then it clears an explicit list of `authjs.*` and `__Secure-authjs.*` names, including chunked `.0` and `.1` session cookies. If Cognito domain or client id is missing, or on any error, it redirects to `AUTH_URL` (default `http://localhost:3000`) `/`. The logout URI must match the one registered with the Cognito app client (with trailing slash). |
| `GET /api/auth/signout` | Requires a session. It builds the Cognito logout URL from `NEXT_PUBLIC_COGNITO_DOMAIN`, `AUTH_COGNITO_CLIENT_ID` and the request origin. It calls `signOut({ redirect: false })` without awaiting it, then redirects to Cognito. Without a session, it redirects home. |
| `signOutAction` in `app/actions/auth.ts` | A server action with the same idea. It awaits `signOut({ redirect: false })` and then redirects to the Cognito logout URL. |

`/api/auth/signout` is covered by the `/api/auth` public prefix. The matcher also excludes it, so middleware does not guard it. The handler itself decides what to do when there is no session.

### Cookie utilities

`lib/auth/cookie-utils.ts` has helpers for the older Cognito and Amplify cookie names: `CognitoIdentityServiceProvider.*`, `amplify-*`, and legacy `accessToken`, `idToken` and `refreshToken`.

- `getAuthCookiePatterns` returns the regexes for these names.
- `clearAuthCookiesClient` expires matching cookies in the browser across several domains and paths.
- `getCookieClearingHeaders` returns `Set-Cookie` strings for the same names.

These target the pre-NextAuth cookies, not `authjs.*`. The federated sign-out route does its own `authjs.*` clearing and does not call these helpers.

## Configuration

| Variable | Used for |
| --- | --- |
| `AUTH_COGNITO_CLIENT_ID`, `AUTH_COGNITO_CLIENT_SECRET`, `AUTH_COGNITO_ISSUER` | NextAuth Cognito provider. The issuer is `https://cognito-idp.<region>.amazonaws.com/<userPoolId>`. |
| `AUTH_URL` | Base URL, the OAuth `redirect_uri` base, and the sign-out `logout_uri`. |
| `NEXT_PUBLIC_COGNITO_DOMAIN` | Hosted-UI domain for `/logout`. |
| `NEXT_PUBLIC_COGNITO_CLIENT_ID`, `NEXT_PUBLIC_COGNITO_USER_POOL_ID` | Federated sign-out, and the legacy JWT verifier and cookie names. |
| `NODE_ENV` | The cookie `secure` flag. |

`AUTH_SETUP.md` describes setting up the Cognito stack. It uses CDK with a Google OAuth identity provider, a client secret in Secrets Manager, and then copying the stack outputs into `.env.local`. It says the app is configured to require authentication for most routes. NextAuth also expects an `AUTH_SECRET`, which is the standard Auth.js setting and is not set in this code.

## Pitfalls and invariants

- **Auth routes.** This repository has no catch-all route file under `app/api/auth` that re-exports `handlers`. The sign-in redirect and callback URLs assume NextAuth's `/api/auth/*` routes exist, so check how those are served before you change the route layout.
- **Edge compatibility.** Anything that runs in middleware must stay Edge-safe. This is why the `jwt` callback decodes the ID token manually, without verifying its signature. NextAuth has already validated the token during the OIDC exchange, and the decode only happens at sign-in.
- **Tokens live in the session object.** Access, ID and refresh tokens are exposed on the server-side `session`. Be careful not to return the whole session to the browser.
- **Stale cookie constants.** Cookie names are hard-coded in several places, and the sign-out route lists specific `authjs.*` names. If you change `cookies.sessionToken.name` in `auth.ts`, update the clearing lists too.

## Tests

- `__tests__/auth-config.test.ts` tests the callbacks in `authConfig`. It covers token mapping at sign-in, `null` for an expired token, projecting identity and tokens into the session, no identity from missing or expired tokens, and keeping redirects on the app origin.
- `__tests__/middleware-auth.test.ts` tests `handleAuthRequest`. It covers redirecting unauthenticated requests, failing closed for error-only or blank-id sessions, allowing a real user, and allowing public paths.
- `__tests__/server-session.test.ts` tests `getServerSession`. It covers the mapping, `null` without a user id, and `null` plus an error log when `auth()` throws.
