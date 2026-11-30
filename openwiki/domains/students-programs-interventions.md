---
type: domain
title: Students, Programs and Interventions Domain
description: The K-12 intervention tracking core of the app. It covers the students, schools, intervention programs and interventions entities, their server actions, protected pages, forms, SQL tables and shared TypeScript types, plus the permission and soft-delete rules around them.
tags: [students, interventions, programs, schools, server-actions, schema, domain]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:11:49.873Z
sources:
  - id: openwiki-source-802ca9af6046e0eb17eecbd4
    resource: repo://actions/db/intervention-programs-actions.ts
  - id: openwiki-source-c694d995079212d965a5ac14
    resource: repo://actions/db/interventions-actions.ts
  - id: openwiki-source-061b67e7ba2a204c327e540a
    resource: repo://actions/db/schools-actions.ts
  - id: openwiki-source-1f2dac74af5495e0ff2029d6
    resource: repo://actions/db/students-actions.ts
  - id: openwiki-source-11f439c54c2574ce5d231b7b
    resource: repo://app/(protected)/interventions/_components/documents-tab.tsx
  - id: openwiki-source-63c2d6c542147bc689038efa
    resource: repo://app/(protected)/interventions/_components/intervention-form.tsx
  - id: openwiki-source-e6592f7b543e88d9fe2385f7
    resource: repo://app/(protected)/interventions/%5Bid%5D/page.tsx
  - id: openwiki-source-eb65cfdd684d5d84137499ef
    resource: repo://app/(protected)/interventions/new/page.tsx
  - id: openwiki-source-193a9dcc9cb87221887498f2
    resource: repo://app/(protected)/interventions/page.tsx
  - id: openwiki-source-bad35af46041a2d202c6a01e
    resource: repo://app/(protected)/programs/page.tsx
  - id: openwiki-source-2afc2c715c443e2ca4b82231
    resource: repo://app/(protected)/students/_components/students-table.tsx
  - id: openwiki-source-31ec515fe3d791181326819d
    resource: repo://app/(protected)/students/%5Bid%5D/page.tsx
  - id: openwiki-source-b2d8ea87ca4eaa468498620f
    resource: repo://app/(protected)/students/page.tsx
  - id: openwiki-source-85c9a9c199e2e42be5f81466
    resource: repo://app/api/interventions/%5Bid%5D/documents/route.ts
  - id: openwiki-source-6cf39cf530479c6317b35a47
    resource: repo://infra/database/schema/006-intervention-tables.sql
  - id: openwiki-source-8240e7db6c1aef2fa5435f82
    resource: repo://infra/database/schema/008-intervention-data.sql
  - id: openwiki-source-0172b45ab94b03c75118aa97
    resource: repo://infra/database/schema/009-intervention-tools.sql
  - id: openwiki-source-634ab3028e7034b380a8cdde
    resource: repo://lib/db/data-api-adapter.ts
  - id: openwiki-source-6159cb6bc266d39ae6636444
    resource: repo://types/intervention-types.ts
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:11:49.873Z" }
---

# Students, Programs and Interventions Domain

This domain is the business core of the application, a K-12 intervention tracking system. Staff record **students** (optionally attached to a **school**). They define reusable **intervention programs** (templates). They then create **interventions**, which are concrete support plans for one student. An intervention can be linked to a program and carries sessions, goals, team members and document attachments.

Everything follows the layering described in [Data Layer](../architecture/data-layer.md) and [Server Actions and ActionState](../concepts/server-actions-and-action-state.md). Server components under `app/(protected)/…` call `'use server'` actions in `actions/db/`. The actions run raw SQL through `executeSQL` (the RDS Data API adapter) and return `ActionState<T>`. Access is gated by tools, as described in [Authorization: Roles and Tools](../architecture/authorization-roles-and-tools.md).

## Entities and relationships

The tables live in `infra/database/schema/006-intervention-tables.sql`. The enum types (`grade_level`, `intervention_type`, `intervention_status`, `student_status`) are created in `001-enums.sql`. The TypeScript mirror is `types/intervention-types.ts`, which defines the unions, the row interfaces, the `*WithDetails` composites and the `Create*Input` form types.

```mermaid
erDiagram
    schools ||--o{ students : enrolls
    students ||--o{ interventions : receives
    intervention_programs ||--o{ interventions : templates
    users ||--o{ interventions : assigned_or_created
    interventions ||--o{ intervention_sessions : logs
    interventions ||--o{ intervention_goals : tracks
    interventions ||--o{ intervention_team : staffed_by
    interventions ||--o{ intervention_attachments : holds
    students ||--o{ student_guardians : has
    students ||--o{ communication_log : contacts
```

Caption: the intervention data model. `interventions` is the hub, and `students` and optional `intervention_programs` feed into it.

Key points about the model:

