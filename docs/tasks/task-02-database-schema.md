# Task 02: Database Schema & Connection

## Summary
Define all database tables using Drizzle ORM and set up the PostgreSQL connection.

## Prerequisites
- Task 01 (Project Scaffolding) — completed and committed

## Goal
All 12 database tables defined in Drizzle schema, DB connection configured, schema pushed to PostgreSQL.

## Files to Create
- `src/lib/db/schema.ts`
- `src/lib/db/index.ts`
- `drizzle.config.ts`

## Steps

### Step 1: Create drizzle.config.ts
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/drizzle.config.ts`:
```typescript
import "dotenv/config";
import { defineConfig } from "drizzle-kit";

export default defineConfig({
  out: "./drizzle",
  schema: "./src/lib/db/schema.ts",
  dialect: "postgresql",
  dbCredentials: {
    url: process.env.DATABASE_URL!,
  },
});
```

### Step 2: Create src/lib/db/schema.ts
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/src/lib/db/schema.ts`:
```typescript
import {
  boolean,
  integer,
  jsonb,
  pgEnum,
  pgTable,
  text,
  timestamp,
  varchar,
} from "drizzle-orm/pg-core";

// --- Enums ---

export const userRoleEnum = pgEnum("user_role", [
  "super_admin",
  "dinas_admin",
  "koperasi_admin",
  "learner",
]);

export const courseStatusEnum = pgEnum("course_status", [
  "draft",
  "published",
  "archived",
]);

export const lessonTypeEnum = pgEnum("lesson_type", [
  "video",
  "text",
  "video_text",
]);

export const enrollmentStatusEnum = pgEnum("enrollment_status", [
  "in_progress",
  "completed",
]);

// --- Tenants ---

export const tenants = pgTable("tenants", {
  id: integer().primaryKey().generatedAlwaysAsIdentity(),
  name: varchar({ length: 255 }).notNull(),
  slug: varchar({ length: 100 }).notNull().unique(),
  logoUrl: text(),
  primaryColor: varchar({ length: 7 }).default("#dc2626"),
  createdAt: timestamp().defaultNow().notNull(),
  updatedAt: timestamp().defaultNow().notNull(),
});

export const tenantDomains = pgTable("tenant_domains", {
  id: integer().primaryKey().generatedAlwaysAsIdentity(),
  tenantId: integer()
    .notNull()
    .references(() => tenants.id, { onDelete: "cascade" }),
  domain: varchar({ length: 255 }).notNull().unique(),
  verified: boolean().default(false).notNull(),
  createdAt: timestamp().defaultNow().notNull(),
});

// --- Koperasi ---

export const koperasi = pgTable("koperasi", {
  id: integer().primaryKey().generatedAlwaysAsIdentity(),
  tenantId: integer()
    .notNull()
    .references(() => tenants.id, { onDelete: "cascade" }),
  name: varchar({ length: 255 }).notNull(),
  code: varchar({ length: 50 }).notNull(),
  address: text(),
  village: varchar({ length: 255 }),
  district: varchar({ length: 255 }),
  createdAt: timestamp().defaultNow().notNull(),
  updatedAt: timestamp().defaultNow().notNull(),
});

// --- Users (LMS Profile — extends Better Auth user) ---

export const lmsProfiles = pgTable("lms_profiles", {
  id: integer().primaryKey().generatedAlwaysAsIdentity(),
  authUserId: text().notNull().unique(),
  tenantId: integer().references(() => tenants.id, { onDelete: "cascade" }),
  koperasiId: integer().references(() => koperasi.id, { onDelete: "set null" }),
  role: userRoleEnum().notNull().default("learner"),
  createdAt: timestamp().defaultNow().notNull(),
  updatedAt: timestamp().defaultNow().notNull(),
});

// --- Courses ---

export const courses = pgTable("courses", {
  id: integer().primaryKey().generatedAlwaysAsIdentity(),
  tenantId: integer()
    .notNull()
    .references(() => tenants.id, { onDelete: "cascade" }),
  title: varchar({ length: 255 }).notNull(),
  description: text(),
  thumbnailUrl: text(),
  status: courseStatusEnum().default("draft").notNull(),
  createdAt: timestamp().defaultNow().notNull(),
  updatedAt: timestamp().defaultNow().notNull(),
});

// --- Lessons ---

export const lessons = pgTable("lessons", {
  id: integer().primaryKey().generatedAlwaysAsIdentity(),
  courseId: integer()
    .notNull()
    .references(() => courses.id, { onDelete: "cascade" }),
  title: varchar({ length: 255 }).notNull(),
  order: integer().notNull().default(0),
  type: lessonTypeEnum().notNull().default("video"),
  videoUrl: text(),
  durationSeconds: integer(),
  textContent: text(),
  createdAt: timestamp().defaultNow().notNull(),
  updatedAt: timestamp().defaultNow().notNull(),
});

// --- Quizzes ---

export type QuizQuestion = {
  question: string;
  options: string[];
  correctAnswer: number;
};

export const quizzes = pgTable("quizzes", {
  id: integer().primaryKey().generatedAlwaysAsIdentity(),
  lessonId: integer()
    .notNull()
    .references(() => lessons.id, { onDelete: "cascade" }),
  title: varchar({ length: 255 }).notNull(),
  passingScore: integer().notNull().default(70),
  questions: jsonb().$type<QuizQuestion[]>().notNull().default([]),
});

// --- Course Assignments ---

export const courseAssignments = pgTable("course_assignments", {
  id: integer().primaryKey().generatedAlwaysAsIdentity(),
  courseId: integer()
    .notNull()
    .references(() => courses.id, { onDelete: "cascade" }),
  koperasiId: integer()
    .notNull()
    .references(() => koperasi.id, { onDelete: "cascade" }),
  assignedAt: timestamp().defaultNow().notNull(),
});

// --- Enrollments ---

export const enrollments = pgTable("enrollments", {
  id: integer().primaryKey().generatedAlwaysAsIdentity(),
  userId: text().notNull(),
  courseId: integer()
    .notNull()
    .references(() => courses.id, { onDelete: "cascade" }),
  progressPercent: integer().default(0).notNull(),
  status: enrollmentStatusEnum().default("in_progress").notNull(),
  enrolledAt: timestamp().defaultNow().notNull(),
  completedAt: timestamp(),
});

// --- Lesson Progress ---

export const lessonProgress = pgTable("lesson_progress", {
  id: integer().primaryKey().generatedAlwaysAsIdentity(),
  enrollmentId: integer()
    .notNull()
    .references(() => enrollments.id, { onDelete: "cascade" }),
  lessonId: integer()
    .notNull()
    .references(() => lessons.id, { onDelete: "cascade" }),
  watchedSeconds: integer(),
  completed: boolean().default(false).notNull(),
  quizScore: integer(),
  quizPassed: boolean(),
});

// --- Certificates ---

export const certificates = pgTable("certificates", {
  id: integer().primaryKey().generatedAlwaysAsIdentity(),
  enrollmentId: integer()
    .notNull()
    .references(() => enrollments.id, { onDelete: "cascade" }),
  userId: text().notNull(),
  courseId: integer()
    .notNull()
    .references(() => courses.id, { onDelete: "cascade" }),
  certificateNumber: varchar({ length: 50 }).notNull().unique(),
  issuedAt: timestamp().defaultNow().notNull(),
  pdfUrl: text(),
});
```

### Step 3: Create src/lib/db/index.ts
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/src/lib/db/index.ts`:
```typescript
import "dotenv/config";
import { drizzle } from "drizzle-orm/node-postgres";
import * as schema from "./schema";

export const db = drizzle(process.env.DATABASE_URL!, {
  schema,
  casing: "snake_case",
});
```

### Step 4: Generate and push schema
- [ ] Run:
```bash
npx drizzle-kit generate
npx drizzle-kit push
```
Verify all tables exist in your PostgreSQL database.

### Step 5: Commit
- [ ] Run:
```bash
git add src/lib/db/ drizzle.config.ts drizzle/
git commit -m "feat: database schema — all tables for multi-tenant LMS"
```

## Verification
- [ ] `npx drizzle-kit push` completes without errors
- [ ] All 12 tables exist in the database: tenants, tenant_domains, koperasi, lms_profiles, courses, lessons, quizzes, course_assignments, enrollments, lesson_progress, certificates (plus Better Auth tables)
- [ ] TypeScript compiles: `npx tsc --noEmit` passes

## Commit
```
feat: database schema — all tables for multi-tenant LMS
```
