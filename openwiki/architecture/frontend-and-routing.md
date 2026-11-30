---
type: architecture
title: Frontend and Routing
description: How the Next.js App Router is organized (public vs protected route groups, per-domain pages with _components, the dynamic /page/[pageId] navigation pages), how components/ is split, and how shadcn/ui and Tailwind are configured.
tags: [frontend, routing, app-router, nextjs, shadcn, tailwind, navigation]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:11:49.873Z
sources:
  - id: openwiki-source-3bf390fad23075f8d4f98b63
    resource: repo://app/(protected)/admin/layout.tsx
  - id: openwiki-source-b4ccb908a3f4dc33a1b92bc8
    resource: repo://app/(protected)/admin/roles/page.tsx
  - id: openwiki-source-1c5d96df7194155c97142a3b
    resource: repo://app/(protected)/admin/users/page.tsx
  - id: openwiki-source-09e8a219a12148623c4d66a6
    resource: repo://app/(protected)/dashboard/layout.tsx
  - id: openwiki-source-f00c69680d7136cf42536f30
    resource: repo://app/(protected)/interventions/_components/interventions-table.tsx
  - id: openwiki-source-87f48d942897d22c1e1e63b3
    resource: repo://app/(protected)/layout.tsx
  - id: openwiki-source-4b4de48bda0b614962b567df
    resource: repo://app/(protected)/page/%5BpageId%5D/layout.tsx
  - id: openwiki-source-1a3c12e61e6b5c554ccbaf77
    resource: repo://app/(protected)/page/%5BpageId%5D/page.tsx
  - id: openwiki-source-31ec515fe3d791181326819d
    resource: repo://app/(protected)/students/%5Bid%5D/page.tsx
  - id: openwiki-source-62a634c0a2d2fb845a2d7426
    resource: repo://app/(protected)/students/layout.tsx
  - id: openwiki-source-b2d8ea87ca4eaa468498620f
    resource: repo://app/(protected)/students/page.tsx
  - id: openwiki-source-3a0c259aeadea9e3497f9181
    resource: repo://app/(protected)/users/page.tsx
  - id: openwiki-source-a51a46bba4ff646eb914c57c
    resource: repo://app/(public)/page.tsx
  - id: openwiki-source-ed3b97e925f974b9cf6a299e
    resource: repo://app/(public)/signout/page.tsx
  - id: openwiki-source-55e1b3f2a71369219b8f901a
    resource: repo://app/api/navigation/route.ts
  - id: openwiki-source-9f4bb955ff4b1a8ac130e5cd
    resource: repo://app/globals.css
  - id: openwiki-source-850cd942fe1e04537aa0d1df
    resource: repo://app/layout.tsx
  - id: openwiki-source-6ae244f79c5e27a2b1f08014
    resource: repo://components.json
  - id: openwiki-source-f1676978ec538b55b7820fc3
    resource: repo://components/auth/user-provider.tsx
  - id: openwiki-source-6e594c91d731b4b84a64dc4d
    resource: repo://components/auth/with-role-check.tsx
  - id: openwiki-source-ead3ad444cfd3a4bef2e019e
    resource: repo://components/auth/with-role.tsx
  - id: openwiki-source-3beacaa9930bf81957a5b773
    resource: repo://components/layout/global-header.tsx
  - id: openwiki-source-23720aa4da3eb4daf9652c3a
    resource: repo://components/navigation/icon-map.ts
  - id: openwiki-source-abdd59a3ed6bd632aa7c78e0
    resource: repo://components/navigation/navbar-links-group.tsx
  - id: openwiki-source-709a1b8310d4fcac5f41ff90
    resource: repo://components/navigation/navbar-nested.tsx
  - id: openwiki-source-3ce253225395c13a7aa7188d
    resource: repo://components/ui/index.ts
  - id: openwiki-source-0aab89e251817aebfb1b8d58
    resource: repo://components/utilities/session-provider.tsx
  - id: openwiki-source-9166d99273c429f447e8e564
    resource: repo://middleware.ts
  - id: openwiki-source-1d42cf5eaa38a60f3f82dc05
    resource: repo://next.config.mjs
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-8da81a2fde84a0a26486d778
    resource: repo://tailwind.config.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:11:49.873Z" }
