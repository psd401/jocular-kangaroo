---
type: architecture
title: "Authorization: Roles and Tools"
description: How the app maps users to roles and roles to tools (users, user_roles, role_tools, tools), the helpers that check them (hasToolAccess, requireToolAccess, requireRole, requireAdmin), how navigation items link to tools, and where pages, server actions and API routes enforce access.
tags: [authorization, roles, tools, rbac, navigation, admin, server-actions]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:11:49.873Z
sources:
  - id: openwiki-source-03f9da4fd530a6b534a74727
    resource: repo://actions/db/get-current-user-action.ts
  - id: openwiki-source-802ca9af6046e0eb17eecbd4
    resource: repo://actions/db/intervention-programs-actions.ts
  - id: openwiki-source-c694d995079212d965a5ac14
    resource: repo://actions/db/interventions-actions.ts
  - id: openwiki-source-a4c97f2521fe58d8dd712282
    resource: repo://actions/db/roles-actions.ts
  - id: openwiki-source-1f2dac74af5495e0ff2029d6
    resource: repo://actions/db/students-actions.ts
  - id: openwiki-source-3bf390fad23075f8d4f98b63
    resource: repo://app/(protected)/admin/layout.tsx
  - id: openwiki-source-b4ccb908a3f4dc33a1b92bc8
    resource: repo://app/(protected)/admin/roles/page.tsx
  - id: openwiki-source-9752705b2b49ade0cf269221
    resource: repo://app/(protected)/schools/page.tsx
  - id: openwiki-source-d17c43d3964bfbbafd72e94b
    resource: repo://app/api/admin/roles/%5BroleId%5D/route.ts
  - id: openwiki-source-de0e52d6c030c34e76c1fc4a
    resource: repo://app/api/admin/roles/%5BroleId%5D/tools/%5BtoolId%5D/route.ts
  - id: openwiki-source-7758803a0a76b036e929d23c
    resource: repo://app/api/admin/roles/%5BroleId%5D/tools/route.ts
  - id: openwiki-source-71f1aa83c3cccfed4fde5fe7
    resource: repo://app/api/admin/roles/route.ts
  - id: openwiki-source-55e1b3f2a71369219b8f901a
    resource: repo://app/api/navigation/route.ts
  - id: openwiki-source-591ec619e0b2dcbc67aee4a0
    resource: repo://infra/database/schema/002-tables.sql
  - id: openwiki-source-ef8e28861e5fd42c923f3530
    resource: repo://infra/database/schema/005-initial-data.sql
  - id: openwiki-source-0172b45ab94b03c75118aa97
    resource: repo://infra/database/schema/009-intervention-tools.sql
  - id: openwiki-source-a7aeefa0cda5d77220a14cd4
    resource: repo://infra/database/schema/010-navigation-tool-link.sql
  - id: openwiki-source-be8d02d42f3173288417043f
    resource: repo://lib/auth/admin-check.ts
  - id: openwiki-source-d523ace424534fea1056d26f
    resource: repo://lib/auth/role-helpers.ts
  - id: openwiki-source-cf7913a70aae40c94c6a11ba
    resource: repo://lib/auth/tool-helpers.ts
  - id: openwiki-source-634ab3028e7034b380a8cdde
    resource: repo://lib/db/data-api-adapter.ts
  - id: openwiki-source-9166d99273c429f447e8e564
    resource: repo://middleware.ts
  - id: openwiki-source-332d01f75f1145e9c6107e5e
    resource: repo://utils/roles.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:11:49.873Z" }
---

# Authorization: Roles and Tools

Authorization sits on top of authentication. [Authentication and Sessions](authentication-and-sessions.md) establishes who the caller is, as a Cognito `sub` in the session. This page covers what that caller may do. The model is two-layered:

- **Roles** are coarse identities, such as `Administrator`, `Teacher` and `Counselor`. They gate admin-only surfaces.
- **Tools** are feature identifiers, such as `students`, `interventions` and `programs`. They gate everyday feature access. A user reaches a tool only through a role that has been granted it.

The edge `middleware.ts` only checks that a session user exists, and it keeps a short list of public paths. It does no role or tool checks. Every authorization decision therefore happens in server code: pages, server actions and route handlers.

## Data model

The tables are defined in `infra/database/schema/002-tables.sql`.

```mermaid
erDiagram
    users ||--o{ user_roles : has
    roles ||--o{ user_roles : granted_via
    roles ||--o{ role_tools : grants
    tools ||--o{ role_tools : granted_via
    tools ||--o{ navigation_items : gates
```

Caption: users receive tools only transitively, through `user_roles` and then `role_tools`.

