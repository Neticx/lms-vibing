# Task 14: Dashboard & Reports

## Summary
Create role-based dashboards and completion reports with CSV export for Dinas Admin.

## Prerequisites
- Task 05 (Protected Layouts & RBAC) — completed and committed

## Goal
Dinas Admin sees stats (koperasi count, learners, courses, completions) and a per-koperasi completion report with CSV export. Koperasi Admin sees their own stats.

## Files to Create
- `src/server/functions/reports.ts`
- `src/components/dashboard/stats-card.tsx`
- `src/routes/_auth/dashboard.tsx`
- `src/routes/_auth/reports.tsx`

## Steps

### Step 1: Create src/server/functions/reports.ts
- [ ] Write the file with: getDinasStats (counts koperasi, learners, courses, completions by tenantId), getKoperasiStats (members, enrollments, completions by koperasiId), getCompletionReport (per-koperasi breakdown with completion rate)

```typescript
import { createServerFn } from "@tanstack/react-start";
import { db } from "@/lib/db";
import { koperasi, lmsProfiles, enrollments, courses } from "@/lib/db/schema";
import { eq, and, count } from "drizzle-orm";
import { z } from "zod";
import { zodValidator } from "@tanstack/zod-adapter";

export const getDinasStats = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ tenantId: z.number() })))
  .handler(async ({ data }) => {
    const [koperasiCount] = await db.select({ count: count() }).from(koperasi).where(eq(koperasi.tenantId, data.tenantId));
    const [learnerCount] = await db.select({ count: count() }).from(lmsProfiles).where(and(eq(lmsProfiles.tenantId, data.tenantId), eq(lmsProfiles.role, "learner")));
    const [courseCount] = await db.select({ count: count() }).from(courses).where(eq(courses.tenantId, data.tenantId));
    const [completedCount] = await db.select({ count: count() }).from(enrollments).innerJoin(courses, eq(enrollments.courseId, courses.id)).where(and(eq(courses.tenantId, data.tenantId), eq(enrollments.status, "completed")));
    return { koperasi: koperasiCount.count, learners: learnerCount.count, courses: courseCount.count, completions: completedCount.count };
  });

export const getKoperasiStats = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ koperasiId: z.number() })))
  .handler(async ({ data }) => {
    const [memberCount] = await db.select({ count: count() }).from(lmsProfiles).where(eq(lmsProfiles.koperasiId, data.koperasiId));
    const members = await db.select().from(lmsProfiles).where(eq(lmsProfiles.koperasiId, data.koperasiId));
    let completions = 0;
    let totalEnrollments = 0;
    for (const m of members) {
      const userEnrollments = await db.select().from(enrollments).where(eq(enrollments.userId, m.authUserId));
      totalEnrollments += userEnrollments.length;
      completions += userEnrollments.filter((e) => e.status === "completed").length;
    }
    return { members: memberCount.count, enrollments: totalEnrollments, completions };
  });

export const getCompletionReport = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ tenantId: z.number() })))
  .handler(async ({ data }) => {
    const koperasiList = await db.select().from(koperasi).where(eq(koperasi.tenantId, data.tenantId));
    const report = [];
    for (const k of koperasiList) {
      const members = await db.select().from(lmsProfiles).where(and(eq(lmsProfiles.koperasiId, k.id), eq(lmsProfiles.role, "learner")));
      let totalEnrollments = 0;
      let completions = 0;
      for (const m of members) {
        const userEnrollments = await db.select().from(enrollments).where(eq(enrollments.userId, m.authUserId));
        totalEnrollments += userEnrollments.length;
        completions += userEnrollments.filter((e) => e.status === "completed").length;
      }
      report.push({
        koperasiName: k.name, koperasiCode: k.code, memberCount: members.length,
        enrollments: totalEnrollments, completions,
        completionRate: totalEnrollments > 0 ? Math.round((completions / totalEnrollments) * 100) : 0,
      });
    }
    return report;
  });
```

### Step 2: Create src/components/dashboard/stats-card.tsx
- [ ] Write the file:
```tsx
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import type { LucideIcon } from "lucide-react";

type Props = { label: string; value: number | string; icon: LucideIcon };

export function StatsCard({ label, value, icon: Icon }: Props) {
  return (
    <Card>
      <CardHeader className="flex flex-row items-center justify-between pb-2">
        <CardTitle className="text-sm font-medium">{label}</CardTitle>
        <Icon className="h-4 w-4 text-muted-foreground" />
      </CardHeader>
      <CardContent><p className="text-2xl font-bold">{value}</p></CardContent>
    </Card>
  );
}
```

### Step 3: Create src/routes/_auth/dashboard.tsx
- [ ] Write the file — role-based: Dinas Admin gets 4 stat cards, Koperasi Admin gets 3 stat cards, others get welcome message.

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { getDinasStats, getKoperasiStats } from "@/server/functions/reports";
import { StatsCard } from "@/components/dashboard/stats-card";
import { Building2, Users, BookOpen, Award } from "lucide-react";

