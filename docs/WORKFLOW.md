# Workflow Guide

How to execute tasks on this project, step by step.

## Overview

The project has 16 implementation tasks. Each task is a self-contained markdown file in `docs/tasks/`. Tasks have dependencies — you must complete them in the right order.

## Task Dependency Map

```
Phase 1 — Foundation (sequential, must be done in order)
  Task 01: Project Scaffolding
  Task 02: Database Schema
  Task 03: Authentication
  Task 04: Tenant Resolution
  Task 05: Protected Layouts & RBAC

Phase 2 — Features (parallelizable after Phase 1)
  Group A: Task 06 (Super Admin)
  Group B: Task 07 (Koperasi) → Task 08 (Members)
  Group C: Task 09 (Course Builder)
  Group D: Task 14 (Dashboard & Reports)
  Group E: Task 15 (Settings & Profile)

Phase 3 — Integration (requires Groups B + C)
  Task 10: Course Assignment
  Task 11: Learner Courses
  Task 12: Lesson Viewer
  Task 13: Certificates

Phase 4 — Final
  Task 16: Seed & Smoke Test (requires ALL above)
```

## Execution Flow for a Single Task

```
┌─────────────────────────────────┐
│ 1. READ docs/GEMINI.md          │ ← your rules
│ 2. READ docs/ARCHITECTURE.md    │ ← system context
│ 3. READ docs/CODE_STYLE.md      │ ← coding conventions
│ 4. READ docs/CONTRIBUTING.md    │ ← workflow rules
└──────────────┬──────────────────┘
               ▼
┌─────────────────────────────────┐
│ 5. CHECK prerequisites          │
│    git log --oneline -10        │
│    Confirm required tasks exist │
└──────────────┬──────────────────┘
               ▼
┌─────────────────────────────────┐
│ 6. READ your task file          │
│    docs/tasks/task-NN-name.md   │
│    Read it FULLY before coding  │
└──────────────┬──────────────────┘
               ▼
┌─────────────────────────────────┐
│ 7. EXECUTE steps in order       │
│    Create files as specified    │
│    Run commands as specified    │
│    Check each box as you go     │
└──────────────┬──────────────────┘
               ▼
┌─────────────────────────────────┐
│ 8. VERIFY                       │
│    Run verification checklist   │
│    Fix any failures             │
└──────────────┬──────────────────┘
               ▼
┌─────────────────────────────────┐
│ 9. COMMIT                       │
│    git add <specific files>     │
│    git commit -m "<message>"    │
└──────────────┬──────────────────┘
               ▼
┌─────────────────────────────────┐
│ 10. REPORT status               │
│     DONE / BLOCKED              │
│     Files changed               │
│     Issues if any               │
└─────────────────────────────────┘
```

## Recommended Execution Order

If one agent is doing everything sequentially:

```
Session 1 — Foundation
  Task 01 → Task 02 → Task 03 → Task 04 → Task 05

Session 2 — Core Features
  Task 06 → Task 07 → Task 09 → Task 14 → Task 15

Session 3 — Dependent Features
  Task 08 → Task 10 → Task 11 → Task 12 → Task 13

Session 4 — Final
  Task 16
```

If multiple agents are working in parallel (after Phase 1 is done):

```
Agent A: Task 06
Agent B: Task 07 → Task 08
Agent C: Task 09
Agent D: Task 14
Agent E: Task 15

── wait for Agents B + C to finish ──

Agent F: Task 10 → Task 11 → Task 12 → Task 13

── wait for all to finish ──

Agent G: Task 16
```

## Environment Setup

The agent executing Task 01 will set up the environment. Subsequent agents need:

```bash
# Verify Node.js
node --version  # Must be 20+

# Verify dependencies are installed
ls node_modules/.package-lock.json  # Should exist after Task 01

# Verify database connection
# .env must have DATABASE_URL pointing to a running PostgreSQL

# Start dev server (for verification)
npm run dev
```

## How to Verify Prerequisites

Before starting any task, run:

```bash
git log --oneline
```

Check that the commit messages from prerequisite tasks appear. For example, before starting Task 05, you should see:

```
abc1234 feat: tenant resolution — subdomain + custom domain lookup
def5678 feat: authentication — Better Auth with email/password login
ghi9012 feat: database schema — all tables for multi-tenant LMS
jkl3456 feat: project scaffolding — TanStack Start, Tailwind v4, shadcn
```

If prerequisites are missing, STOP. Do not attempt the task.

## Handling Failures

| Situation | Action |
|-----------|--------|
| TypeScript error in your code | Fix the error. Re-read the task file for correct code. |
| Missing dependency | Check if the task specifies installing it. If yes, install. If no, report. |
| Database error | Verify `.env` has correct `DATABASE_URL`. Run `npx drizzle-kit push`. |
| Prerequisite code is broken | STOP. Report which prerequisite task has issues. |
| Task file seems wrong | STOP. Report the inconsistency. Do not "fix" the task. |
| shadcn component missing | Run `npx shadcn@latest add <component>`. Check Task 01 for the list. |

## File Naming Reference

```
Routes:      src/routes/_auth/courses.tsx
             src/routes/_auth/courses.$id.edit.tsx
             src/routes/_admin/tenants.tsx
Server fns:  src/server/functions/courses.ts
Components:  src/components/course-builder/lesson-form.tsx
             src/components/ui/button.tsx (shadcn — don't modify)
Lib:         src/lib/db/schema.ts
             src/lib/auth.ts
Tests:       tests/server/tenant-resolution.test.ts
```
