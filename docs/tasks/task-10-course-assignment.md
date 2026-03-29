# Task 10: Course Assignment

## Summary

Create server functions and page for Dinas Admin to assign courses to Koperasi with auto-enrollment of all learners in that Koperasi.

## Prerequisites

- Task 07 (Koperasi Management)
- Task 09 (Course Builder)

## Goal

Dinas Admin can assign courses to one or more Koperasi. When a course is assigned, all learners in that Koperasi are automatically enrolled in the course.

## Files to Create

- `src/server/functions/assignments.ts`
- `src/routes/_auth/courses.$id.assign.tsx`

---

## Step 1: Create `src/server/functions/assignments.ts`

```typescript
import { createServerFn } from "@tanstack/react-start";
import { db } from "@/lib/db";
import {
  courseAssignments,
  koperasi,
  enrollments,
  lmsProfiles,
} from "@/lib/db/schema";
import { eq, and, inArray } from "drizzle-orm";
import { z } from "zod";
import { zodValidator } from "@tanstack/zod-adapter";

export const getAssignments = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ courseId: z.number() })))
  .handler(async ({ data }) => {
    return db
      .select({
        assignment: courseAssignments,
        koperasiName: koperasi.name,
      })
      .from(courseAssignments)
      .innerJoin(koperasi, eq(courseAssignments.koperasiId, koperasi.id))
      .where(eq(courseAssignments.courseId, data.courseId));
  });

export const assignCourse = createServerFn({ method: "POST" })
  .inputValidator(
    zodValidator(
      z.object({
        courseId: z.number(),
        koperasiIds: z.array(z.number()).min(1),
      })
    )
  )
  .handler(async ({ data }) => {
    // 1. Create assignments
    const values = data.koperasiIds.map((koperasiId) => ({
      courseId: data.courseId,
      koperasiId,
    }));
    await db.insert(courseAssignments).values(values).onConflictDoNothing();

    // 2. Auto-enroll all learners in those koperasi
    for (const koperasiId of data.koperasiIds) {
      const members = await db
        .select()
        .from(lmsProfiles)
        .where(
          and(
            eq(lmsProfiles.koperasiId, koperasiId),
            eq(lmsProfiles.role, "learner")
          )
        );

      const enrollmentValues = members.map((m) => ({
        userId: m.authUserId,
        courseId: data.courseId,
      }));

      if (enrollmentValues.length > 0) {
        await db
          .insert(enrollments)
          .values(enrollmentValues)
          .onConflictDoNothing();
      }
    }
  });

export const unassignCourse = createServerFn({ method: "POST" })
  .inputValidator(
    zodValidator(z.object({ assignmentId: z.number() }))
  )
  .handler(async ({ data }) => {
    await db
      .delete(courseAssignments)
      .where(eq(courseAssignments.id, data.assignmentId));
  });
```

---

## Step 2: Create `src/routes/_auth/courses.$id.assign.tsx`

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { useState } from "react";
import { getCourse } from "@/server/functions/courses";
import { listKoperasi } from "@/server/functions/koperasi";
import { getAssignments, assignCourse } from "@/server/functions/assignments";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Badge } from "@/components/ui/badge";

export const Route = createFileRoute("/_auth/courses/$id/assign")({
  loader: async ({ params, context }) => {
    const courseId = Number(params.id);
    const tenantId = context.session.profile.tenantId!;
    const [course, koperasiList, assignments] = await Promise.all([
      getCourse({ data: { id: courseId } }),
      listKoperasi({ data: { tenantId } }),
      getAssignments({ data: { courseId } }),
    ]);
    return { course, koperasiList, assignments };
  },
  component: AssignCoursePage,
});

function AssignCoursePage() {
  const { course, koperasiList, assignments } = Route.useLoaderData();
  const [selected, setSelected] = useState<number[]>([]);

  if (!course) return <p>Kursus tidak ditemukan.</p>;

  const assignedIds = new Set(assignments.map((a) => a.assignment.koperasiId));
  const unassigned = koperasiList.filter((k) => !assignedIds.has(k.id));

  function toggleSelect(id: number) {
    setSelected((prev) =>
      prev.includes(id) ? prev.filter((x) => x !== id) : [...prev, id]
    );
  }

  async function handleAssign() {
    if (selected.length === 0) return;
    await assignCourse({ data: { courseId: course!.id, koperasiIds: selected } });
    window.location.reload();
  }

  return (
    <div className="space-y-6">
      <h1 className="text-2xl font-bold">Assign: {course.title}</h1>

      {/* Already assigned */}
      <Card>
        <CardHeader>
          <CardTitle>Sudah Di-assign ({assignments.length})</CardTitle>
        </CardHeader>
        <CardContent>
          <div className="flex flex-wrap gap-2">
            {assignments.map((a) => (
              <Badge key={a.assignment.id}>{a.koperasiName}</Badge>
            ))}
            {assignments.length === 0 && (
              <p className="text-sm text-muted-foreground">Belum ada.</p>
            )}
          </div>
        </CardContent>
      </Card>

      {/* Available to assign */}
      <Card>
        <CardHeader>
          <CardTitle>Pilih Koperasi</CardTitle>
        </CardHeader>
        <CardContent className="space-y-2">
          {unassigned.map((k) => (
            <label key={k.id} className="flex items-center gap-3 cursor-pointer">
              <input
                type="checkbox"
                checked={selected.includes(k.id)}
                onChange={() => toggleSelect(k.id)}
              />
              <span>{k.name}</span>
              <span className="text-sm text-muted-foreground">({k.code})</span>
            </label>
          ))}
          {unassigned.length === 0 && (
            <p className="text-sm text-muted-foreground">
              Semua koperasi sudah di-assign.
            </p>
          )}
          {unassigned.length > 0 && (
            <Button onClick={handleAssign} disabled={selected.length === 0} className="mt-4">
              Assign ({selected.length}) Koperasi
            </Button>
          )}
        </CardContent>
      </Card>
    </div>
  );
}
```

---

## Step 3: Commit

```bash
git add src/server/functions/assignments.ts src/routes/_auth/courses*assign*
git commit -m "feat: course assignment — assign courses to koperasi with auto-enrollment"
```

---

## Verification

- [ ] TypeScript compiles without errors (`npx tsc --noEmit`)
- [ ] Assign page loads showing already-assigned koperasi
- [ ] Unassigned koperasi show up as checkboxes
- [ ] After assigning, koperasi appears in the "Sudah Di-assign" list
- [ ] Learners in the assigned koperasi are auto-enrolled (check `enrollments` table)
- [ ] Assigning a koperasi that is already assigned does not create duplicate rows (`onConflictDoNothing`)
- [ ] Learners already enrolled are not duplicated (`onConflictDoNothing`)