- `roles` has `name`, `description` and `is_system`. System roles cannot be edited or deleted through the admin API.
- `user_roles` is a junction table with `UNIQUE(user_id, role_id)`. A user can hold several roles.
- `tools` has a unique `identifier` (a string such as `'students'`), `name` and `is_active`. The identifier is the key that code checks.
- `role_tools` is a junction table with `UNIQUE(role_id, tool_id)`.
- `navigation_items` carries `tool_id` and `requires_role`. Migration `010-navigation-tool-link.sql` adds a `tool_identifier` column.

### Seed data

- `005-initial-data.sql` and `008-intervention-data.sql` seed system roles: `Administrator`, `Teacher`, `Counselor`, `Specialist`, `Nurse`, and `Principal` (005 only).
- `009-intervention-tools.sql` seeds eight tools: `students`, `interventions`, `programs`, `reports`, `schools`, `calendar`, `settings` and `users`. Each insert is idempotent through `ON CONFLICT`. The migration grants `role_tools` as follows:

| Role | Tools |
| --- | --- |
| Administrator | all tools |
| Teacher | `students`, `interventions`, `calendar`, `reports` |
| Counselor | `students`, `interventions`, `programs`, `calendar`, `reports` |
| Specialist | `students`, `interventions`, `programs`, `calendar`, `reports` |
| Nurse | `students`, `interventions`, `calendar` |

`Principal` gets no tool grants in that migration.

- `010-navigation-tool-link.sql` tags existing nav links (`/students`, `/interventions`, `/reports`, `/programs`, `/calendar`) with matching `tool_identifier` values. It also adds `Schools`, `Settings` and `Users` items tied to the `schools`, `settings` and `users` tools.
- New users get the default `student` role when `getCurrentUserAction` first creates them (`actions/db/get-current-user-action.ts`). That role is looked up by name and assigned only if it exists. The seed SQL above does not create a `student` role.

## Check helpers

There are several overlapping helper modules. Pick by call context.

| Helper | Location | Input | Failure behaviour |
| --- | --- | --- | --- |
| `hasToolAccess(userId, toolIdentifier)` | `lib/auth/tool-helpers.ts` | numeric DB user id | Returns `false`, including on any DB error (fail closed) |
| `getUserTools(userId)` | `lib/auth/tool-helpers.ts` | numeric DB user id | Returns `[]` on error |
| `requireToolAccess(tools)` | `lib/auth/tool-helpers.ts` | one identifier or an array | Redirects to `/` if there is no user and to `/dashboard` if no listed tool is held. Access is granted if **any** listed tool matches. |
| `hasRole(roles)` / `requireRole(roles)` | `lib/auth/role-helpers.ts` | role name or names | `hasRole` returns `false`. `requireRole` redirects to `/` if there is no user and to `/dashboard` if no listed role is held. |
| `hasRole(name)`, `hasToolAccess(identifier)`, `getUserTools()` | `utils/roles.ts` | none (session based) | These resolve the Cognito `sub` from `getServerSession()` and delegate to `lib/db/data-api-adapter.ts`. They return `false` or `[]` without a session. |
| `requireAdmin()` / `withAdminAuth(handler)` | `lib/auth/admin-check.ts` | none | Returns a `NextResponse`: 401 `Unauthorized` with no session, 403 `Forbidden - Admin access required` for non-admins, 500 on an unexpected error. It returns `null` when the caller is allowed. |

`lib/auth/tool-helpers.ts` and `utils/roles.ts` both define a function named `hasToolAccess`, but their signatures differ: one takes a DB user id, the other a tool identifier. `getUserTools` is likewise defined in both. Check the import path before using either.

`utils/roles.ts` also defines `getUserRoles`, `hasAnyRole` and `getHighestUserRole`. The last uses a `student < staff < administrator` hierarchy. `syncUserRole` there is deprecated and always throws, because role membership is managed directly in `user_roles`.

The tool check is a single SQL join: `users → user_roles → role_tools → tools`, filtered on `tools.identifier`. The DB-id variant counts rows. The `cognito_sub` variant lives in the data-API adapter. `is_active` is **not** consulted by `hasToolAccess` or `getUserTools`. It only filters the admin tool list in `getTools()`.

### Role-name case mismatch

The seeded role is `Administrator`, with a capital A, and `checkUserRole` compares `r.name` with `=`, which is case-sensitive in Postgres. The code is inconsistent about the name it checks:

- `actions/db/roles-actions.ts` and `app/(protected)/settings/page.tsx` check `'Administrator'`.
- `requireAdmin`, `requireRole("administrator")` on the admin pages, `settings-actions.ts` and `app/api/users/*` check lowercase `'administrator'`.

Under the shipped seed data, only one of these spellings can match a given deployment's role row. When adding a role check, confirm the spelling against the actual `roles` rows. Ideally, centralize the constant.

## Enforcement points

