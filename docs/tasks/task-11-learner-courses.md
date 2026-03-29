# Task 11: Learner Course Catalog

## Summary

Create enrollment server functions and learner pages for "My Courses" and course overview with lesson list and progress indicators.

## Prerequisites

- Task 10 (Course Assignment)

## Goal

Learners see their enrolled courses with progress bars, and can click into a course to view the lesson list with completion checkmarks.

## Files to Create

- `src/server/functions/enrollments.ts`
- `src/routes/_auth/my-courses.tsx`
- `src/routes/_auth/courses.$id.tsx`

---

## Step 1: Create `src/server/functions/enrollments.ts`

```typescript
import { createServerFn } from "@tanstack/react-start";
import { db } from "@/lib/db";
import {
  enrollments,
  courses,
  lessons,
  lessonProgress,
} from "@/lib/db/schema";
import { eq, and, count } from "drizzle-orm";
import { z } from "zod";
import { zodValidator } from "@tanstack/zod-adapter";

export const getMyEnrollments = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ userId: z.string() })))
  .handler(async ({ data }) => {
    return db
      .select({
        enrollment: enrollments,
        courseTitle: courses.title,
        courseDescription: courses.description,
        courseThumbnail: courses.thumbnailUrl,
      })
      .from(enrollments)
      .innerJoin(courses, eq(enrollments.courseId, courses.id))
      .where(eq(enrollments.userId, data.userId))
      .orderBy(enrollments.enrolledAt);
  });

export const getEnrollment = createServerFn({ method: "GET" })
  .inputValidator(
    zodValidator(z.object({ userId: z.string(), courseId: z.number() }))
  )
  .handler(async ({ data }) => {
    const [enrollment] = await db
      .select()
      .from(enrollments)
      .where(
        and(
          eq(enrollments.userId, data.userId),
          eq(enrollments.courseId, data.courseId)
        )
      )
      .limit(1);
    return enrollment ?? null;
  });

export const getLessonProgressList = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ enrollmentId: z.number() })))
  .handler(async ({ data }) => {
    return db
      .select()
      .from(lessonProgress)
      .where(eq(lessonProgress.enrollmentId, data.enrollmentId));
  });

export const updateLessonProgress = createServerFn({ method: "POST" })
  .inputValidator(
    zodValidator(
      z.object({
        enrollmentId: z.number(),
        lessonId: z.number(),
        watchedSeconds: z.number().optional(),
        completed: z.boolean().optional(),
      })
    )
  )
  .handler(async ({ data }) => {
    const [existing] = await db
      .select()
      .from(lessonProgress)
      .where(
        and(
          eq(lessonProgress.enrollmentId, data.enrollmentId),
          eq(lessonProgress.lessonId, data.lessonId)
        )
      )
      .limit(1);

    if (existing) {
      const [updated] = await db
        .update(lessonProgress)
        .set({
          watchedSeconds: data.watchedSeconds ?? existing.watchedSeconds,
          completed: data.completed ?? existing.completed,
        })
        .where(eq(lessonProgress.id, existing.id))
        .returning();
      return updated;
    }

    const [created] = await db
      .insert(lessonProgress)
      .values({
        enrollmentId: data.enrollmentId,
        lessonId: data.lessonId,
        watchedSeconds: data.watchedSeconds ?? 0,
        completed: data.completed ?? false,
      })
      .returning();
    return created;
  });

export const recalcEnrollmentProgress = createServerFn({ method: "POST" })
  .inputValidator(
    zodValidator(z.object({ enrollmentId: z.number(), courseId: z.number() }))
  )
  .handler(async ({ data }) => {
    // Count total lessons in the course
    const [totalResult] = await db
      .select({ count: count() })
      .from(lessons)
      .where(eq(lessons.courseId, data.courseId));

    const total = totalResult.count;
    if (total === 0) return;

    // Count completed lessons
    const [completedResult] = await db
      .select({ count: count() })
      .from(lessonProgress)
      .where(
        and(
          eq(lessonProgress.enrollmentId, data.enrollmentId),
          eq(lessonProgress.completed, true)
        )
      );

    const completed = completedResult.count;
    const percent = Math.round((completed / total) * 100);
    const status = percent >= 100 ? "completed" : "in_progress";

    await db
      .update(enrollments)
      .set({
        progressPercent: percent,
        status,
        completedAt: status === "completed" ? new Date() : null,
      })
      .where(eq(enrollments.id, data.enrollmentId));
  });
```

---

## Step 2: Create `src/routes/_auth/my-courses.tsx`

