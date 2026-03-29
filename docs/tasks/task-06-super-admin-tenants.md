# Task 06: Super Admin — Tenant Management

## Summary
Create server functions and pages for the Super Admin to manage Dinas tenants and view platform-wide statistics.

## Prerequisites
- Task 05 (Protected Layouts & RBAC) — completed and committed

## Goal
Super Admin can list tenants, create new tenants, view tenant details, and see platform overview stats.

## Files to Create
- `src/server/functions/tenants.ts`
- `src/routes/_admin/tenants.tsx`
- `src/routes/_admin/tenants.new.tsx`
- `src/routes/_admin/tenants.$id.tsx`
- `src/routes/_admin/overview.tsx`

## Steps

### Step 1: Create src/server/functions/tenants.ts
- [ ] Write `src/server/functions/tenants.ts`:
```typescript
import { createServerFn } from "@tanstack/react-start";
import { db } from "@/lib/db";
import { tenants, lmsProfiles, koperasi } from "@/lib/db/schema";
import { eq, count } from "drizzle-orm";
import { z } from "zod";
import { zodValidator } from "@tanstack/zod-adapter";

const createTenantSchema = z.object({
  name: z.string().min(1),
  slug: z.string().min(1).regex(/^[a-z0-9-]+$/),
  primaryColor: z.string().optional(),
});

export const listTenants = createServerFn({ method: "GET" }).handler(
  async () => {
    return db.select().from(tenants).orderBy(tenants.createdAt);
  }
);

export const getTenant = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ id: z.number() })))
  .handler(async ({ data }) => {
    const [tenant] = await db
      .select()
      .from(tenants)
      .where(eq(tenants.id, data.id))
      .limit(1);
    return tenant ?? null;
  });

export const createTenant = createServerFn({ method: "POST" })
  .inputValidator(zodValidator(createTenantSchema))
  .handler(async ({ data }) => {
    const [tenant] = await db.insert(tenants).values(data).returning();
    return tenant;
  });

export const updateTenant = createServerFn({ method: "POST" })
  .inputValidator(
    zodValidator(
      z.object({
        id: z.number(),
        name: z.string().min(1).optional(),
        slug: z.string().min(1).regex(/^[a-z0-9-]+$/).optional(),
        primaryColor: z.string().optional(),
        logoUrl: z.string().optional(),
      })
    )
  )
  .handler(async ({ data }) => {
    const { id, ...updates } = data;
    const [tenant] = await db
      .update(tenants)
      .set({ ...updates, updatedAt: new Date() })
      .where(eq(tenants.id, id))
      .returning();
    return tenant;
  });

export const getPlatformStats = createServerFn({ method: "GET" }).handler(
  async () => {
    const [tenantCount] = await db.select({ count: count() }).from(tenants);
    const [koperasiCount] = await db.select({ count: count() }).from(koperasi);
    const [userCount] = await db.select({ count: count() }).from(lmsProfiles);
    return {
      tenants: tenantCount.count,
      koperasi: koperasiCount.count,
      users: userCount.count,
    };
  }
);
```

### Step 2: Create src/routes/_admin/tenants.tsx
- [ ] Write `src/routes/_admin/tenants.tsx`:
```tsx
import { createFileRoute, Link } from "@tanstack/react-router";
import { listTenants } from "@/server/functions/tenants";
import { Button } from "@/components/ui/button";
import {
  Table, TableBody, TableCell, TableHead, TableHeader, TableRow,
} from "@/components/ui/table";
import { Plus } from "lucide-react";

export const Route = createFileRoute("/_admin/tenants")({
  loader: () => listTenants(),
  component: TenantsPage,
});

function TenantsPage() {
  const tenants = Route.useLoaderData();
  return (
    <div className="space-y-4">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-bold">Tenants</h1>
        <Button asChild>
          <Link to="/admin/tenants/new">
            <Plus className="mr-2 h-4 w-4" />
            Tambah Tenant
          </Link>
        </Button>
      </div>
      <Table>
        <TableHeader>
          <TableRow>
            <TableHead>Nama</TableHead>
            <TableHead>Slug</TableHead>
            <TableHead>Dibuat</TableHead>
          </TableRow>
        </TableHeader>
        <TableBody>
          {tenants.map((t) => (
            <TableRow key={t.id}>
              <TableCell>
                <Link to="/admin/tenants/$id" params={{ id: String(t.id) }} className="text-primary hover:underline">
                  {t.name}
                </Link>
              </TableCell>
              <TableCell className="font-mono text-sm">{t.slug}</TableCell>
              <TableCell>{new Date(t.createdAt).toLocaleDateString("id-ID")}</TableCell>
            </TableRow>
          ))}
        </TableBody>
      </Table>
    </div>
  );
}
```

