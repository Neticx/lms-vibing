# Task 08: Member Management

## Summary
Create server functions and pages for Koperasi Admin to add/remove learners and view their progress.

## Prerequisites
- Task 05 (Protected Layouts & RBAC) — completed and committed
- Task 07 (Koperasi Management) — completed and committed

## Goal
Koperasi Admin can list members, add new learners (creates auth user + LMS profile), and view individual member progress.

## Files to Create
- `src/server/functions/members.ts`
- `src/routes/_auth/members.tsx`
- `src/routes/_auth/members.$id.tsx`

## Steps

### Step 1: Create src/server/functions/members.ts
- [ ] Write `src/server/functions/members.ts`:
```typescript
import { createServerFn } from "@tanstack/react-start";
import { db } from "@/lib/db";
import { lmsProfiles, enrollments, courses } from "@/lib/db/schema";
import { eq } from "drizzle-orm";
import { z } from "zod";
import { zodValidator } from "@tanstack/zod-adapter";
import { auth } from "@/lib/auth";

const addMemberSchema = z.object({
  tenantId: z.number(),
  koperasiId: z.number(),
  name: z.string().min(1),
  email: z.string().email(),
  password: z.string().min(6),
  role: z.enum(["koperasi_admin", "learner"]).default("learner"),
});

export const listMembers = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ koperasiId: z.number() })))
  .handler(async ({ data }) => {
    return db.select().from(lmsProfiles).where(eq(lmsProfiles.koperasiId, data.koperasiId)).orderBy(lmsProfiles.createdAt);
  });

export const addMember = createServerFn({ method: "POST" })
  .inputValidator(zodValidator(addMemberSchema))
  .handler(async ({ data }) => {
    const authUser = await auth.api.signUpEmail({
      body: { name: data.name, email: data.email, password: data.password },
    });
    if (!authUser?.user) throw new Error("Gagal membuat akun pengguna");
    const [profile] = await db.insert(lmsProfiles).values({
      authUserId: authUser.user.id,
      tenantId: data.tenantId,
      koperasiId: data.koperasiId,
      role: data.role,
    }).returning();
    return profile;
  });

export const removeMember = createServerFn({ method: "POST" })
  .inputValidator(zodValidator(z.object({ profileId: z.number() })))
  .handler(async ({ data }) => {
    await db.delete(lmsProfiles).where(eq(lmsProfiles.id, data.profileId));
  });

export const getMemberProgress = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ authUserId: z.string() })))
  .handler(async ({ data }) => {
    return db.select({ enrollment: enrollments, courseTitle: courses.title })
      .from(enrollments)
      .innerJoin(courses, eq(enrollments.courseId, courses.id))
      .where(eq(enrollments.userId, data.authUserId));
  });
```

### Step 2: Create src/routes/_auth/members.tsx
- [ ] Write `src/routes/_auth/members.tsx`:
```tsx
import { createFileRoute } from "@tanstack/react-router";
import { useState } from "react";
import { listMembers, addMember } from "@/server/functions/members";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Badge } from "@/components/ui/badge";
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from "@/components/ui/table";
import { Dialog, DialogContent, DialogHeader, DialogTitle, DialogTrigger } from "@/components/ui/dialog";
import { Plus } from "lucide-react";

export const Route = createFileRoute("/_auth/members")({
  loader: async ({ context }) => {
    const koperasiId = context.session.profile.koperasiId;
    if (!koperasiId) return [];
    return listMembers({ data: { koperasiId } });
  },
  component: MembersPage,
});

function MembersPage() {
  const members = Route.useLoaderData();
  const { session } = Route.useRouteContext();
  const [open, setOpen] = useState(false);
  const [form, setForm] = useState({ name: "", email: "", password: "" });
  function update(field: string, value: string) { setForm((prev) => ({ ...prev, [field]: value })); }

  async function handleAdd(e: React.FormEvent) {
    e.preventDefault();
    await addMember({ data: { ...form, tenantId: session.profile.tenantId!, koperasiId: session.profile.koperasiId!, role: "learner" } });
    setOpen(false);
    setForm({ name: "", email: "", password: "" });
    window.location.reload();
  }

  return (
    <div className="space-y-4">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-bold">Anggota</h1>
        <Dialog open={open} onOpenChange={setOpen}>
          <DialogTrigger asChild><Button><Plus className="mr-2 h-4 w-4" />Tambah Anggota</Button></DialogTrigger>
          <DialogContent>
            <DialogHeader><DialogTitle>Tambah Anggota Baru</DialogTitle></DialogHeader>
            <form onSubmit={handleAdd} className="space-y-4">
              <div className="space-y-2"><Label>Nama</Label><Input value={form.name} onChange={(e) => update("name", e.target.value)} required /></div>
              <div className="space-y-2"><Label>Email</Label><Input type="email" value={form.email} onChange={(e) => update("email", e.target.value)} required /></div>
              <div className="space-y-2"><Label>Password</Label><Input type="password" value={form.password} onChange={(e) => update("password", e.target.value)} required minLength={6} /></div>
              <Button type="submit">Simpan</Button>
            </form>
          </DialogContent>
        </Dialog>
      </div>
      <Table>
        <TableHeader><TableRow><TableHead>User ID</TableHead><TableHead>Role</TableHead></TableRow></TableHeader>
        <TableBody>
          {members.map((m) => (
            <TableRow key={m.id}>
              <TableCell className="font-mono text-sm">{m.authUserId}</TableCell>
              <TableCell><Badge variant="secondary">{m.role}</Badge></TableCell>
            </TableRow>
          ))}
        </TableBody>
      </Table>
    </div>
  );
}
```

### Step 3: Create src/routes/_auth/members.$id.tsx
- [ ] Write `src/routes/_auth/members.$id.tsx`:
```tsx
import { createFileRoute } from "@tanstack/react-router";
import { getMemberProgress } from "@/server/functions/members";
import { Card, CardContent } from "@/components/ui/card";
import { Badge } from "@/components/ui/badge";
import { Progress } from "@/components/ui/progress";

export const Route = createFileRoute("/_auth/members/$id")({
  loader: async ({ params }) => getMemberProgress({ data: { authUserId: params.id } }),
  component: MemberDetailPage,
});

function MemberDetailPage() {
  const progressData = Route.useLoaderData();
  return (
    <div className="space-y-4">
      <h1 className="text-2xl font-bold">Detail Anggota</h1>
      <div className="space-y-3">
        {progressData.map((p) => (
          <Card key={p.enrollment.id}>
            <CardContent className="flex items-center justify-between py-4">
              <div>
                <p className="font-medium">{p.courseTitle}</p>
                <Badge variant="secondary">{p.enrollment.status}</Badge>
              </div>
              <div className="w-32">
                <Progress value={p.enrollment.progressPercent} />
                <p className="mt-1 text-center text-xs text-muted-foreground">{p.enrollment.progressPercent}%</p>
              </div>
            </CardContent>
          </Card>
        ))}
        {progressData.length === 0 && <p className="text-muted-foreground">Belum ada kursus yang diambil.</p>}
      </div>
    </div>
  );
}
```

### Step 4: Commit
- [ ] Run:
```bash
git add src/server/functions/members.ts src/routes/_auth/members*
git commit -m "feat: member management — add/remove learners, view progress"
```

## Verification
- [ ] TypeScript compiles without errors
- [ ] `/members` lists members of the Koperasi Admin's Koperasi
- [ ] "Tambah Anggota" dialog creates a new user + profile
- [ ] `/members/:id` shows member's course progress

## Commit
```
feat: member management — add/remove learners, view progress
```
