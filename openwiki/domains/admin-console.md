---
type: domain
title: Admin Console
description: How the admin pages (users, roles, tool assignments, settings, navigation) and the /api/admin routes fit together, which access guards protect each layer, and how data flows from client components through API routes and server actions to the database.
tags: [admin, users, roles, tools, settings, navigation, api-routes, authorization]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:11:49.873Z
sources:
  - id: openwiki-source-a4c97f2521fe58d8dd712282
    resource: repo://actions/db/roles-actions.ts
  - id: openwiki-source-d497515c8ae7378c81bb6087
    resource: repo://actions/db/settings-actions.ts
  - id: openwiki-source-4fb33ab7ad122d554870050a
    resource: repo://app/(protected)/admin/navigation/_components/navigation-item-form.tsx
  - id: openwiki-source-b0c23149cb0abf1810413905
    resource: repo://app/(protected)/admin/navigation/_components/navigation-manager.tsx
  - id: openwiki-source-3023678f1417e006ae79fe09
    resource: repo://app/(protected)/admin/navigation/page.tsx
  - id: openwiki-source-c385784d3f990e5454da0d61
    resource: repo://app/(protected)/admin/roles/_components/tool-assignments.tsx
  - id: openwiki-source-b4ccb908a3f4dc33a1b92bc8
    resource: repo://app/(protected)/admin/roles/page.tsx
  - id: openwiki-source-d6f76767862a8a6ec4a6a8d4
    resource: repo://app/(protected)/admin/settings/_components/settings-client.test.tsx
  - id: openwiki-source-8947cca91786c3de8a59cd25
    resource: repo://app/(protected)/admin/settings/_components/settings-client.tsx
  - id: openwiki-source-baa950ad7fff4e4bb7ff6b3a
    resource: repo://app/(protected)/admin/settings/_components/settings-table.tsx
  - id: openwiki-source-1c5d96df7194155c97142a3b
    resource: repo://app/(protected)/admin/users/page.tsx
  - id: openwiki-source-fd5ce0f47c735b419201bf0e
    resource: repo://app/(protected)/users/_components/role-edit-dialog.tsx
  - id: openwiki-source-3a0c259aeadea9e3497f9181
    resource: repo://app/(protected)/users/page.tsx
  - id: openwiki-source-b3a49bd9d53525231290e6e2
    resource: repo://app/api/admin/navigation/route.ts
  - id: openwiki-source-de0e52d6c030c34e76c1fc4a
    resource: repo://app/api/admin/roles/%5BroleId%5D/tools/%5BtoolId%5D/route.ts
  - id: openwiki-source-71f1aa83c3cccfed4fde5fe7
    resource: repo://app/api/admin/roles/route.ts
  - id: openwiki-source-65130f20687a0197297743cc
    resource: repo://app/api/admin/settings/import/route.ts
  - id: openwiki-source-abf8f5e57db63dd05800a931
    resource: repo://app/api/admin/settings/route.ts
  - id: openwiki-source-36e61bacf14bdab673e1ce83
    resource: repo://app/api/admin/settings/test/route.ts
  - id: openwiki-source-eba3b118e82ef4f0d5bf8e8a
    resource: repo://app/api/admin/users/%5BuserId%5D/role/route.ts
  - id: openwiki-source-b3526dda0b9e86541a0d5aa2
    resource: repo://app/api/admin/users/%5BuserId%5D/route.ts
  - id: openwiki-source-5ba0fc15c2105203e8417cf0
    resource: repo://app/api/admin/users/route.ts
  - id: openwiki-source-cdca765d5c734bc28090d51d
    resource: repo://app/api/users/promote/route.ts
  - id: openwiki-source-1e01375cdbb2a0e08c8bc542
    resource: repo://app/api/users/role/route.ts
  - id: openwiki-source-7a591305b8c023291acf58b9
    resource: repo://components/features/users-client.tsx
  - id: openwiki-source-be8d02d42f3173288417043f
    resource: repo://lib/auth/admin-check.ts
  - id: openwiki-source-d523ace424534fea1056d26f
    resource: repo://lib/auth/role-helpers.ts
  - id: openwiki-source-634ab3028e7034b380a8cdde
    resource: repo://lib/db/data-api-adapter.ts
  - id: openwiki-source-f95c8c0860d320891c9861d1
    resource: repo://lib/settings-manager.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:11:49.873Z" }
