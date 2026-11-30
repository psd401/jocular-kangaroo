---
type: domain concept
title: Dynamic Navigation System
description: How the sidebar menu is stored in the navigation_items table, filtered by tool access in /api/navigation, rendered by NavbarNested, exposed as dynamic /page/[pageId] hubs, and edited through the admin navigation manager.
tags: [navigation, sidebar, admin, tools, database, nextjs]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:11:49.873Z
sources:
  - id: openwiki-source-72219865902c7e8a99fc05c5
    resource: repo://actions/db/navigation-actions.ts
  - id: openwiki-source-3bf390fad23075f8d4f98b63
    resource: repo://app/(protected)/admin/layout.tsx
  - id: openwiki-source-4fb33ab7ad122d554870050a
    resource: repo://app/(protected)/admin/navigation/_components/navigation-item-form.tsx
  - id: openwiki-source-b0c23149cb0abf1810413905
    resource: repo://app/(protected)/admin/navigation/_components/navigation-manager.tsx
  - id: openwiki-source-4b4de48bda0b614962b567df
    resource: repo://app/(protected)/page/%5BpageId%5D/layout.tsx
  - id: openwiki-source-1a3c12e61e6b5c554ccbaf77
    resource: repo://app/(protected)/page/%5BpageId%5D/page.tsx
  - id: openwiki-source-9bc368e5623aac0124f8184e
    resource: repo://app/api/admin/navigation/%5Bid%5D/route.ts
  - id: openwiki-source-b3a49bd9d53525231290e6e2
    resource: repo://app/api/admin/navigation/route.ts
  - id: openwiki-source-55e1b3f2a71369219b8f901a
    resource: repo://app/api/navigation/route.ts
  - id: openwiki-source-23720aa4da3eb4daf9652c3a
    resource: repo://components/navigation/icon-map.ts
  - id: openwiki-source-abdd59a3ed6bd632aa7c78e0
    resource: repo://components/navigation/navbar-links-group.tsx
  - id: openwiki-source-709a1b8310d4fcac5f41ff90
    resource: repo://components/navigation/navbar-nested.tsx
  - id: openwiki-source-591ec619e0b2dcbc67aee4a0
    resource: repo://infra/database/schema/002-tables.sql
  - id: openwiki-source-9d16039acccd5954960d7365
    resource: repo://infra/database/schema/003-constraints.sql
  - id: openwiki-source-634ab3028e7034b380a8cdde
    resource: repo://lib/db/data-api-adapter.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:11:49.873Z" }
---

# Dynamic Navigation System

The application sidebar is not hard-coded. Every menu entry is a row in the `navigation_items` table. A session-protected API filters the rows by the caller's tool access, a client component turns them into a two-level sidebar, and admins edit them through a drag-and-drop manager. Rows of type `page` also act as landing pages rendered at `/page/[pageId]`.

For how tools and roles are granted, see [Authorization, Roles and Tools](../architecture/authorization-roles-and-tools.md). For the surrounding route groups and layouts, see [Frontend and Routing](../architecture/frontend-and-routing.md). The admin area that hosts the manager is covered in [Admin Console](./admin-console.md).

## Data model

Rows live in `navigation_items` (`infra/database/schema/002-tables.sql`):

| Column | Meaning |
| --- | --- |
| `id` | Auto-increment integer (`SERIAL`). The older `docs/navigation.md` describes string ids like `"dashboard"`. The schema and code use integers. |
| `label`, `icon`, `description` | Display text. `icon` is a key into the icon map. |
| `link` | Target URL. May be null for pure sections. |
| `type` | Postgres enum `navigation_type`: `link`, `section` or `page`. Defaults to `link`. |
| `parent_id` | Self-referencing foreign key with `ON DELETE CASCADE`. Null means top level. |
| `tool_id` | Foreign key to `tools(id)` with `ON DELETE SET NULL`. A deleted tool therefore makes its items public. |
| `requires_role` | Free-text role name. See the enforcement gap below. |
| `position`, `is_active` | Ordering and visibility flag. |

Migration `010-navigation-tool-link.sql` also adds a `tool_identifier` column. The adapter selects it, but the API filter and the admin form use `tool_id`.

Indexes exist on `parent_id`, `position` and `is_active`.

## Data access

`lib/db/data-api-adapter.ts` owns the SQL, which runs through the RDS Data API (`executeSQL`). See [Data Layer](../architecture/data-layer.md).