export const Route = createFileRoute("/_auth/dashboard")({
  loader: async ({ context }) => {
    const { profile } = context.session;
    if (profile.role === "dinas_admin" && profile.tenantId) {
      return { role: "dinas_admin" as const, stats: await getDinasStats({ data: { tenantId: profile.tenantId } }) };
    }
    if (profile.role === "koperasi_admin" && profile.koperasiId) {
      return { role: "koperasi_admin" as const, stats: await getKoperasiStats({ data: { koperasiId: profile.koperasiId } }) };
    }
    return { role: profile.role, stats: null };
  },
  component: DashboardPage,
});

function DashboardPage() {
  const data = Route.useLoaderData();
  if (data.role === "dinas_admin" && data.stats) {
    const s = data.stats;
    return (
      <div className="space-y-4">
        <h1 className="text-2xl font-bold">Dashboard</h1>
        <div className="grid grid-cols-2 gap-4 lg:grid-cols-4">
          <StatsCard label="Koperasi" value={s.koperasi} icon={Building2} />
          <StatsCard label="Peserta" value={s.learners} icon={Users} />
          <StatsCard label="Kursus" value={s.courses} icon={BookOpen} />
          <StatsCard label="Selesai" value={s.completions} icon={Award} />
        </div>
      </div>
    );
  }
  if (data.role === "koperasi_admin" && data.stats) {
    const s = data.stats;
    return (
      <div className="space-y-4">
        <h1 className="text-2xl font-bold">Dashboard</h1>
        <div className="grid grid-cols-3 gap-4">
          <StatsCard label="Anggota" value={s.members} icon={Users} />
          <StatsCard label="Enrollment" value={s.enrollments} icon={BookOpen} />
          <StatsCard label="Selesai" value={s.completions} icon={Award} />
        </div>
      </div>
    );
  }
  return (<div><h1 className="text-2xl font-bold">Dashboard</h1><p className="text-muted-foreground">Selamat datang.</p></div>);
}
```

### Step 4: Create src/routes/_auth/reports.tsx
- [ ] Write the file — table with per-koperasi completion data + CSV export button.

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { getCompletionReport } from "@/server/functions/reports";
import { Button } from "@/components/ui/button";
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from "@/components/ui/table";
import { Download } from "lucide-react";

export const Route = createFileRoute("/_auth/reports")({
  loader: async ({ context }) => {
    const tenantId = context.session.profile.tenantId;
    if (!tenantId) return [];
    return getCompletionReport({ data: { tenantId } });
  },
  component: ReportsPage,
});

function ReportsPage() {
  const report = Route.useLoaderData();
  function exportCsv() {
    const header = "Koperasi,Kode,Anggota,Enrollment,Selesai,Tingkat Penyelesaian\n";
    const rows = report.map((r) => `"${r.koperasiName}","${r.koperasiCode}",${r.memberCount},${r.enrollments},${r.completions},${r.completionRate}%`).join("\n");
    const blob = new Blob([header + rows], { type: "text/csv" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url; a.download = "laporan-kursus.csv"; a.click();
    URL.revokeObjectURL(url);
  }
  return (
    <div className="space-y-4">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-bold">Laporan</h1>
        <Button variant="outline" onClick={exportCsv}><Download className="mr-2 h-4 w-4" />Export CSV</Button>
      </div>
      <Table>
        <TableHeader><TableRow>
          <TableHead>Koperasi</TableHead><TableHead>Kode</TableHead><TableHead className="text-right">Anggota</TableHead>
          <TableHead className="text-right">Enrollment</TableHead><TableHead className="text-right">Selesai</TableHead><TableHead className="text-right">Tingkat Penyelesaian</TableHead>
        </TableRow></TableHeader>
        <TableBody>
          {report.map((r) => (
            <TableRow key={r.koperasiCode}>
              <TableCell>{r.koperasiName}</TableCell><TableCell className="font-mono">{r.koperasiCode}</TableCell>
              <TableCell className="text-right">{r.memberCount}</TableCell><TableCell className="text-right">{r.enrollments}</TableCell>
              <TableCell className="text-right">{r.completions}</TableCell><TableCell className="text-right">{r.completionRate}%</TableCell>
            </TableRow>
          ))}
        </TableBody>
      </Table>
    </div>
  );
}
```

### Step 5: Commit
- [ ] `git add src/server/functions/reports.ts src/components/dashboard/ src/routes/_auth/dashboard.tsx src/routes/_auth/reports.tsx`
- [ ] `git commit -m "feat: dashboard and reports — role-based stats, completion report, CSV export"`

## Verification
- [ ] TypeScript compiles
- [ ] `/dashboard` renders role-appropriate stats
- [ ] `/reports` shows per-koperasi table
- [ ] CSV export downloads a valid file

## Commit
```
feat: dashboard and reports — role-based stats, completion report, CSV export
```