---

# Admin Console

The admin console is the set of administrator-only screens for managing who can use the app and how it is configured. It has four areas:

- **Users and role assignment.** Two parallel implementations exist, described below.
- **Roles and tool assignments.** Roles are created and edited here, and tools are granted to roles.
- **System settings.** Key/value configuration and API keys, with secret masking.
- **Navigation.** The editor for the sidebar menu tree.

The authorization model behind these screens (tables, helper functions, role names) is in [Authorization: Roles and Tools](../architecture/authorization-roles-and-tools.md). How navigation rows reach end users is in [Navigation System](./navigation-system.md). How stored settings are consumed elsewhere is in [Settings and Configuration](../concepts/settings-and-configuration.md). This page covers the admin surface itself.

## Layout of the surface

| Area | Page | Main client components | Backend |
| --- | --- | --- | --- |
| Users (API-driven) | `app/(protected)/admin/users/page.tsx` | `components/features/users-client.tsx`, `components/user/users-table.tsx` | `/api/admin/users`, `/api/admin/users/[userId]`, `/api/admin/users/[userId]/role` |
| Users (action-driven) | `app/(protected)/users/page.tsx` | `users/_components/users-table.tsx`, `role-edit-dialog.tsx` | `actions/db/roles-actions.ts` |
| Roles and tools | `app/(protected)/admin/roles/page.tsx` | `roles-table.tsx`, `role-form.tsx`, `tool-assignments.tsx` | `/api/admin/roles`, `/api/admin/roles/[roleId]`, `/api/admin/roles/[roleId]/tools[/toolId]` |
| Settings | `app/(protected)/admin/settings/page.tsx` | `settings-client.tsx`, `settings-table.tsx`, `settings-form.tsx` | `/api/admin/settings` (plus `/import` and `/test`), `actions/db/settings-actions.ts` |
| Navigation | `app/(protected)/admin/navigation/page.tsx` | `navigation-manager.tsx`, `navigation-item.tsx`, `navigation-item-form.tsx` | `/api/admin/navigation`, `/api/admin/navigation/[id]`, `/api/admin/tools`, `/api/admin/roles` |

Both `app/(protected)/admin/layout.tsx` and `app/(protected)/users/layout.tsx` wrap their pages with the shared `NavbarNested` sidebar. The admin layout also sets `dynamic = 'force-dynamic'` so these authenticated pages are never statically generated. It does no authorization.

## Two layers of access control

The edge middleware only checks that a session exists. All admin authorization is enforced in server code, in two different ways depending on the entry point.

```mermaid
flowchart TD
    A["Admin page request"] --> B["page.tsx calls requireRole administrator"]
    B -->|"no user"| C["redirect to /"]
    B -->|"not admin"| D["redirect to /dashboard"]
    B -->|"admin"| E["Render page and client component"]
    E --> F["fetch /api/admin/..."]
    F --> G["requireAdmin in route handler"]
    G -->|"no session"| H["401 Unauthorized"]
    G -->|"not admin"| I["403 Forbidden"]
    G -->|"admin"| J["data-api-adapter SQL"]
```

Caption: the page guard controls navigation, and the route guard controls data. Each is checked independently.

- **Page guard.** `requireRole("administrator")` from `lib/auth/role-helpers.ts` resolves the current user through `getCurrentUserAction`. It redirects to `/` when there is no user and to `/dashboard` when none of the listed role names match. The match is an exact, case-sensitive comparison against the user's role names. The users, roles and settings admin pages call it.
- **Route guard.** Every handler in `app/api/admin/**` calls `requireAdmin()` from `lib/auth/admin-check.ts` first and returns its response if it is non-null. The responses are 401 without a session, 403 for non-admins, and 500 with `Authorization check failed` on an unexpected error. `withAdminAuth` is a wrapper with the same effect, but the existing routes call `requireAdmin()` directly.
- **Action guard.** Server actions repeat their own checks and return `{ isSuccess: false, message }` instead of redirecting or throwing. The settings actions use `hasRole("administrator")`. The role actions in `roles-actions.ts` use `hasRole('Administrator')`.

