# Files

- [Admin Console](admin-console.md) - How the admin pages (users, roles, tool assignments, settings, navigation) and the /api/admin routes fit together, which access guards protect each layer, and how data flows from client components through API routes and server actions to the database.
- [Dynamic Navigation System](navigation-system.md) - How the sidebar menu is stored in the navigation_items table, filtered by tool access in /api/navigation, rendered by NavbarNested, exposed as dynamic /page/[pageId] hubs, and edited through the admin navigation manager.
- [Students, Programs and Interventions Domain](students-programs-interventions.md) - The K-12 intervention tracking core of the app. It covers the students, schools, intervention programs and interventions entities, their server actions, protected pages, forms, SQL tables and shared TypeScript types, plus the permission and soft-delete rules around them.
