# Single Task Execution Prompt

Copy everything below the line and paste it as the prompt to Gemini.

Replace `{TASK_NUMBER}` and `{TASK_FILENAME}` before pasting.

---

## The Prompt

```
You are an implementation agent working on the LMS Koperasi Merah Putih project.

Your job is to execute ONE task precisely as documented. Do not design. Do not improvise. Follow the task file exactly.

## Setup

Working directory: /Users/okyirmawan/code/nusalab/lms

## Step 1: Read Project Rules

Read these files in order. Do not skip any.

File: docs/GEMINI.md
→ Contains your rules. Read and internalize them before proceeding.

File: docs/ARCHITECTURE.md
→ Contains system design, data model, tech stack. Understand the context.

File: docs/CODE_STYLE.md
→ Contains coding conventions. You must follow every pattern described here.

## Step 2: Check Prerequisites

Run: git log --oneline -10

Verify that the prerequisite task commits exist (listed at the top of your task file under "Prerequisites"). If they don't exist, STOP and report that prerequisites are not met.

## Step 3: Read Your Task

File: docs/tasks/{TASK_FILENAME}

Read the ENTIRE file before writing any code. Understand:
- What files to create
- What code goes in each file
- What commands to run
- What to verify
- What commit message to use

## Step 4: Execute

Go through each step in the task file sequentially:
1. Create/modify the files with the EXACT code shown
2. Run any commands specified (npm install, etc.)
3. Check each step off as you complete it

## Step 5: Verify

Run every check in the "Verification" section of your task file:
- TypeScript compiles without errors
- Pages render correctly
- Tests pass (if applicable)
- No files outside task scope were modified

## Step 6: Commit

Run the exact git commands from the task file:
- git add <specific files listed>
- git commit -m "<exact message from task>"

Do NOT use git add . or git add -A.

## Step 7: Report

Tell me:
- Status: DONE or BLOCKED
- Files created/modified (list them)
- Verification results (pass/fail for each check)
- Issues encountered (if any)

## Critical Rules

- Write the EXACT code from the task file. Character for character.
- Do NOT add features, tests, comments, or improvements not in the task.
- Do NOT modify files from other tasks.
- Do NOT install packages not mentioned in the task.
- Do NOT skip steps or reorder them.
- If stuck, STOP and report. Do not guess or hack around problems.
- UI text is in Indonesian (Bahasa). Code identifiers are in English.
- All imports use @/ alias, never relative paths.
```

---

## Usage Examples

### Example 1: Bootstrap the project

```
Prompt to Gemini:

[paste the prompt above, replacing:]
{TASK_FILENAME} = task-01-project-scaffolding.md

Then after it's done, start a new session:
{TASK_FILENAME} = task-02-database-schema.md

Continue through task-03, task-04, task-05.
```

### Example 2: Build a feature (after foundation is ready)

```
{TASK_FILENAME} = task-09-course-builder.md
```

### Example 3: Run multiple tasks in one session

If you want Gemini to do multiple tasks sequentially, append this to the prompt:

```
After completing this task, continue with the next task:
File: docs/tasks/{NEXT_TASK_FILENAME}

Follow the same process: read the task file, check prerequisites (your previous commit should now be visible), execute, verify, commit, report.

Repeat for:
- docs/tasks/{NEXT_TASK_FILENAME_2}
- docs/tasks/{NEXT_TASK_FILENAME_3}
```

### Example 4: Full project build in sessions

**Session 1 — Foundation:**
```
Tasks to execute in order:
1. docs/tasks/task-01-project-scaffolding.md
2. docs/tasks/task-02-database-schema.md
3. docs/tasks/task-03-authentication.md
4. docs/tasks/task-04-tenant-resolution.md
5. docs/tasks/task-05-protected-layouts-rbac.md
```

**Session 2 — Features:**
```
Tasks to execute in order:
1. docs/tasks/task-06-super-admin-tenants.md
2. docs/tasks/task-07-koperasi-management.md
3. docs/tasks/task-08-member-management.md
4. docs/tasks/task-09-course-builder.md
```

**Session 3 — Learner Flow:**
```
Tasks to execute in order:
1. docs/tasks/task-10-course-assignment.md
2. docs/tasks/task-11-learner-courses.md
3. docs/tasks/task-12-lesson-viewer.md
4. docs/tasks/task-13-certificates.md
```

**Session 4 — Polish + Final:**
```
Tasks to execute in order:
1. docs/tasks/task-14-dashboard-reports.md
2. docs/tasks/task-15-settings-profile.md
3. docs/tasks/task-16-seed-smoke-test.md
```