- `getNavigationItems(activeOnly = false)` returns rows ordered by `position`. `activeOnly` defaults to false.
- `createNavigationItem` inserts with a `::navigation_type` cast and returns the row. It defaults `position` to 0 and `isActive` to true.
- `updateNavigationItem` builds a dynamic `SET` list from the supplied keys. It converts camelCase to snake_case and casts `type`. It throws if no fields are given or the id matches no row.
- `deleteNavigationItem` deletes by id. Children are removed by the foreign-key cascade.

`actions/db/navigation-actions.ts` wraps the same adapter functions as server actions that return `ActionState`. They are `getNavigationItemsAction`, `createNavigationItemAction`, `updateNavigationItemAction` and `deleteNavigationItemAction`. The update action drops null values, so it cannot clear a field back to null. The admin UI does not use these actions. It calls the HTTP routes instead.

## Runtime flow for the sidebar

```mermaid
sequenceDiagram
    participant UI as NavbarNested
    participant API as GET /api/navigation
    participant Auth as Session and user lookup
    participant DB as navigation_items and tools
    UI->>API: fetch on mount
    API->>Auth: getServerSession then getCurrentUserAction
    Auth-->>API: user id
    API->>Auth: getUserTools(user id)
    API->>DB: all navigation items and tool id to identifier map
    API-->>UI: items whose tool is null or granted
    UI->>UI: group by parent_id and sort by position
```

Caption: how a sidebar render becomes a filtered, nested menu.

### `GET /api/navigation`

`app/api/navigation/route.ts` is dynamic (`force-dynamic`) and runs on Node.

1. It returns 401 when there is no session.
2. It checks that `RDS_RESOURCE_ARN`, `RDS_SECRET_ARN` and an AWS region variable are present. Otherwise it returns 500 with the missing names. Non-production responses include a `debug` block.
3. It loads the current user and `getUserTools(userId)`. This is a list of tool identifier strings.
4. It loads all navigation items and a `SELECT id, identifier FROM tools` map.
5. It keeps an item if it has no `toolId`, or if the identifier mapped from its `toolId` is in the user's tools.
6. It returns `{ isSuccess, data }`. Rows are reshaped to snake_case fields (`parent_id`, `tool_id` and so on). `parent_label` and `color` are always null because those columns do not exist.

Behaviours to know before changing it:

- **Role is not enforced here.** The code header says admin items are hidden for non-admins, but the filter checks only the tool. `requires_role` is stored, edited and shown as a badge, but the API does not read it. Restricting admin entries is done by attaching a tool that only admins hold.
- **Inactive items are not filtered here.** The route calls `getNavigationItems()` with the default `activeOnly = false`, so `is_active = false` rows still reach the sidebar. The admin manager shows them as "Hidden" and dims them. Verify this before relying on `isActive` as a visibility switch.
- Errors are logged with a request-scoped logger. AWS credential and `AccessDeniedException` failures get a hint in the logs. The client sees a generic failure.

### Client rendering

`components/navigation/navbar-nested.tsx` is a client component. `NavbarNested` is a fixed left sidebar that is hidden below the `lg` breakpoint (`hidden lg:flex`). It is 68px wide when collapsed and 300px when hovered, with a framer-motion spring. Several protected layouts mount it: `admin`, `dashboard`, `interventions`, `programs`, `students`, `users` and `page/[pageId]`. Each layout therefore fetches the menu itself on mount.

`NavigationContent` fetches `/api/navigation` once. It treats any failure as an empty menu and logs to the console. It then builds a two-level structure:

- Top-level items are those with `parent_id === null`. Their children are items whose `parent_id` equals the section id.
- Only these two levels are rendered. Grandchildren are ignored by the sidebar, although the admin manager shows deeper nesting.
- A `page` item gets `link` or falls back to `/page/<id>`. A child of type `page` also falls back to `/page/<id>`. Other children fall back to `#`.
- Top-level items are sorted by `position`. Children keep the API order, which is already `position ASC`.

`LinksGroup` (`navbar-links-group.tsx`) renders each entry. An item with a link and no children becomes a direct link button. An item with children becomes a collapsible. When the sidebar is expanded the children are inline. When it is collapsed they open as a flyout panel. For `page` type items the children render as cards with an icon and description, and the flyout becomes a grid.

`icon-map.ts` is the allow-list of icons. It maps names such as `IconHome` and `IconShield` to `@tabler/icons-react` components. Unknown names fall back to `IconHome` in the sidebar and admin list. The admin form restricts icon choices to the keys of this map. To add an icon, import it and add it to `iconMap`.

## Dynamic pages: `/page/[pageId]`

`app/(protected)/page/[pageId]/page.tsx` is a server component that renders a hub of tool cards for one `page` item.