Things to know when changing this guard model:

- **Navigation page has no page guard.** `admin/navigation/page.tsx` renders `NavigationManager` without `requireRole`. A non-admin who opens the URL sees the shell, but every fetch it makes hits `/api/admin/navigation` and is rejected with 401 or 403. Add `requireRole("administrator")` there if the page itself should redirect.
- **Role-name spelling differs by layer.** The seeded role is `Administrator`. `requireAdmin`, the admin pages and the settings actions check lowercase `administrator`. `roles-actions.ts` (the `/users` page) checks `Administrator`. Matching is case-sensitive, so the two sets of guards cannot both succeed against a single role row. This is also covered in the authorization page. Confirm the spelling against the actual `roles` rows before relying on either path.
- **`/api/users/*` is separate.** `app/api/users/role` and `app/api/users/promote` are not under `/api/admin`. They do their own session check and `hasRole('administrator')` check, so they are an additional entry point for changing roles.

## Users and role assignment

There are two independent flows for changing a user's roles. They have different semantics.

### API-driven page: `/admin/users`

`admin/users/page.tsx` guards the request and renders the client-only `UsersClient`.

1. On mount it fetches `GET /api/admin/users` with an `AbortController`. It maps 401, 403 and other non-OK statuses to specific toast messages, and ignores aborted requests.
2. The route calls `getUsers()` and `getUserRoles()` from `lib/db/data-api-adapter.ts`. It groups role names by user id and returns each user with `role` (the first role name, or an empty string) and `roles` (all names). The UI therefore shows a single role per user.
3. A role change in `UsersTable` calls `PUT /api/admin/users/[userId]/role` with `{ role }`. The body is validated with `updateUserRoleSchema` (a non-empty string). The route parses the id, and a non-numeric id gives 400.
4. `updateUserRole(userId, roleName)` looks the role up by name and throws if it does not exist. It then runs `DELETE FROM user_roles WHERE user_id` and `INSERT` in a single `executeTransaction`. This is a **replace-with-one-role** operation. A user who had several roles ends with exactly one.
5. Delete goes through a confirm dialog to `DELETE /api/admin/users/[userId]`, which calls `deleteUser`. That function is a hard `DELETE FROM users ... RETURNING *`, with no soft-delete column. A missing user returns 404, and a non-numeric id is passed through `parseInt` without a separate check. A code comment notes that the Cognito account is not deleted.
6. `GET`, `POST`, `PUT` and `DELETE ?id=` on `/api/admin/users` also exist. They are a user CRUD API. `createUser` upserts on `cognito_sub`. The admin page UI itself uses only the list endpoint and the per-user routes.
7. `GET /api/admin/users/[userId]/details` returns a Clerk-shaped payload (`firstName`, `lastName`, `emailAddresses[]`) read from the `users` table.

The client UI hard-codes the role choices `student`, `staff` and `administrator` in `components/user/users-table.tsx`. If the `roles` table has no matching names, the role update fails with a 500 that carries the `Role '...' not found` message.

Client state updates are optimistic in the sense that the table is updated locally after an OK response. `UsersClient` passes an empty `currentUserId`, so this page does not block self-edits.

### Action-driven page: `/users`

`app/(protected)/users/page.tsx` has no `requireRole` call. It calls `getUsersWithRolesAction()` and `getRolesAction()` from `actions/db/roles-actions.ts` in parallel. If either fails (not logged in, or not admin), it renders an inline "Access Denied" card instead of redirecting.

- `getUsersWithRolesAction` left-joins `users`, `user_roles` and `roles`, excludes rows with `deleted_at IS NOT NULL`, and groups rows into users with a `roles[]` array.
- `UsersTable` lists name, email, role badges, last sign-in and created date. The pencil button opens `RoleEditDialog`, a checkbox list of all roles.
- Submitting calls `updateUserRolesAction(userId, roleIds)` directly as a server action. It requires a current user and the admin role. It refuses when an admin tries to drop their own `Administrator` role. Otherwise it runs `BEGIN`, `DELETE FROM user_roles`, one `INSERT` per role id, then `COMMIT`, with `ROLLBACK` on error. Unlike the API flow, **this supports several roles per user**.
- The dialog disables submit when no role is selected, and calls `router.refresh()` on success.

