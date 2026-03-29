# Code Style Guide

This document defines the coding conventions for the LMS Koperasi Merah Putih project. All contributors (human or agent) must follow these patterns.

## Language

- **TypeScript** in strict mode (`"strict": true` in tsconfig)
- No `any` types. Use `unknown` and narrow, or define proper types.
- Prefer `type` over `interface` unless extending is needed
- Use `const` by default, `let` only when reassignment is needed, never `var`

## Naming Conventions

### Files
| Type | Convention | Example |
|------|-----------|---------|
| Route files | kebab-case with TanStack prefix | `_auth.courses.$id.edit.tsx` |
| Components | kebab-case | `stats-card.tsx` |
| Server functions | kebab-case by domain | `courses.ts`, `enrollments.ts` |
| DB schema | `schema.ts` (single file) | `src/lib/db/schema.ts` |
| Tests | `*.test.ts` / `*.test.tsx` | `courses.test.ts` |

### Code
| Type | Convention | Example |
|------|-----------|---------|
| Components | PascalCase | `StatsCard`, `LessonForm` |
| Functions | camelCase | `createCourse`, `getSession` |
| Server functions | camelCase (verb + noun) | `listKoperasi`, `submitQuiz` |
| DB tables (Drizzle) | camelCase variable, snake_case SQL | `lmsProfiles` → `lms_profiles` |
| DB columns (Drizzle) | camelCase variable | `tenantId` → `tenant_id` (auto via `casing: 'snake_case'`) |
| Enums | camelCase variable, snake_case values | `userRoleEnum` → `"dinas_admin"` |
| Types | PascalCase | `Tenant`, `QuizQuestion` |
| Constants | UPPER_SNAKE_CASE | `PROGRESS_INTERVAL` |
| Zod schemas | camelCase + `Schema` suffix | `createTenantSchema` |

### UI Labels
- Use **Indonesian (Bahasa Indonesia)** for all user-facing text
- Use **English** for code identifiers, comments, and documentation
- Examples: button label = "Simpan", variable = `handleSave`

## Import Ordering

Group imports in this order, separated by blank lines:

```typescript
// 1. Framework/library imports
import { createFileRoute, Link } from "@tanstack/react-router";
import { useState } from "react";

// 2. Server functions
import { listCourses } from "@/server/functions/courses";

// 3. Components
import { Button } from "@/components/ui/button";
import { StatsCard } from "@/components/dashboard/stats-card";

// 4. Lib/utils
import { cn } from "@/lib/utils";

// 5. Types
import type { QuizQuestion } from "@/lib/db/schema";
```

Always use the `@/` path alias. Never use relative paths like `../../lib/utils`.

## Route Files (TanStack Start)

### Page routes (`*.tsx`)

```typescript
// 1. Export Route with loader + component
export const Route = createFileRoute("/_auth/courses")({
  loader: async ({ context }) => {
    // Use context.session from parent layout
    return listCourses({ data: { tenantId: context.session.profile.tenantId } });
  },
  component: CoursesPage,
});

// 2. Component function (named after the page)
function CoursesPage() {
  const data = Route.useLoaderData();
  const { session } = Route.useRouteContext();
  // ...render
}
```

**Rules:**
- One `Route` export per file
- Component function is private (not exported), named `*Page` for pages
- Data fetching happens in `loader`, not in `useEffect`
- Access session via `Route.useRouteContext()` (provided by `_auth` layout)

### Layout routes (`_auth.tsx`, `_admin.tsx`)

```typescript
export const Route = createFileRoute("/_auth")({
  beforeLoad: async () => {
    const session = await ensureSession();
    return { session }; // Available to all child routes via context
  },
  component: AuthLayout,
});
```

**Rules:**
- Layout routes use `beforeLoad` for auth checks
- Redirect to `/login` if session is missing
- Pass session data via route context (not props or global state)

### API routes (`*.ts`)

```typescript
export const Route = createFileRoute("/api/auth/$")({
  server: {
    handlers: {
      GET: async ({ request }) => { ... },
      POST: async ({ request }) => { ... },
    },
  },
});
```

## Server Functions

```typescript
import { createServerFn } from "@tanstack/react-start";
import { z } from "zod";
import { zodValidator } from "@tanstack/zod-adapter";

// Schema defined above the function
const createCourseSchema = z.object({
  tenantId: z.number(),
  title: z.string().min(1),
  description: z.string().optional(),
});

// Function named: verb + noun
export const createCourse = createServerFn({ method: "POST" })
  .inputValidator(zodValidator(createCourseSchema))
  .handler(async ({ data }) => {
    const [course] = await db.insert(courses).values(data).returning();
    return course;
  });
```

**Rules:**
- Every server function that accepts input uses Zod validation via `zodValidator`
- Method: `GET` for reads, `POST` for writes
- Server functions are organized by domain in `src/server/functions/`
- One domain per file: `courses.ts`, `lessons.ts`, `quizzes.ts`, etc.
- Always return data — don't return `void` from GET functions
- Use `.returning()` on INSERT/UPDATE to return the created/updated row

