# Task 07: Koperasi Management

## Summary
Create server functions and pages for Dinas Admin to manage Koperasi (cooperatives) under their tenant.

## Prerequisites
- Task 05 (Protected Layouts & RBAC) — completed and committed

## Goal
Dinas Admin can list, create, view detail, and delete Koperasi. Koperasi detail page shows its members.

## Files to Create
- `src/server/functions/koperasi.ts`
- `src/routes/_auth/koperasi.tsx`
- `src/routes/_auth/koperasi.new.tsx`
- `src/routes/_auth/koperasi.$id.tsx`

## Steps

### Step 1: Create src/server/functions/koperasi.ts
- [ ] Write `src/server/functions/koperasi.ts`:
```typescript
import { createServerFn } from "@tanstack/react-start";
import { db } from "@/lib/db";
import { koperasi, lmsProfiles } from "@/lib/db/schema";
import { eq } from "drizzle-orm";
import { z } from "zod";
import { zodValidator } from "@tanstack/zod-adapter";

const createKoperasiSchema = z.object({
  tenantId: z.number(),
  name: z.string().min(1),
  code: z.string().min(1),
  address: z.string().optional(),
  village: z.string().optional(),
  district: z.string().optional(),
});

export const listKoperasi = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ tenantId: z.number() })))
  .handler(async ({ data }) => {
    return db.select().from(koperasi).where(eq(koperasi.tenantId, data.tenantId)).orderBy(koperasi.name);
  });

export const getKoperasi = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ id: z.number() })))
  .handler(async ({ data }) => {
    const [row] = await db.select().from(koperasi).where(eq(koperasi.id, data.id)).limit(1);
    return row ?? null;
  });

export const createKoperasi = createServerFn({ method: "POST" })
  .inputValidator(zodValidator(createKoperasiSchema))
  .handler(async ({ data }) => {
    const [row] = await db.insert(koperasi).values(data).returning();
    return row;
  });

export const updateKoperasi = createServerFn({ method: "POST" })
  .inputValidator(zodValidator(z.object({
    id: z.number(),
    name: z.string().min(1).optional(),
    code: z.string().min(1).optional(),
    address: z.string().optional(),
    village: z.string().optional(),
    district: z.string().optional(),
  })))
  .handler(async ({ data }) => {
    const { id, ...updates } = data;
    const [row] = await db.update(koperasi).set({ ...updates, updatedAt: new Date() }).where(eq(koperasi.id, id)).returning();
    return row;
  });

export const deleteKoperasi = createServerFn({ method: "POST" })
  .inputValidator(zodValidator(z.object({ id: z.number() })))
  .handler(async ({ data }) => {
    await db.delete(koperasi).where(eq(koperasi.id, data.id));
  });

export const getKoperasiMembers = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ koperasiId: z.number() })))
  .handler(async ({ data }) => {
    return db.select().from(lmsProfiles).where(eq(lmsProfiles.koperasiId, data.koperasiId));
  });
```

### Step 2: Create src/routes/_auth/koperasi.tsx
- [ ] Write `src/routes/_auth/koperasi.tsx`:
```tsx
import { createFileRoute, Link } from "@tanstack/react-router";
import { listKoperasi } from "@/server/functions/koperasi";
import { Button } from "@/components/ui/button";
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from "@/components/ui/table";
import { Plus } from "lucide-react";

export const Route = createFileRoute("/_auth/koperasi")({
  loader: async ({ context }) => {
    const tenantId = context.session.profile.tenantId;
    if (!tenantId) return [];
    return listKoperasi({ data: { tenantId } });
  },
  component: KoperasiListPage,
});

function KoperasiListPage() {
  const koperasiList = Route.useLoaderData();
  return (
    <div className="space-y-4">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-bold">Daftar Koperasi</h1>
        <Button asChild><Link to="/koperasi/new"><Plus className="mr-2 h-4 w-4" />Tambah Koperasi</Link></Button>
      </div>
      <Table>
        <TableHeader>
          <TableRow>
            <TableHead>Nama</TableHead><TableHead>Kode</TableHead><TableHead>Desa</TableHead><TableHead>Kecamatan</TableHead>
          </TableRow>
        </TableHeader>
        <TableBody>
          {koperasiList.map((k) => (
            <TableRow key={k.id}>
              <TableCell><Link to="/koperasi/$id" params={{ id: String(k.id) }} className="text-primary hover:underline">{k.name}</Link></TableCell>
              <TableCell className="font-mono">{k.code}</TableCell>
              <TableCell>{k.village}</TableCell>
              <TableCell>{k.district}</TableCell>
            </TableRow>
          ))}
        </TableBody>
      </Table>
    </div>
  );
}
```