### Step 3: Create src/routes/_admin/tenants.new.tsx
- [ ] Write `src/routes/_admin/tenants.new.tsx`:
```tsx
import { createFileRoute, useNavigate } from "@tanstack/react-router";
import { useState } from "react";
import { createTenant } from "@/server/functions/tenants";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export const Route = createFileRoute("/_admin/tenants/new")({
  component: NewTenantPage,
});

function NewTenantPage() {
  const navigate = useNavigate();
  const [name, setName] = useState("");
  const [slug, setSlug] = useState("");
  const [primaryColor, setPrimaryColor] = useState("#dc2626");

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    await createTenant({ data: { name, slug, primaryColor } });
    navigate({ to: "/admin/tenants" });
  }

  return (
    <Card className="max-w-lg">
      <CardHeader>
        <CardTitle>Tambah Tenant Baru</CardTitle>
      </CardHeader>
      <CardContent>
        <form onSubmit={handleSubmit} className="space-y-4">
          <div className="space-y-2">
            <Label htmlFor="name">Nama Dinas</Label>
            <Input
              id="name"
              value={name}
              onChange={(e) => {
                setName(e.target.value);
                setSlug(e.target.value.toLowerCase().replace(/[^a-z0-9]+/g, "-").replace(/(^-|-$)/g, ""));
              }}
              required
            />
          </div>
          <div className="space-y-2">
            <Label htmlFor="slug">Slug (subdomain)</Label>
            <Input id="slug" value={slug} onChange={(e) => setSlug(e.target.value)} pattern="^[a-z0-9-]+$" required />
            <p className="text-xs text-muted-foreground">{slug}.nusalab.id</p>
          </div>
          <div className="space-y-2">
            <Label htmlFor="color">Warna Utama</Label>
            <Input id="color" type="color" value={primaryColor} onChange={(e) => setPrimaryColor(e.target.value)} />
          </div>
          <Button type="submit">Simpan</Button>
        </form>
      </CardContent>
    </Card>
  );
}
```

### Step 4: Create src/routes/_admin/tenants.$id.tsx
- [ ] Write `src/routes/_admin/tenants.$id.tsx`:
```tsx
import { createFileRoute } from "@tanstack/react-router";
import { getTenant } from "@/server/functions/tenants";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Badge } from "@/components/ui/badge";

export const Route = createFileRoute("/_admin/tenants/$id")({
  loader: ({ params }) => getTenant({ data: { id: Number(params.id) } }),
  component: TenantDetailPage,
});

function TenantDetailPage() {
  const tenant = Route.useLoaderData();
  if (!tenant) return <p>Tenant tidak ditemukan.</p>;
  return (
    <div className="space-y-4">
      <h1 className="text-2xl font-bold">{tenant.name}</h1>
      <Card>
        <CardHeader><CardTitle>Detail</CardTitle></CardHeader>
        <CardContent className="space-y-2 text-sm">
          <div><span className="font-medium">Slug:</span> <Badge variant="secondary" className="font-mono">{tenant.slug}</Badge></div>
          <div><span className="font-medium">Warna Utama:</span> <span className="inline-block h-4 w-4 rounded" style={{ backgroundColor: tenant.primaryColor ?? "#dc2626" }} /> <span className="ml-2 font-mono">{tenant.primaryColor}</span></div>
          <div><span className="font-medium">Dibuat:</span> {new Date(tenant.createdAt).toLocaleDateString("id-ID")}</div>
        </CardContent>
      </Card>
    </div>
  );
}
```

### Step 5: Create src/routes/_admin/overview.tsx
- [ ] Write `src/routes/_admin/overview.tsx`:
```tsx
import { createFileRoute } from "@tanstack/react-router";
import { getPlatformStats } from "@/server/functions/tenants";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Building2, Users, Shield } from "lucide-react";

export const Route = createFileRoute("/_admin/overview")({
  loader: () => getPlatformStats(),
  component: OverviewPage,
});

function OverviewPage() {
  const stats = Route.useLoaderData();
  const cards = [
    { label: "Tenants", value: stats.tenants, icon: Shield },
    { label: "Koperasi", value: stats.koperasi, icon: Building2 },
    { label: "Pengguna", value: stats.users, icon: Users },
  ];
  return (
    <div className="space-y-4">
      <h1 className="text-2xl font-bold">Platform Overview</h1>
      <div className="grid grid-cols-3 gap-4">
        {cards.map((c) => (
          <Card key={c.label}>
            <CardHeader className="flex flex-row items-center justify-between pb-2">
              <CardTitle className="text-sm font-medium">{c.label}</CardTitle>
              <c.icon className="h-4 w-4 text-muted-foreground" />
            </CardHeader>
            <CardContent><p className="text-2xl font-bold">{c.value}</p></CardContent>
          </Card>
        ))}
      </div>
    </div>
  );
}
```

### Step 6: Commit
- [ ] Run:
```bash
git add src/server/functions/tenants.ts src/routes/_admin/
git commit -m "feat: super admin — tenant management and platform overview"
```

## Verification
- [ ] TypeScript compiles without errors
- [ ] `/admin/tenants` page renders tenant list
- [ ] `/admin/tenants/new` form creates a new tenant
- [ ] `/admin/overview` shows platform statistics

## Commit
```
feat: super admin — tenant management and platform overview
```