`actions/db/users-actions.ts` exposes `getUsersAction`, a lightweight listing of id, name and email for selection dropdowns. It requires a signed-in user but not an admin, because it is not an admin screen.

Note that `/admin/users` uses `user_roles` through the single-role adapter, while `/users` uses the multi-role action. Both write to the same table, so whichever runs last wins.

## Roles and tool assignments

`admin/roles/page.tsx` guards, then loads `getRoles()` and `getTools()` from the adapter in parallel on the server and passes them as props to `RolesTable`. `getTools()` returns only `is_active = true` tools.

- `RolesTable` is a sortable `@tanstack/react-table` table with edit, manage-tools and delete buttons. The delete button is disabled for `is_system` roles, and the handler also toasts "Cannot delete system roles" on a click.
- `RoleForm` (react-hook-form with zod) posts to `/api/admin/roles` for create or `PUT /api/admin/roles/[roleId]` for edit. It then calls `router.refresh()`. A delete reloads the whole page with `window.location.reload()`.
- `ToolAssignments` loads the role's grants with `GET /api/admin/roles/[roleId]/tools` on mount. It toggles a grant with `POST` or `DELETE` on `/api/admin/roles/[roleId]/tools/[toolId]` and updates local state when the response has `success: true`. Access changes apply on the next request, because permissions are queried live, not cached.
- `updateRole` and `deleteRole` filter `WHERE ... is_system = false`. They throw `Role not found or is a system role` when nothing matches, and the route returns that as a 500 `{ error }`. `assignToolToRole` is idempotent: it checks for an existing row first.

Response envelopes are not uniform across these routes. `GET /api/admin/roles` and `GET /api/admin/tools` return `{ isSuccess, data }`. The role mutations return `{ role }` or `{ success }`, and report errors as `{ error }`. Client code must read the envelope for the specific route.

## Settings

`admin/settings/page.tsx` guards, then loads `getSettingsAction()` on the server and hands the result to `SettingsClient`. The client groups settings by `category` into tabs (`ai_providers`, `storage`, `external_services`, and an `uncategorized` tab labelled "Other").

```mermaid
sequenceDiagram
    participant UI as SettingsClient
    participant API as /api/admin/settings
    participant ACT as settings-actions
    participant DB as settings table
    participant CACHE as settings-manager cache
    UI->>API: POST key value category isSecret
    API->>API: requireAdmin
    API->>ACT: upsertSettingAction
    ACT->>ACT: hasRole administrator
    ACT->>DB: UPDATE or INSERT
    ACT->>CACHE: revalidateSettingsCache
    ACT-->>API: masked setting
    API-->>UI: isSuccess and data
```

Caption: saving a setting passes both the route guard and the action guard, then invalidates the in-process settings cache.

Behaviours that matter:

- **Secret masking.** Every read (`getSettingsAction` and the `RETURNING` clauses of upserts) replaces the value with `••••••••` when `is_secret` is true, and exposes a `hasValue` flag. The plaintext of a secret is only available through `getSettingActualValueAction`, an admin-checked server action that `SettingsTable` calls directly when a user reveals or copies a secret.
- **Keep-existing-secret rule.** When `upsertSettingAction` updates an existing secret setting with an empty value, it leaves the stored value untouched and updates only description, category and the secret flag. That lets the form re-save a masked row without wiping it.
- **Cache invalidation.** Upserts and deletes call `revalidateSettingsCache()` from `lib/settings-manager.ts`. It clears the in-process cache (a 5 minute TTL map) and the S3 client cache. Because the cache is per server process, other instances may serve stale values for up to the TTL. `getSetting` falls back to `process.env` when the database has no value.
- **Import from environment.** `POST /api/admin/settings/import` walks a fixed allow-list (`IMPORTABLE_SETTINGS`: Azure OpenAI, Bedrock, Google, OpenAI and Latimer keys, S3 and AWS region, and the GitHub issue token) and upserts each one that is set in `process.env`, with preset category, description and secret flag. It returns counts and per-key errors. Adding a new importable key means adding an entry to that list.
- **Connection test.** `POST /api/admin/settings/test` calls `testSettingConnectionAction`, but every branch is a stub that returns a "not yet implemented" or "not available" success message. A passing test does not verify credentials.
- **Delete** goes through `DELETE /api/admin/settings?key=` with a 400 when the key is missing.
- **Double check.** Routes call `requireAdmin()`, and the actions check the admin role again. A route can therefore return `200` with an `{ isSuccess: false }` body from the action. `SettingsClient` treats a non-OK status and `isSuccess: false` both as errors.