1. It builds `link = "/page/" + pageId` and queries `navigation_items` for a row with that link and `type = 'page'`. If none exists, or on any error, it calls `notFound()`.
2. It loads the page's active children (`parent_id = page.id`, `type = 'link'`, `is_active = true`) ordered by `position`.
3. It renders the label as the heading, the description if any, and a grid of cards linking to each child's `link`. If there are no children it shows "No tools assigned to this page."

The slug is produced by the admin form. For `type = "page"` it ignores the typed link and sets `link = /page/${generateToolIdentifier(label)}`. Renaming a page therefore changes its URL only if the form is saved again.

This route does not apply the per-user tool filter that the sidebar uses. Child cards are loaded straight from the database. Individual tool routes still enforce their own access.

## Admin navigation manager

The `/admin/navigation` page (`app/(protected)/admin/navigation/page.tsx`) renders `NavigationManager`. All traffic goes through `/api/admin/navigation`, and every handler starts with `requireAdmin()` from `lib/auth/admin-check`, returning its error response when the caller is not an admin.

| Route | Purpose |
| --- | --- |
| `GET /api/admin/navigation` | All items, including inactive ones. Returned in camelCase. |
| `POST /api/admin/navigation` | Create or update. Requires `label`, `icon` and `type` (400 otherwise). If `body.id` matches an existing row it updates. Otherwise it creates a row and ignores the supplied id. |
| `PATCH /api/admin/navigation` | Set a single item's `position`. Needs `id` and a numeric `position` (400 otherwise). |
| `DELETE /api/admin/navigation/[id]` | Delete by integer id. Children are removed by cascade. |

POST passes the body straight to `updateNavigationItem` on updates, so unknown keys become column names. The form only sends known fields.

### Manager UI

```mermaid
flowchart TD
    A["NavigationManager loads GET /api/admin/navigation"] --> B["organizeItems builds tree by parentId and position"]
    B --> C["Flattened list with indent level"]
    C --> D["Drag end"]
    D --> E{"Same parent?"}
    E -- no --> F["Ignored"]
    E -- yes --> G["arrayMove then PATCH each sibling with position index x 10"]
    G --> H["Refetch list or revert on failure"]
    C --> I["Add or edit opens NavigationItemForm"]
    I --> J["POST then refetch"]
    C --> K["Delete after confirm then DELETE by id"]
```

Caption: the admin manager's load, reorder, edit and delete paths.

- `NavigationManager` fetches all items, builds a tree and shows it as an indented flat list. Section rows can be collapsed. Drag uses `@dnd-kit` with an 8px activation distance.
- Reordering is allowed only between items with the same `parentId`. Dropping across parents is silently ignored. The new sibling order is saved as one `PATCH` per sibling with `position = index * 10`. The list is then refetched. On failure it shows an error and restores the earlier list.
- `NavigationItemForm` is a dialog validated with zod. The label needs at least 2 characters and the icon must be a key of `iconMap`. A link is required only when `type` is `link`.
- Parent choices depend on type. A `link` can sit under a `section` or `page`. A `page` can sit only under a `section`. A `section` has no parent options. These rules are enforced in the form only. The API and database accept any parent.
- The form loads tools from `/api/admin/tools` and roles from `/api/admin/roles` for the "Required Tool" and "Required Role" selects. See [Admin Console](./admin-console.md).
- `NavigationItem` shows the type, link, role badge and a "Hidden" badge for inactive items. Delete asks for browser confirmation before calling the DELETE route.

Changes show up in the sidebar the next time a layout mounts `NavbarNested` and fetches `/api/navigation`. The list is not pushed live, and there is no client cache to invalidate.

## Extension points and cautions

- **Add a menu entry:** use the admin manager. Choose a type, an icon from `iconMap`, a parent and optionally a tool. SQL seed files (`008-intervention-data.sql`, `010-navigation-tool-link.sql`) show the direct-insert route. Note that the seed uses icon names such as `School` that are not in `iconMap` and render as the home icon.
- **Gate by tool:** set `tool_id`. The tool's `identifier` must be in the user's granted tools, as resolved by `getUserTools`. This is the only gate the sidebar API enforces.
- **Enforcing `requires_role`:** this needs a change in `/api/navigation`. Nothing consumes the field today.
- **Hiding items:** the API must start passing `activeOnly = true`, or filter on `isActive`. Until then deactivation affects only the manager view and the `/page/[pageId]` child list.
- **Deleting a section or page:** this cascades to every descendant row, and the UI warns only that the action cannot be undone.
- **Tests:** the repository has no automated tests that reference navigation, so the behaviour above comes from the source.