- **Shared enums.** `InterventionType` is `academic | behavioral | social_emotional | attendance | health | other`. It is used by both programs and interventions. `InterventionStatus` is `planned | in_progress | completed | discontinued | on_hold`. `StudentStatus` is `active | inactive | transferred | graduated`. `GradeLevel` is `K` and `1`–`12`.
- **Student identity.** `students.id` is a serial key. `students.student_id` is the district-assigned ID and is `UNIQUE NOT NULL`. `created_by` and `updated_by` point to `users`.
- **Program link.** `interventions.program_id` is nullable. A program is a template with `duration_days`, `materials`, `goals` and an `is_active` flag. The migration `008-intervention-data.sql` seeds ten default programs, three sample schools, five default roles and navigation entries.
- **Uniqueness.** `intervention_team` is unique on `(intervention_id, user_id)`. `intervention_attachments` is unique on `(intervention_id, document_id)` in the SQL file.
- **Not yet surfaced.** `student_guardians` and `communication_log` have tables and TypeScript types. Guardians are read in the student detail page, but no action creates or edits guardians, sessions, goals, team members or communication entries.

## Server actions

All actions first call `getCurrentUserAction()` and return `{ isSuccess: false, message: 'Unauthorized' }` when there is no user. Mutations additionally call `hasToolAccess(userId, <tool>)` from `lib/auth/tool-helpers.ts`, and inputs are validated with Zod. The first Zod issue's message becomes the failure message.

| Module | Reads (login only) | Mutations (tool required) |
| --- | --- | --- |
| `students-actions.ts` | `getStudentsAction(filters)`, `getStudentByIdAction` | `createStudentAction`, `updateStudentAction`, `deleteStudentAction` (tool `students`) |
| `schools-actions.ts` | `getSchoolsAction` | none (read-only) |
| `intervention-programs-actions.ts` | `getInterventionProgramsAction(includeInactive)`, `getInterventionProgramByIdAction` | create, update and delete (tool `programs`) |
| `interventions-actions.ts` | `getInterventionsAction(filters)`, `getInterventionByIdAction` | create, update and delete (tool `interventions`) |

Reads only require a signed-in user. The tool check applies to writes. Page-level reads are therefore not tool-gated inside the actions themselves.

### Students

- `getStudentsAction` supports `grade`, `status`, `school_id` and a case-insensitive `search` over first name, last name and `student_id`. It joins `schools` and the creating and updating users, and orders by last name, then first name.
- `getStudentByIdAction` returns a `StudentWithDetails` with the school (name and district) and guardians, primary contact first. The `interventions` array on this type is initialised empty and never filled by the action.
- `createStudentAction` rejects duplicate district IDs with an explicit pre-check ("A student with this ID already exists"). It defaults `status` to `active` and writes the same user id to `created_by` and `updated_by`.
- `updateStudentAction` builds a dynamic `UPDATE` from the supplied fields only. Empty strings become SQL `NULL`. It always stamps `updated_by` and `updated_at`.
- `deleteStudentAction` is a **soft delete**. It refuses while the student has interventions in `planned` or `in_progress`, and otherwise sets `status = 'inactive'`.

### Programs

- `getInterventionProgramsAction(false)` returns only active programs and is what the intervention forms use. `true` includes inactive ones, and the programs list page uses that. Results are ordered by `type, name`.
- `deleteInterventionProgramAction` is a **soft delete** that sets `is_active = false`. It is blocked while any `planned` or `in_progress` intervention references the program.
- Update uses the same dynamic-`SET` pattern as students and handles boolean, number and string values.

### Interventions

- `getInterventionsAction` supports the filters `student_id`, `status`, `type`, `assigned_to`, `start_date` and `end_date`. It joins students, programs and the assigned user, and orders by `start_date DESC, created_at DESC`.
- `getInterventionByIdAction` runs follow-up queries. These load `intervention_team` rows, the **10 most recent sessions** (`session_date DESC`) and the goals (ordered by `target_date`). They populate `team_members`, `sessions` and `goalDetails`.
- `createInterventionAction` defaults `status` to `planned`. It sets `created_by` from the current user and revalidates `/interventions` and `/students/{student_id}`.
- `updateInterventionAction` stamps `completed_at = CURRENT_TIMESTAMP` when the incoming status is `completed`, along with `updated_at`. The update schema also accepts `completion_notes`. The status is not otherwise constrained to a state machine, so any status can be set from any other.
- `deleteInterventionAction` is a **hard delete**. It first deletes dependent `intervention_sessions`, `intervention_goals`, `intervention_team` and `intervention_attachments` rows, then the intervention. The cascade is application-level and is not a single transaction. The S3 objects behind attachments are not removed by this action.

### Behaviours worth knowing before changing these actions