A jest test, `settings-client.test.tsx`, covers the client form: the modal closes after a successful `POST /api/admin/settings` and stays open when the response has `isSuccess: false`. It mocks `settings-actions` to keep the server-only AWS SDK out of the test.

## Navigation editor

`NavigationManager` fetches `GET /api/admin/navigation`, which calls `getNavigationItems(false)` and so includes inactive items (unlike the user-facing menu). It builds the tree client-side from `parentId` and `position`.

- **Reorder.** It uses `@dnd-kit` with an 8 px activation distance. A drop is accepted only between siblings with the same `parentId`. It then sends one `PATCH /api/admin/navigation` per sibling with `position = index * 10`, re-fetches the list, and reverts the optimistic list on failure.
- **Create or edit.** `NavigationItemForm` validates with zod. The type is `link`, `section` or `page`, and a link needs a URL. For `page` items, the link is derived as `/page/<slug>` from the label with `generateToolIdentifier`. On open it loads candidate parents, tools (`/api/admin/tools`) and roles (`/api/admin/roles`). Sections are top-level only, pages can sit under sections, and links under sections or pages.
- **Upsert semantics.** `POST /api/admin/navigation` requires `label`, `icon` and `type` (400 otherwise). If the body has an `id` that exists in the table, it updates. If the id does not exist, it falls through and creates a new row. The create path writes `tool_id` and `requires_role` but does not write the `tool_identifier` column.
- **Delete.** `DELETE /api/admin/navigation/[id]` calls `deleteNavigationItem`.

The end-user menu filters items by `tool_id` and the user's tools, as described in [Navigation System](./navigation-system.md). The admin form therefore writes the column the filter reads.

## Data flow summary

```mermaid
flowchart LR
    P["Server page"] -->|"props"| C["Client component"]
    C -->|"fetch JSON"| R["app/api/admin route"]
    C -->|"server action call"| S["actions/db"]
    R --> G["requireAdmin"]
    S --> H["hasRole check"]
    G --> D["lib/db/data-api-adapter"]
    H --> D
    D --> Q["RDS Data API SQL"]
```

Caption: pages seed client components with server-fetched data, and the clients mutate through either REST routes or server actions. Both end in the Data API adapter.

Common conventions across the surface:

- Route handlers create a request id and logger (`generateRequestId`, `createLogger`) and log guard failures. Settings routes use `withErrorHandling` instead.
- Most mutations are followed by a refetch or local state patch, not by a cache. No admin data is cached, apart from the settings value cache.
- Errors reach the user as toasts. Raw server error messages are sometimes forwarded (for example role-not-found), so avoid putting sensitive detail in thrown errors.

## Extending

- **New admin page:** put it under `app/(protected)/admin/`, call `requireRole("administrator")` in `page.tsx`, and keep data access in `/api/admin/*` routes that call `requireAdmin()` first. Add a `navigation_items` row, through the navigation editor, so it appears in the menu.
- **New admin API route:** call `requireAdmin()` before any other work and return its response if it is non-null. Use `generateRequestId` and `createLogger` for consistency.
- **New importable setting:** add it to `IMPORTABLE_SETTINGS` and mark `isSecret` correctly, since that decides masking.
- **Multiple roles:** use the `roles-actions.ts` path. The `updateUserRole` adapter function always leaves one role.

## Gaps and cautions

- Role-name casing (`Administrator` against `administrator`) is inconsistent between guards, as described above.
- The `/admin/users` delete is a hard delete, with no Cognito cleanup.
- The settings connection test is not implemented.
- No tests cover the admin API routes, role actions or navigation editor. The only admin test found is `settings-client.test.tsx`.