## Database Patterns (Drizzle)

### Schema definition
```typescript
export const courses = pgTable("courses", {
  id: integer().primaryKey().generatedAlwaysAsIdentity(),
  tenantId: integer().notNull().references(() => tenants.id, { onDelete: "cascade" }),
  title: varchar({ length: 255 }).notNull(),
  status: courseStatusEnum().default("draft").notNull(),
  createdAt: timestamp().defaultNow().notNull(),
  updatedAt: timestamp().defaultNow().notNull(),
});
```

**Rules:**
- Use `integer().primaryKey().generatedAlwaysAsIdentity()` for IDs (not `serial()`)
- Always include `createdAt` and `updatedAt` timestamps
- Use `references()` for foreign keys with appropriate `onDelete` behavior
- Use Drizzle enums (`pgEnum`) for fixed value sets
- JSONB for semi-structured data (quiz questions) — `jsonb().$type<T>()`
- DB connection uses `casing: 'snake_case'` — write camelCase in TypeScript

### Query patterns
```typescript
// Always scope by tenant_id
const result = await db
  .select()
  .from(courses)
  .where(eq(courses.tenantId, tenantId));

// Use .limit(1) with destructuring for single-row queries
const [course] = await db
  .select()
  .from(courses)
  .where(eq(courses.id, id))
  .limit(1);

// Return null (not throw) when not found
return course ?? null;
```

**Rules:**
- Every tenant-scoped query must include `WHERE tenant_id = ?`
- Use `eq()`, `and()`, `count()` from `drizzle-orm`
- Destructure single-row results with `const [row] = ...`
- Return `null` for not-found, don't throw errors for missing data

## Component Patterns

### shadcn/ui usage
```tsx
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
```

- Import from `@/components/ui/*`
- Use shadcn variants: `<Button variant="outline" size="sm">`
- Compose shadcn primitives — don't wrap them in custom abstractions
- Use `cn()` from `@/lib/utils` for conditional classes

### Page structure
```tsx
function CoursesPage() {
  return (
    <div className="space-y-4">
      {/* Header with title + action */}
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-bold">Page Title</h1>
        <Button>Action</Button>
      </div>
      {/* Content */}
      ...
    </div>
  );
}
```

### Forms
```tsx
function NewCoursePage() {
  const [title, setTitle] = useState("");

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    await createCourse({ data: { title, tenantId } });
    navigate({ to: "/courses" });
  }

  return (
    <Card className="max-w-lg">
      <CardHeader><CardTitle>Title</CardTitle></CardHeader>
      <CardContent>
        <form onSubmit={handleSubmit} className="space-y-4">
          <div className="space-y-2">
            <Label>Label</Label>
            <Input value={title} onChange={(e) => setTitle(e.target.value)} required />
          </div>
          <Button type="submit">Simpan</Button>
        </form>
      </CardContent>
    </Card>
  );
}
```

**Rules:**
- Use `useState` for form state (no form libraries for MVP)
- Forms wrap content in `<Card>` with `max-w-lg`
- Use `space-y-4` for form spacing, `space-y-2` for label+input groups
- Submit buttons use Indonesian labels: "Simpan", "Kirim", "Tambah"
- After successful mutation, navigate away or reload

## Auth Patterns

### Accessing session in routes
```typescript
// In loader (server-side)
loader: async ({ context }) => {
  const tenantId = context.session.profile.tenantId;
}

// In component (client-side)
const { session } = Route.useRouteContext();
```

### Protecting server functions
```typescript
// Use ensureSession() at the start of sensitive server functions
export const createCourse = createServerFn({ method: "POST" })
  .handler(async ({ data }) => {
    const session = await ensureSession();
    // session.profile.role, session.profile.tenantId available
  });
```

## State Management

- **No client-side state libraries** (no Redux, Zustand, etc.)
- Data comes from route `loader` (server-side fetching)
- Form state uses `useState`
- After mutations: navigate to another page or `window.location.reload()` for simplicity
- Session data flows through route context (set by `_auth` layout's `beforeLoad`)

## Error Handling

- Server functions: let errors propagate (TanStack Start handles them)
- Not-found queries: return `null`, render "not found" message in component
- Form errors: catch in `handleSubmit`, set error state, display inline
- Auth errors: redirect to `/login` via `throw redirect()`
- Don't add try/catch around every operation — only where you handle the error meaningfully

## File Size

- Keep files focused. One component per file, one domain per server function file.
- If a route file exceeds ~200 lines, extract components into `src/components/`
- If a server function file exceeds ~150 lines, it's doing too much — split by sub-domain

## What NOT to Do

- Don't add features not in the spec
- Don't create abstractions for one-time use
- Don't add comments explaining obvious code
- Don't use `any` type
- Don't use relative imports (use `@/` alias)
- Don't store state in global variables
- Don't use `useEffect` for data fetching (use route `loader`)
- Don't add error boundaries or loading states beyond what's specified
- Don't add i18n infrastructure (hardcode Indonesian for now)