### Step 3: Create src/routes/_auth/koperasi.new.tsx
- [ ] Write `src/routes/_auth/koperasi.new.tsx`:
```tsx
import { createFileRoute, useNavigate } from "@tanstack/react-router";
import { useState } from "react";
import { createKoperasi } from "@/server/functions/koperasi";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export const Route = createFileRoute("/_auth/koperasi/new")({ component: NewKoperasiPage });

function NewKoperasiPage() {
  const navigate = useNavigate();
  const { session } = Route.useRouteContext();
  const [form, setForm] = useState({ name: "", code: "", address: "", village: "", district: "" });
  function update(field: string, value: string) { setForm((prev) => ({ ...prev, [field]: value })); }

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    await createKoperasi({ data: { ...form, tenantId: session.profile.tenantId! } });
    navigate({ to: "/koperasi" });
  }

  return (
    <Card className="max-w-lg">
      <CardHeader><CardTitle>Tambah Koperasi Baru</CardTitle></CardHeader>
      <CardContent>
        <form onSubmit={handleSubmit} className="space-y-4">
          <div className="space-y-2"><Label>Nama Koperasi</Label><Input value={form.name} onChange={(e) => update("name", e.target.value)} required /></div>
          <div className="space-y-2"><Label>Kode</Label><Input value={form.code} onChange={(e) => update("code", e.target.value)} required /></div>
          <div className="space-y-2"><Label>Alamat</Label><Input value={form.address} onChange={(e) => update("address", e.target.value)} /></div>
          <div className="grid grid-cols-2 gap-4">
            <div className="space-y-2"><Label>Desa</Label><Input value={form.village} onChange={(e) => update("village", e.target.value)} /></div>
            <div className="space-y-2"><Label>Kecamatan</Label><Input value={form.district} onChange={(e) => update("district", e.target.value)} /></div>
          </div>
          <Button type="submit">Simpan</Button>
        </form>
      </CardContent>
    </Card>
  );
}
```

### Step 4: Create src/routes/_auth/koperasi.$id.tsx
- [ ] Write `src/routes/_auth/koperasi.$id.tsx`:
```tsx
import { createFileRoute } from "@tanstack/react-router";
import { getKoperasi, getKoperasiMembers } from "@/server/functions/koperasi";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Badge } from "@/components/ui/badge";
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from "@/components/ui/table";

export const Route = createFileRoute("/_auth/koperasi/$id")({
  loader: async ({ params }) => {
    const id = Number(params.id);
    const [koperasiData, members] = await Promise.all([
      getKoperasi({ data: { id } }),
      getKoperasiMembers({ data: { koperasiId: id } }),
    ]);
    return { koperasi: koperasiData, members };
  },
  component: KoperasiDetailPage,
});

function KoperasiDetailPage() {
  const { koperasi: k, members } = Route.useLoaderData();
  if (!k) return <p>Koperasi tidak ditemukan.</p>;
  return (
    <div className="space-y-6">
      <h1 className="text-2xl font-bold">{k.name}</h1>
      <Card>
        <CardHeader><CardTitle>Informasi</CardTitle></CardHeader>
        <CardContent className="space-y-1 text-sm">
          <p><span className="font-medium">Kode:</span> {k.code}</p>
          <p><span className="font-medium">Alamat:</span> {k.address ?? "-"}</p>
          <p><span className="font-medium">Desa:</span> {k.village ?? "-"}</p>
          <p><span className="font-medium">Kecamatan:</span> {k.district ?? "-"}</p>
        </CardContent>
      </Card>
      <Card>
        <CardHeader><CardTitle>Anggota ({members.length})</CardTitle></CardHeader>
        <CardContent>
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
        </CardContent>
      </Card>
    </div>
  );
}
```

### Step 5: Commit
- [ ] Run:
```bash
git add src/server/functions/koperasi.ts src/routes/_auth/koperasi*
git commit -m "feat: koperasi management — CRUD for Dinas Admin"
```

## Verification
- [ ] TypeScript compiles without errors
- [ ] `/koperasi` shows list of Koperasi (scoped to tenant)
- [ ] `/koperasi/new` form creates a new Koperasi
- [ ] `/koperasi/:id` shows detail and member list

## Commit
```
feat: koperasi management — CRUD for Dinas Admin
```