```tsx
import { createFileRoute, Link } from "@tanstack/react-router";
import { getMyEnrollments } from "@/server/functions/enrollments";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Badge } from "@/components/ui/badge";
import { Progress } from "@/components/ui/progress";

export const Route = createFileRoute("/_auth/my-courses")({
  loader: async ({ context }) => {
    return getMyEnrollments({ data: { userId: context.session.user.id } });
  },
  component: MyCoursesPage,
});

function MyCoursesPage() {
  const enrollments = Route.useLoaderData();

  return (
    <div className="space-y-4">
      <h1 className="text-2xl font-bold">Kursus Saya</h1>
      <div className="grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-3">
        {enrollments.map((e) => (
          <Link
            key={e.enrollment.id}
            to="/courses/$id"
            params={{ id: String(e.enrollment.courseId) }}
          >
            <Card className="cursor-pointer transition-shadow hover:shadow-md">
              <CardHeader>
                <CardTitle className="text-lg">{e.courseTitle}</CardTitle>
              </CardHeader>
              <CardContent>
                <p className="mb-3 text-sm text-muted-foreground">
                  {e.courseDescription ?? ""}
                </p>
                <div className="space-y-1">
                  <div className="flex items-center justify-between text-sm">
                    <span>Progress</span>
                    <Badge variant={e.enrollment.status === "completed" ? "default" : "secondary"}>
                      {e.enrollment.progressPercent}%
                    </Badge>
                  </div>
                  <Progress value={e.enrollment.progressPercent} />
                </div>
              </CardContent>
            </Card>
          </Link>
        ))}
        {enrollments.length === 0 && (
          <p className="text-muted-foreground">
            Belum ada kursus yang tersedia.
          </p>
        )}
      </div>
    </div>
  );
}
```

---

## Step 3: Create `src/routes/_auth/courses.$id.tsx`

```tsx
import { createFileRoute, Link } from "@tanstack/react-router";
import { getCourseWithLessons } from "@/server/functions/courses";
import { getEnrollment, getLessonProgressList } from "@/server/functions/enrollments";
import { Card, CardContent } from "@/components/ui/card";
import { Badge } from "@/components/ui/badge";
import { CheckCircle2, Circle, Video, FileText } from "lucide-react";

export const Route = createFileRoute("/_auth/courses/$id")({
  loader: async ({ params, context }) => {
    const courseId = Number(params.id);
    const [course, enrollment] = await Promise.all([
      getCourseWithLessons({ data: { id: courseId } }),
      getEnrollment({
        data: { userId: context.session.user.id, courseId },
      }),
    ]);

    let progressMap: Record<number, boolean> = {};
    if (enrollment) {
      const progressList = await getLessonProgressList({
        data: { enrollmentId: enrollment.id },
      });
      for (const p of progressList) {
        progressMap[p.lessonId] = p.completed;
      }
    }

    return { course, enrollment, progressMap };
  },
  component: CourseOverviewPage,
});

function CourseOverviewPage() {
  const { course, enrollment, progressMap } = Route.useLoaderData();

  if (!course) return <p>Kursus tidak ditemukan.</p>;

  const typeIcon = { video: Video, text: FileText, video_text: Video };

  return (
    <div className="space-y-6">
      <div>
        <h1 className="text-2xl font-bold">{course.title}</h1>
        <p className="mt-1 text-muted-foreground">{course.description}</p>
      </div>

      <div className="space-y-2">
        {course.lessons.map((lesson, i) => {
          const completed = progressMap[lesson.id] ?? false;
          const Icon = typeIcon[lesson.type] ?? FileText;

          return (
            <Link
              key={lesson.id}
              to="/courses/$id/lessons/$lessonId"
              params={{
                id: String(course.id),
                lessonId: String(lesson.id),
              }}
            >
              <Card className="cursor-pointer transition-shadow hover:shadow-sm">
                <CardContent className="flex items-center gap-4 py-3">
                  {completed ? (
                    <CheckCircle2 className="h-5 w-5 text-green-600" />
                  ) : (
                    <Circle className="h-5 w-5 text-muted-foreground" />
                  )}
                  <Icon className="h-4 w-4 text-muted-foreground" />
                  <div className="flex-1">
                    <p className="font-medium">
                      {i + 1}. {lesson.title}
                    </p>
                  </div>
                  <Badge variant="outline" className="text-xs">
                    {lesson.type}
                  </Badge>
                </CardContent>
              </Card>
            </Link>
          );
        })}
      </div>
    </div>
  );
}
```

---

## Step 4: Add `progress` shadcn component (if not already added)

```bash
npx shadcn add progress
```

---

## Step 5: Commit

```bash
git add src/server/functions/enrollments.ts src/routes/_auth/my-courses.tsx src/routes/_auth/courses.\$id.tsx
git commit -m "feat: learner courses — enrollment list, course overview with progress"
```

---

## Verification

- [ ] TypeScript compiles without errors (`npx tsc --noEmit`)
- [ ] My Courses page shows enrolled courses for the logged-in learner
- [ ] Progress bar reflects `enrollment.progressPercent`
- [ ] Badge shows "completed" styling when status is completed
- [ ] Empty state shown when no enrollments
- [ ] Course overview page shows all lessons in order
- [ ] Completed lessons show green checkmark icon
- [ ] Incomplete lessons show grey circle icon
- [ ] Each lesson links to the lesson viewer page
- [ ] `recalcEnrollmentProgress` correctly calculates percent and sets status to "completed" at 100%
