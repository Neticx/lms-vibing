# Task Index

Implementation tasks for the LMS Koperasi Merah Putih MVP. Each task is self-contained with full instructions, code, and checklists.

**Before starting any task**, read:
- `docs/ARCHITECTURE.md` — system design and data model
- `docs/CODE_STYLE.md` — coding conventions
- `docs/CONTRIBUTING.md` — workflow rules

## Tasks

| # | Task | Prerequisites | Status |
|---|------|--------------|--------|
| 01 | [Project Scaffolding](task-01-project-scaffolding.md) | None | [ ] |
| 02 | [Database Schema & Connection](task-02-database-schema.md) | Task 01 | [ ] |
| 03 | [Authentication](task-03-authentication.md) | Task 02 | [ ] |
| 04 | [Tenant Resolution](task-04-tenant-resolution.md) | Task 03 | [ ] |
| 05 | [Protected Layouts & RBAC](task-05-protected-layouts-rbac.md) | Task 04 | [ ] |
| 06 | [Super Admin — Tenant Management](task-06-super-admin-tenants.md) | Task 05 | [ ] |
| 07 | [Koperasi Management](task-07-koperasi-management.md) | Task 05 | [ ] |
| 08 | [Member Management](task-08-member-management.md) | Tasks 05, 07 | [ ] |
| 09 | [Course Builder](task-09-course-builder.md) | Task 05 | [ ] |
| 10 | [Course Assignment](task-10-course-assignment.md) | Tasks 07, 09 | [ ] |
| 11 | [Learner Course Catalog](task-11-learner-courses.md) | Task 10 | [ ] |
| 12 | [Lesson Viewer & Progress](task-12-lesson-viewer.md) | Task 11 | [ ] |
| 13 | [Certificate Generation](task-13-certificates.md) | Task 12 | [ ] |
| 14 | [Dashboard & Reports](task-14-dashboard-reports.md) | Task 05 | [ ] |
| 15 | [Settings & Profile](task-15-settings-profile.md) | Task 05 | [ ] |
| 16 | [Seed Script & Smoke Test](task-16-seed-smoke-test.md) | Tasks 01–15 | [ ] |

## Dependency Graph

```
01 → 02 → 03 → 04 → 05 ─┬─► 06 (super admin)
                          ├─► 07 (koperasi) ─┬─► 08 (members)
                          │                   └─► 10 (assignment) → 11 → 12 → 13
                          ├─► 09 (courses) ──────┘
                          ├─► 14 (dashboard)
                          └─► 15 (settings)

16 (seed) depends on ALL above
```

## Parallel Opportunities

After Task 05 is complete, these groups can be done independently:
- **Group A**: Task 06 (super admin)
- **Group B**: Task 07 → 08 (koperasi + members)
- **Group C**: Task 09 (course builder)
- **Group D**: Task 14 (dashboard)
- **Group E**: Task 15 (settings)

Tasks 10–13 require both Group B and Group C to be done first.