- `executeSQL` returns only `records`, so an `UPDATE` or `DELETE` without `RETURNING` yields an empty array. `deleteStudentAction` and `deleteInterventionAction` check `result.length === 0` to report "not found". Those statements have no `RETURNING`, so the check can report "not found" even though the write was applied. `deleteInterventionProgramAction` uses `RETURNING id`, so it avoids this.
- The joined summaries in the list and detail reads are partly synthesized. The embedded `student` gets `status: 'active'` and placeholder timestamps. The embedded `program` gets the intervention's own `type` and `is_active: true`. Sessions get `recorded_by: 0`. Treat them as display data only.
- The intervention delete and program delete actions have no UI callers in the repository today. Only student deletion is wired to a button.

## Pages and forms

All three areas sit under `app/(protected)/`, so they require a session. Their `layout.tsx` files render `NavbarNested` with the shared page shell. See [Frontend and Routing](../architecture/frontend-and-routing.md).

| Route | Behaviour |
| --- | --- |
| `/students` | Fetches students and schools together. `StudentsTable` filters by search, grade, status and school **on the client** and paginates 10 per page. A delete confirmation calls `deleteStudentAction`. |
| `/students/new`, `/students/[id]/edit` | `StudentForm` calls `createStudentAction` or `updateStudentAction`. |
| `/students/[id]` | A detail page with status, basic, contact and emergency cards, and tabs for interventions, guardians and notes. The interventions tab currently renders static "No active interventions found" placeholders. The "Add Intervention" link passes `?student=`, but the new-intervention page does not read that query parameter. |
| `/programs`, `/programs/new`, `/programs/[id]`, `/programs/[id]/edit` | `ProgramsTable` lists all programs including inactive ones. `ProgramForm` calls the create and update program actions. |
| `/interventions` | Calls `getInterventionsAction` with only the `status` and `type` search params. It then filters by `search` in memory (title, student name or ID, program name) and paginates with `page` and `perPage` (default 20). |
| `/interventions/new`, `/interventions/[id]/edit` | Load students, active programs and users in parallel. They render `InterventionForm`. |
| `/interventions/[id]` | Tabs for Overview, Sessions, Goals, Team and Documents. Sessions render from `getInterventionByIdAction`. The Goals tab shows only the free-text `goals` field, and the Team tab is a static placeholder. The "Add Session", "Add Goal" and "Add Team Member" buttons have no handlers. |

`InterventionForm` uses `react-hook-form` with its own Zod schema. IDs are held as strings and converted with `parseInt`. Dates are formatted as `yyyy-MM-dd`, and empty fields become `undefined`. It filters the program dropdown to programs whose `type` matches the chosen intervention type. After a successful save it routes to `/interventions/{id}`.

## Documents tab and attachment storage

The Documents tab (`_components/documents-tab.tsx`) is a client component. The detail page loads the initial list server-side. After that the tab talks to `app/api/interventions/[id]/documents/route.ts` (`POST`, `GET`, `DELETE`) and to `/api/documents/download?key=` for downloads. The route requires a session and the `interventions` tool. Uploads are capped at 10 MB and written to S3 under a per-intervention prefix, then recorded in `intervention_attachments`. Deletion is allowed only for the uploader or a user with the `Administrator` role, and it removes the S3 object and then the row. The full flow is in [Intervention Document Upload](../workflows/intervention-document-upload.md).

There is a schema/code drift in this area. The route and the detail page read and write `file_name`, `file_key`, `file_size`, `content_type`, `uploaded_by` and `uploaded_at` on `intervention_attachments`. The checked-in `006-intervention-tables.sql` defines that table with `document_id` and `created_by` instead, and no checked-in SQL adds the columns the code uses. A database built only from these files would not match the upload route, so check the deployed schema before relying on either definition.

## Access control summary

- Tools `students`, `interventions`, `programs` and `schools` are seeded in `009-intervention-tools.sql`. Administrators get all tools. Teachers get `students` and `interventions`. Counselors and Specialists additionally get `programs`. Nurses get `students` and `interventions`.
- No action uses the `schools` tool. `getSchoolsAction` is a plain authenticated read used to populate filters and forms.
- Navigation entries for Students, Interventions, Reports, Programs and Calendar are seeded by `008-intervention-data.sql`.

## Extension points

- **New intervention type or status.** Update three places together: the Postgres enum in `001-enums.sql`, the unions in `types/intervention-types.ts`, and the Zod enums in the actions and in `intervention-form.tsx`. The detail page's `statusConfig` and `typeConfig` maps must also gain an entry, or the badge lookup fails.
- **Sessions, goals and team management.** Types such as `CreateSessionInput` exist, but there are no write actions yet. New actions should follow the existing pattern: `getCurrentUserAction`, then `hasToolAccess('interventions')`, then Zod validation, then parameterised SQL, then `revalidatePath`.
- **Query parameters.** SQL values are always passed as Data API parameters (`longValue`, `stringValue`, `isNull`). The dynamic `UPDATE` builders interpolate column names taken from the validated Zod object keys, so keep new fields inside the Zod schemas.
- **Tests.** The repository's tests (under `__tests__/` and a few component tests) cover authentication, middleware and settings. None target these actions or pages.
