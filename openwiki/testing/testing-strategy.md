---
type: testing guide
title: Testing Strategy
description: How Jest is configured in this Next.js app (jsdom, global mocks, env vars), where tests live, what the current auth, middleware, session, field-mapper and settings-client tests cover, and how to write new tests.
tags: [testing, jest, react-testing-library, mocks, authentication, ci]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:11:49.873Z
sources:
  - id: openwiki-source-7b6be5f0e669bc81a6053061
    resource: repo://__tests__/auth-config.test.ts
  - id: openwiki-source-05472e17244d1211466582cd
    resource: repo://__tests__/field-mapper.test.ts
  - id: openwiki-source-d55eb2763e4ba4f3ecabe28d
    resource: repo://__tests__/middleware-auth.test.ts
  - id: openwiki-source-1fefec517ab59a59d4a1aec6
    resource: repo://__tests__/README.md
  - id: openwiki-source-13247b880207ec955861fc37
    resource: repo://__tests__/server-session.test.ts
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-8fa09f1d4c169090e04b7455
    resource: repo://.jest/setEnvVars.js
  - id: openwiki-source-d6f76767862a8a6ec4a6a8d4
    resource: repo://app/(protected)/admin/settings/_components/settings-client.test.tsx
  - id: openwiki-source-02c1c3e7ce0e117f6c17565e
    resource: repo://infra/package.json
  - id: openwiki-source-3e377e70ea5b3f06875cfeda
    resource: repo://infra/test/infra.test.ts
  - id: openwiki-source-827e7e3d0b1e5569b0a4c3da
    resource: repo://jest.config.js
  - id: openwiki-source-af230db694666199debf29ed
    resource: repo://jest.setup.js
  - id: openwiki-source-e6b0c2d89000a48d203cba43
    resource: repo://lib/auth/server-session.ts
  - id: openwiki-source-9166d99273c429f447e8e564
    resource: repo://middleware.ts
  - id: openwiki-source-8d0295c6c5503432866680c5
    resource: repo://tests/mocks/lucide-react.js
  - id: openwiki-source-f214b2eb93485828caccd650
    resource: repo://tests/mocks/nanoid.js
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:11:49.873Z" }
---

# Testing Strategy

The project uses **Jest 30** with `jest-environment-jsdom` and React Testing Library. Configuration is built with `next/jest`, so TypeScript and JSX are transformed the same way as in the app. Tests run with `bun run test` (`jest`) or `bun run test:watch` (`jest --watch`), as defined in `package.json`. The CI workflow (`.github/workflows/ci.yml`) runs `bun run test` on pull requests, alongside linting, type checking and CDK synthesis. See [Conventions and Quality Gates](../operations/conventions-and-quality-gates.md) for the broader gates.

## Jest setup

[`jest.config.js`](../../jest.config.js) wraps a custom config with `nextJest({ dir: './' })`:

| Setting | Effect |
| --- | --- |
| `testEnvironment: 'jest-environment-jsdom'` | Component tests have a DOM. Server-style modules are tested under jsdom too. |
| `setupFiles: ['.jest/setEnvVars.js']` | Runs before module loading. Sets dummy `NEXTAUTH_URL`, `NEXTAUTH_SECRET`, `RDS_RESOURCE_ARN`, `RDS_SECRET_ARN`, `AWS_REGION`, `NEXT_PUBLIC_*` Cognito pool ids, `S3_BUCKET_NAME` and `NODE_ENV=test`. Modules that read config at import time therefore load without real AWS settings. |
| `setupFilesAfterEnv` | Loads [`jest.setup.js`](../../jest.setup.js) and `tests/setup.ts`. The latter is currently only a placeholder comment. |
| `moduleNameMapper` | Maps `@/…` to the repository root. Maps `lucide-react` to `tests/mocks/lucide-react.js` and `nanoid` to `tests/mocks/nanoid.js`. |
| `transformIgnorePatterns` | Lets `lucide-react` and `nanoid` be transformed even though they sit in `node_modules`. |

### Global mocks in `jest.setup.js`

Every test file gets these without importing anything:

- `@testing-library/jest-dom` matchers, and `TextEncoder`/`TextDecoder` polyfills from Node `util`.
- `next/navigation`: `useRouter` (with `push`, `replace`, `prefetch` as `jest.fn`), `usePathname` returning `/`, `useSearchParams` returning an empty `URLSearchParams`, and `redirect`.
- `next/cache`: `unstable_cache` passes the function through, and `revalidatePath` and `revalidateTag` are `jest.fn`.
- `@/lib/auth/server-session`: `getServerSession` resolves to a fixed `{ sub: 'test-cognito-sub', email: 'test@example.com' }`. Server actions that gate on a session therefore see an authenticated user by default. A test of the real session wrapper must call `jest.unmock` (see below).
- `aws-amplify`: `Amplify.configure` is a no-op.
- A `ResizeObserver` stub (needed by Radix-style UI components under jsdom).

In `tests/mocks/`, `lucide-react.js` is a `Proxy` that returns a component rendering `null` for every icon name. `nanoid.js` exports a `nanoid` that always returns `'mock-id-1234567890'`. IDs are deterministic and icons never need ESM transformation.

## Where tests live

There is no single location. Jest's default `testMatch` finds all of these:

- **`__tests__/`** at the repo root holds the unit tests for libraries and auth plumbing. [`__tests__/README.md`](../../__tests__/README.md) documents the suite. Its coverage-area list is aspirational. It describes areas identified for testing, not tests that exist.
- **Co-located `*.test.tsx`** next to a component. The only current example is `app/(protected)/admin/settings/_components/settings-client.test.tsx`.
- **`infra/test/infra.test.ts`** is the CDK scaffold test. Its body is fully commented out, so it passes trivially. `infra/` has its own `package.json` with a `jest` script and `ts-jest`, but no Jest config, so there is no CDK assertion coverage today. The root Jest run also picks this file up.
- **`tests/`** holds shared infrastructure (`setup.ts`, `mocks/`), not test cases.

`__tests__/example.test.ts` only asserts trivial truths to prove the Jest toolchain works.

## What existing tests cover

### Auth.js configuration (`__tests__/auth-config.test.ts`)

Mocks `next-auth` and `next-auth/providers/cognito` so that importing `@/auth` yields the `authConfig` object without running real Auth.js. The test then calls the configured callbacks directly:

- `jwt` maps a Cognito sign-in (decoding claims from a hand-built `id_token`) into a JWT with `sub`, `email`, `name` from `given_name`, the access, refresh and ID tokens, and `expiresAt` in milliseconds (converted from the account's `expires_at` seconds).
- `jwt` returns `null` for an expired token.
- `session` projects identity and tokens from a valid JWT, and does not set an identity or `accessToken` for an empty or expired token.
- `redirect` keeps the user on the application origin: a relative URL resolves under `baseUrl`, and an external URL falls back to `/dashboard`.

These tests cast callback input through `unknown` because Auth.js's callback types intersect the database and JWT strategies. See [Authentication and Sessions](../architecture/authentication-and-sessions.md) for the design they protect.

### Middleware (`__tests__/middleware-auth.test.ts`)

`@/auth` is mocked so `auth(handler)` returns the handler, and `next/server` is mocked with minimal `NextResponse.next`/`redirect` objects exposing `status` and `headers.get`. The test drives the exported `handleAuthRequest` with fake `{ nextUrl, auth }` requests. It verifies that:

- An unauthenticated protected path gets a 307 redirect to `/api/auth/signin?callbackUrl=%2Fdashboard`.
- The middleware **fails closed**: an `auth` value with an `error` but no user, a user with no `id`, and a user with an empty `id` all redirect.
- A session with a concrete user id passes through, and public paths such as `/api/health` pass without a session.

### Server session (`__tests__/server-session.test.ts`)

Because the global setup mocks `getServerSession`, this file calls `jest.unmock("@/lib/auth/server-session")` and mocks `@/auth` and `@/lib/logger` instead. It checks that a valid Auth.js session maps to the Cognito-shaped object (`sub` and `id` both set), that a session without a user id yields `null`, and that a rejected `auth()` call returns `null` and logs `"Session retrieval failed:"` through `logger.error`.

### Field mapper (`__tests__/field-mapper.test.ts`)

Pure unit tests of `snakeToCamel` and `camelToSnake` from `@/lib/db/field-mapper`: multi-word conversion, single words and empty strings. This is the helper used between database column names and TypeScript properties. See [Data Layer](../architecture/data-layer.md).

### Settings client (`settings-client.test.tsx`)

A React Testing Library test of the admin `SettingsClient` component:

- It mocks `useToast`, replaces `@/actions/db/settings-actions` with a stub (to keep the server-only AWS SDK graph out of a client-component test), and replaces `global.fetch`.
- After filling and submitting the create form, a successful `{ isSuccess: true }` response closes the dialog, and `fetch` is called with `POST /api/admin/settings` and the JSON body (`description` and `category` as `null`, `isSecret: false`).
- A response with `isSuccess: false` leaves the dialog open and the Create button available again.

## Writing new tests

1. **Pick a location.** Library, action or auth logic goes in `__tests__/<name>.test.ts`. A component test is co-located as `<component>.test.tsx`.
2. **Import through `@/`.** The alias is mapped in Jest and matches the app.
3. **Rely on the global mocks, and override deliberately.** Navigation, cache, Amplify and the server session are already mocked. To test the real session wrapper, call `jest.unmock("@/lib/auth/server-session")`. To simulate a different user, use `jest.mock` in the file with a different return value.
4. **Mock at the boundary that keeps the module graph small.** The existing tests mock `@/auth`, `next-auth`, `next/server`, `@/lib/logger`, and the server-actions module. Do this when a module would otherwise pull in server-only code or the AWS SDK, which requires real credentials and network access.
5. **Test pure decision functions directly.** `handleAuthRequest` is exported separately from the `auth(...)`-wrapped default export so it can be tested without the Auth.js runtime. Apply the same split when logic is hard to reach through a framework wrapper.
6. **Assert failure paths.** The auth tests check fail-closed behaviour (missing ids, expired tokens, off-origin redirects), and new security-relevant code should be tested the same way.
7. **Use `waitFor` for async UI**, `jest.clearAllMocks()` in `beforeEach`, and `mockResolvedValueOnce` for `fetch` calls, following the settings client test.
8. **Add new env vars to `.jest/setEnvVars.js`** if code reads them at import time.

Example component test shape:

```tsx
import { render, screen } from '@testing-library/react';
import { MyComponent } from '@/components/my-component';

it('renders the title', () => {
  render(<MyComponent title="Test" />);
  expect(screen.getByText('Test')).toBeInTheDocument();
});
```

## Gaps

There are no tests for server actions, database access, API routes or documents. There are no integration tests, E2E tests or CDK assertions. `__tests__/README.md` lists these as future work. Coverage collection is not configured. Run it with `bun run test -- --coverage`.