---

# Frontend and Routing

The UI is a Next.js 15 App Router application (`next` 15.5.x, Tailwind 4). Everything lives under `app/` (routes, route handlers, server actions glue) and `components/` (shared React components). For the wider picture see [System Overview](./system-overview.md); for how sidebar data is stored and filtered see [Navigation System](../domains/navigation-system.md); for the step-by-step recipe to add a page see [Adding a Feature](../workflows/adding-a-feature.md).

## Route layout at a glance

```
app/
  layout.tsx            root: globals.css, SessionProvider, GlobalHeader, sonner Toaster
  (public)/             landing page "/" and "/signout"
  (protected)/          every authenticated screen (wrapped in UserProvider)
    dashboard/ students/ programs/ interventions/ users/ admin/ page/[pageId]/ ...
  auth/error/           NextAuth error page (outside both groups)
  api/                  route handlers (navigation, admin, auth, health, ...)
```

Route groups (`(public)`, `(protected)`) do not appear in URLs; they exist only to attach different layouts to different parts of the tree.

### Root layout

`app/layout.tsx` wraps every page in `AuthSessionProvider` (a thin client wrapper around NextAuth's `SessionProvider`), renders the fixed `GlobalHeader` on every route, and mounts the `sonner` `Toaster`. It also applies the `fontSans` CSS variable and `bg-background` classes to `<body>`. Because the header is in the root layout, it appears on the landing page and signed-out screens too.

### `(public)` group

Holds only `app/(public)/page.tsx` (the landing page at `/`) and `app/(public)/signout/page.tsx`.

- The landing page is a client component that reads the NextAuth session with `useSession`. If the status is `authenticated` it pushes to `callbackUrl` (default `/dashboard`) after a 100 ms delay, giving a sign-out time to complete. Otherwise it shows a "Sign In with Cognito" button linking to `/api/auth/signin?callbackUrl=...`.
- `/signout` simply sets `window.location.href` to `/api/auth/federated-signout`, deliberately avoiding client-side `signOut`.

### `(protected)` group

`app/(protected)/layout.tsx` is a client layout that only wraps children in `UserProvider` (`components/auth/user-provider.tsx`). `UserProvider` calls `getCurrentUserAction()` once on mount and exposes `{ user, roles, loading }` via `useUser()`; `useUser` throws if used outside the provider.

Note that the group layout does **not** render the sidebar or enforce anything itself. Two separate mechanisms do that:

1. **Authentication** is enforced in `middleware.ts`. It wraps NextAuth's `auth()`, lets through an explicit `PUBLIC_PATHS` list (`/`, `/signout`, `/api/auth`, `/api/public`, `/api/health`, `/api/ping`, `/auth/error`) plus `_next`/static assets, and redirects any other request without a session user id to `/api/auth/signin?callbackUrl=<pathname>`. A new public route must therefore be added to `PUBLIC_PATHS`, not just placed in `(public)`.
2. **Authorization** is per-page. Server pages call helpers such as `requireRole("administrator")` (e.g. `admin/roles/page.tsx`), or render an "Access Denied" card when the actions they call fail (`users/page.tsx`). The client-side `WithRoleCheck` component and `withRole` HOC in `components/auth/` can gate UI using `useUser()` roles and redirect, but they are client-side conveniences, not security boundaries.

### Per-domain page structure

Each domain folder follows the same shape:

| Path | Role |
| --- | --- |
| `<domain>/layout.tsx` | Sidebar shell (see below) |
| `<domain>/page.tsx` | List page, usually an async server component that calls server actions (`@/actions/db/...`) in `Promise.all`, then passes data to a table |
| `<domain>/new/page.tsx` | Create form |
| `<domain>/[id]/page.tsx` | Detail view; awaits `params` (a Promise in Next 15), `notFound()` on a non-numeric id or failed lookup |
| `<domain>/[id]/edit/page.tsx` | Edit form |
| `<domain>/_components/` | Private, domain-specific client components (`*-table.tsx`, `*-form.tsx`, dialogs) |

The `_components` underscore prefix makes the folder private to routing, so nothing in it becomes a URL. Domains following this pattern: `students`, `programs`, `interventions` (plus `documents-tab.tsx`), `users` (`users-table`, `role-edit-dialog`), and under `admin/`: `navigation`, `roles`, `settings` (which has the one colocated component test, `settings-client.test.tsx`). List pages that must not be statically prerendered export `dynamic = 'force-dynamic'` (e.g. `students/page.tsx`, `users/page.tsx`, and the whole `admin/layout.tsx`).

### Sidebar layouts are per-section, not global

Sidebar presence is decided by whether a segment has its own layout. `dashboard`, `students`, `programs`, `interventions`, `users`, `admin` and `page/[pageId]` each define a near-identical layout: `flex min-h-screen pt-14` (clearing the fixed 3.5rem header), `<NavbarNested />`, and a `<main className="flex-1 lg:pl-[68px]">` that leaves room for the collapsed 68 px rail. Pages without such a layout (`calendar`, `reports`, `schools`, `settings`, `test-user`) render under only the global header, with no sidebar. When adding a new section that should show navigation, copy one of these layouts.

### Dynamic navigation pages: `/page/[pageId]`

`app/(protected)/page/[pageId]/page.tsx` renders a "landing page" assembled from data rather than code:

1. It awaits `params.pageId` and builds the link `/page/<pageId>`.
2. It queries `navigation_items` through `executeSQL` for a row with that `link` and `type = 'page'`; no match calls `notFound()`.
3. It loads child rows (`type = 'link'`, `is_active = true`, ordered by `position`) whose `parent_id` is the page's id.
4. It renders the page label and description, plus a responsive card grid linking to each child's `link`, or a "No tools assigned to this page." empty state.

Any failure in the try block is logged and also resolved to `notFound()`. The accompanying layout is the same sidebar shell. Note this page lookup does not itself apply tool-permission filtering; the per-user filter is applied in `/api/navigation`, which feeds the sidebar.

## Sidebar: `components/navigation`

```mermaid
sequenceDiagram
    participant L as Section layout
    participant N as NavbarNested
    participant A as GET api/navigation
    participant G as LinksGroup
    L->>N: render sidebar
    N->>A: fetch on mount
    A-->>N: items filtered by user tools
    N->>N: group by parent_id, sort by position
    N->>G: one LinksGroup per top-level item
    G-->>N: link, dropdown, or page card list
```

Caption: the sidebar loads its items client-side from the permission-filtered navigation API and groups them into top-level entries.

- `NavbarNested` is a fixed, `lg`-and-up-only (`hidden lg:flex`) `framer-motion` rail that animates between 68 px (collapsed) and 300 px (expanded) on mouse enter/leave. It fetches `/api/navigation` once on mount; on failure or `isSuccess: false` it logs and shows an empty list.
- It treats items with `parent_id === null` as top-level, attaches children by `parent_id`, and sorts top-level entries by `position`. For items of `type: 'page'` with no stored `link`, it falls back to `/page/<id>`.
- `LinksGroup` renders each entry as a direct link, a collapsible dropdown, or (for `type: 'page'` parents) a list of descriptive cards.
- The `icon` column is a string key resolved through `iconMap` in `components/navigation/icon-map.ts` (Tabler icons); unknown names fall back to `IconHome`. To add an icon, import it from `@tabler/icons-react` and add it to `iconMap` there. Note that `docs/navigation.md` still says the map lives in `navbar-nested.tsx`; the code has since moved it to `icon-map.ts`.
- `/api/navigation` requires a session (401 otherwise), returns 500 if Data API env vars (`RDS_RESOURCE_ARN`, `RDS_SECRET_ARN`, region) are missing, and drops items whose `toolId` maps to a tool identifier the user does not hold. Items without a `toolId` are visible to everyone.

## `components/` organization

| Folder | Contents |
| --- | --- |
| `ui/` | shadcn/ui primitives (button, card, dialog, table, form, select, toast, ...) plus a few project-specific ones (`markdown`, `pdf-upload-button`, `wizard-steps`). `ui/index.ts` is a barrel re-export kept "required for AWS Amplify module resolution" |
| `layout/` | `global-header.tsx`: fixed top bar with logo, search box, icon buttons, a bug-report popover that files a GitHub issue through `createGithubIssueAction` (attaching page URL, user agent and other debug metadata), and `UserButton` |
| `navigation/` | `navbar-nested`, `navbar-links-group`, `icon-map` |
| `auth/` | `user-provider` (context), `with-role`, `with-role-check` |
| `user/` | `user-button`, role form/select, users table |
| `features/` | Larger feature-level pieces (`users-client` used by `admin/users/page.tsx`, `faq`, `features-cards`) |
| `utilities/` | Providers and infrastructure: `session-provider`, `amplify-provider`, `error-boundary` |
| `error-boundary.tsx` | Class `ErrorBoundary` that logs through `lib/logger` and renders a fallback with reset |

Rule of thumb: components used by one route live in that route's `_components/`; components shared across routes go in `components/`.

## shadcn/ui and Tailwind setup

- `components.json` configures shadcn with the `new-york` style, `rsc: true`, `tsx: true`, base color `slate`, CSS variables enabled, `tailwind.config.ts` and `app/globals.css` as targets, and aliases `@/components` and `@/lib/utils`. New primitives are added to `components/ui/`; remember to export them from `ui/index.ts`.
- `app/globals.css` starts with `@import "tailwindcss"` and `@config "../tailwind.config.ts"` (Tailwind 4 loading a legacy JS config). It defines the HSL design tokens (`--background`, `--primary`, `--radius`, ...) in `:root` with a `.dark` override, using a custom coastal palette. `tailwind.config.ts` maps those variables to semantic colors (`bg-background`, `text-muted-foreground`, `primary`, `destructive`, ...), enables `darkMode: "class"`, sets container defaults, and registers `accordion-down/up` keyframes and the `tailwindcss-animate` plugin. Content globs cover `pages`, `components`, `app` and `src`.
- Class composition goes through `cn()` from `lib/utils` (clsx plus tailwind-merge). The font is injected as `--font-sans` from `lib/fonts`.
- The dark-mode toggle button in the header is currently only a placeholder icon; the `.dark` tokens exist but nothing in the header wires a switch.

## `next.config.mjs`

- `output: 'standalone'` for AWS Amplify hosting.
- `images.remotePatterns` allows only `avatars.githubusercontent.com` and `lh3.googleusercontent.com`.
- `transpilePackages` lists several Radix and styling utility packages; `serverExternalPackages` keeps `mammoth` and `pdf-parse` (document parsing) out of the bundle.
- `experimental.serverActions.bodySizeLimit` is `100mb`, supporting document uploads through server actions.
- A webpack hook aliases `@`, `~`, `@/components` and `@/components/ui` to the repo root, again to make path resolution reliable on Amplify.

## Failure modes and gotchas

- An unauthenticated request to a protected path is redirected at the middleware before any page code runs; the sidebar API additionally returns 401 on its own.
- `UserProvider` fetches once on mount and has no refresh; consumers see `loading: true` first, so gate on `loading` before reading `user`.
- Pages without a sidebar layout are easy to create by accident; check the nearest layout when a new route "loses" its navigation.
- Dynamic `/page/[pageId]` pages need a `navigation_items` row of `type = 'page'` whose `link` equals `/page/<pageId>`; otherwise they 404.
- Detail routes await `params` because it is a Promise in Next 15.
