# Contributing Guide

How agents (and humans) should work on this project.

## Before You Start

1. **Read these docs first:**
   - `docs/ARCHITECTURE.md` — understand the system design, data model, tech stack
   - `docs/CODE_STYLE.md` — follow the coding conventions exactly
   - Your assigned task file in `docs/tasks/task-NN-*.md`

2. **Check prerequisites:** Each task file lists which tasks must be completed before it. Don't start a task until its prerequisites are done.

3. **Check the current state:** Run `git log --oneline -10` to see what's been committed. Verify prerequisite tasks are actually complete in the codebase.

## Task Workflow

```
1. Read your task file completely
2. Verify prerequisites are met
3. Implement step by step (follow the checklist)
4. Test your work (follow verification steps)
5. Commit with the specified message
6. Mark checklist items as done
```

## Task Execution Rules

- **Follow the task file exactly.** The code, file paths, and structure are specified. Don't deviate unless something is broken.
- **One task at a time.** Complete and commit one task before starting the next.
- **Don't skip ahead.** Tasks have dependencies. Task 5 assumes Task 1-4 are done.
- **Don't add extras.** If the task says "create a login page", don't also add a registration page.
- **Don't refactor other code.** Only modify files listed in your task.
- **Ask if unclear.** If a task instruction doesn't make sense given the current codebase state, stop and ask rather than guessing.

## Branch Strategy

For MVP development, work directly on the `main` branch. Tasks are sequential and each builds on the previous.

## Commit Messages

Use the format specified in each task file. General pattern:

```
feat: <short description of what was added>
```

Examples:
```
feat: project scaffolding — TanStack Start, Tailwind v4, shadcn
feat: database schema — all tables for multi-tenant LMS
feat: authentication — Better Auth with email/password login
feat: tenant resolution — subdomain + custom domain lookup
```

**Rules:**
- One commit per task (unless the task specifies multiple)
- Use `feat:` prefix for new functionality
- Keep the message under 72 characters
- Don't include file lists in commit messages

## Task Dependencies

Tasks must be completed in order. Here's the dependency chain:

```
Task 1 (scaffolding)
  └─► Task 2 (database)
       └─► Task 3 (auth)
            └─► Task 4 (tenant resolution)
                 └─► Task 5 (layouts & RBAC)
                      ├─► Task 6 (super admin)
                      ├─► Task 7 (koperasi management)
                      │    └─► Task 8 (member management)
                      └─► Task 9 (course builder)
                           ├─► Task 10 (course assignment)
                           │    └─► Task 11 (learner courses)
                           │         └─► Task 12 (lesson viewer)
                           │              └─► Task 13 (certificates)
                           └─► Task 14 (dashboard & reports)
                      └─► Task 15 (settings & profile)

Task 16 (seed & smoke test) depends on ALL previous tasks.
```

**Parallelizable groups** (can be done independently after their prereqs):
- Tasks 6, 7, 9, 15 can be done in any order (all depend on Task 5)
- Tasks 8 and 10 can be done in parallel (both depend on Task 7 and Task 9)

## Verification

Each task file includes a "Verification" section. Follow it before committing. At minimum:
- The project compiles without TypeScript errors
- Any new pages render without crashes
- Server functions don't throw on valid input

## What NOT to Do

- **Don't over-engineer.** This is an MVP. Simple > clever.
- **Don't add tests beyond what's specified.** Some tasks include tests, others don't. Follow the task file.
- **Don't install unspecified packages.** If a task doesn't mention a package, don't add it.
- **Don't modify the docs.** These files are the source of truth. If you find an error, flag it — don't silently fix it.
- **Don't create abstractions.** Three similar lines of code is better than a premature abstraction.
- **Don't add error handling for impossible scenarios.** Trust internal code and framework guarantees.
- **Don't rename or restructure existing code** that another task created, unless your task explicitly says to.

## Environment Setup

Before running any task, ensure you have:
- Node.js 20+
- PostgreSQL database (local or Neon)
- A `.env` file with `DATABASE_URL`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `BASE_DOMAIN`

## Running the Project

```bash
npm run dev          # Start dev server on port 3000
npx drizzle-kit push # Push schema changes to DB
npm run seed         # Seed test data (after Task 16)
npx vitest run       # Run tests
```