```mermaid
flowchart TD
    A["Request"] --> B["middleware.ts: session present?"]
    B -->|no| C["redirect to sign-in"]
    B -->|yes| D{"Entry type"}
    D -->|"admin page"| E["requireRole in page.tsx"]
    D -->|"admin API route"| F["requireAdmin returns 401 or 403"]
    D -->|"feature page or action"| G["getCurrentUserAction then hasToolAccess"]
    D -->|"navigation API"| H["getUserTools then filter items"]
```

Caption: authentication is checked at the edge. Roles and tools are checked inside each page, action or route.

- **Admin pages.** `app/(protected)/admin/roles/page.tsx`, `users/page.tsx` and `settings/page.tsx` call `requireRole("administrator")`, which redirects non-admins. `admin/layout.tsx` itself does no authorization and only forces dynamic rendering.
- **Admin API routes.** Every handler under `app/api/admin/**` (roles, tools, users, navigation, settings) calls `requireAdmin()` first and returns its response if non-null. `withAdminAuth` wraps handlers that need the same check.
- **Admin server actions.** `actions/db/roles-actions.ts` (`getRolesAction`, `getUsersWithRolesAction`, `updateUserRolesAction`) requires a current user and an admin role, and returns `{ isSuccess: false, message }` instead of throwing. `updateUserRolesAction` refuses to let an admin drop their own `Administrator` role. Otherwise it replaces the user's roles by running `DELETE FROM user_roles` followed by inserts inside `BEGIN`/`COMMIT`, with `ROLLBACK` on error.
- **Feature actions and routes.** Student, intervention and program actions (`students-actions.ts`, `interventions-actions.ts`, `intervention-programs-actions.ts`) call `hasToolAccess(currentUser.data.user.id, '<tool>')` for the matching `students`, `interventions` or `programs` tool. The intervention documents route (`app/api/interventions/[id]/documents/route.ts`) checks `interventions`. `app/(protected)/schools/page.tsx` renders an inline "Access Denied" card, rather than redirecting, when `schools` is missing.
- **`requireToolAccess`.** It is exported but has no call sites in the repository. Tool gating is done through inline `hasToolAccess` checks.

New role-gated surfaces should check on the server, because the navigation filter below only hides links.

## Role administration API

The roles admin UI (`app/(protected)/admin/roles/_components`) talks to these admin-only routes:

| Route | Operation (adapter function) |
| --- | --- |
| `GET/POST /api/admin/roles` | list roles (id and name only) / `createRole` |
| `PUT/DELETE /api/admin/roles/[roleId]` | `updateRole` / `deleteRole` |
| `GET /api/admin/roles/[roleId]/tools` | `getRoleTools` |
| `POST/DELETE /api/admin/roles/[roleId]/tools/[toolId]` | `assignToolToRole` / `removeToolFromRole` |

`updateRole` and `deleteRole` use `WHERE ... is_system = false` and throw `Role not found or is a system role` when nothing matches, so seeded system roles cannot be changed through this API. The route turns the throw into a 500 response. `assignToolToRole` is idempotent: it checks for an existing row and returns `true` rather than violating `UNIQUE(role_id, tool_id)`. The roles page loads roles with `getRoles()` and active tools with `getTools()`, and `ToolAssignments` toggles grants through the per-tool route.

Changes to `role_tools` take effect on the next request, because no permissions are cached. Every check re-queries the DB.

## Navigation and tools

`GET /api/navigation` builds the menu for the current user (see [Navigation System](../domains/navigation-system.md)):

1. It requires a session (401 otherwise), then resolves the current user and `getUserTools(user.id)`.
2. It loads `navigation_items` with `getNavigationItems()`, builds a `tool.id → identifier` map from `SELECT id, identifier FROM tools`, and keeps an item if its `toolId` is empty or the mapped identifier is in the user's tools.
3. It returns items with `tool_id`, `position` and parent links, preserving nesting.

Two caveats matter when changing the menu:

- The filter uses the numeric `navigation_items.tool_id`. It does **not** read the `tool_identifier` column added by migration 010, and it does not read `requires_role` either. An item with only `tool_identifier` set and `tool_id` null is treated as available to everyone. The admin navigation editor writes `toolId` (`createNavigationItem`), which the filter honours.
- Hiding a link is not authorization. Direct URL access to the page still needs its own server-side check.

## Extending

- **New tool:** insert a `tools` row with a unique `identifier`, grant it to roles in `role_tools` (or through the admin UI), call `hasToolAccess(userId, identifier)` in the server action or page, and set `tool_id` on the nav item.
- **New role:** create it through `POST /api/admin/roles`, or through seed SQL with `is_system = true` to protect it. Assign tools afterwards.
- **New admin route:** call `requireAdmin()` first, or wrap the handler with `withAdminAuth`.

## Related

- [Authentication and Sessions](authentication-and-sessions.md)
- [Admin Console](../domains/admin-console.md)
- [Navigation System](../domains/navigation-system.md)

## Testing

No dedicated unit tests for `tool-helpers`, `role-helpers`, `admin-check` or the roles routes were found in the repository.
