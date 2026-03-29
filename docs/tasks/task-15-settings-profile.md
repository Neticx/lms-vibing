# Task 15: Settings & Profile

## Summary
Create the branding settings page (Dinas Admin) and user profile page.

## Prerequisites
- Task 05 (Protected Layouts & RBAC) — completed and committed

## Goal
Dinas Admin can update tenant branding (name, primary color). All users can update their profile name.

## Files to Create
- `src/routes/_auth/settings.tsx`
- `src/routes/_auth/profile.tsx`

## Steps

### Step 1: Create src/routes/_auth/settings.tsx
- [ ] Write the file:
```tsx
import { createFileRoute } from "@tanstack/react-router";
import { useState } from "react";
import { getTenant, updateTenant } from "@/server/functions/tenants";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export const Route = createFileRoute("/_auth/settings")({
  loader: async ({ context }) => {
    const tenantId = context.session.profile.tenantId;
    if (!tenantId) return null;
    return getTenant({ data: { id: tenantId } });
  },
  component: SettingsPage,
});

function SettingsPage() {
  const tenant = Route.useLoaderData();
  const [name, setName] = useState(tenant?.name ?? "");
  const [primaryColor, setPrimaryColor] = useState(tenant?.primaryColor ?? "#dc2626");
  const [saved, setSaved] = useState(false);
  if (!tenant) return <p>Tidak ada akses.</p>;

  async function handleSave(e: React.FormEvent) {
    e.preventDefault();
    await updateTenant({ data: { id: tenant!.id, name, primaryColor } });
    setSaved(true);
    setTimeout(() => setSaved(false), 2000);
  }

  return (
    <div className="space-y-4">
      <h1 className="text-2xl font-bold">Pengaturan</h1>
      <Card className="max-w-lg">
        <CardHeader><CardTitle>Branding</CardTitle></CardHeader>
        <CardContent>
          <form onSubmit={handleSave} className="space-y-4">
            <div className="space-y-2"><Label>Nama Platform</Label><Input value={name} onChange={(e) => setName(e.target.value)} required /></div>
            <div className="space-y-2">
              <Label>Warna Utama</Label>
              <div className="flex items-center gap-3">
                <Input type="color" value={primaryColor} onChange={(e) => setPrimaryColor(e.target.value)} className="h-10 w-16" />
                <span className="font-mono text-sm">{primaryColor}</span>
              </div>
            </div>
            <Button type="submit">Simpan</Button>
            {saved && <p className="text-sm text-green-600">Tersimpan!</p>}
          </form>
        </CardContent>
      </Card>
    </div>
  );
}
```

### Step 2: Create src/routes/_auth/profile.tsx
- [ ] Write the file:
```tsx
import { createFileRoute } from "@tanstack/react-router";
import { useState } from "react";
import { authClient } from "@/lib/auth-client";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export const Route = createFileRoute("/_auth/profile")({ component: ProfilePage });

function ProfilePage() {
  const { session } = Route.useRouteContext();
  const [name, setName] = useState(session.user.name);
  const [saved, setSaved] = useState(false);

  async function handleSave(e: React.FormEvent) {
    e.preventDefault();
    await authClient.updateUser({ name });
    setSaved(true);
    setTimeout(() => setSaved(false), 2000);
  }

  return (
    <div className="space-y-4">
      <h1 className="text-2xl font-bold">Profil</h1>
      <Card className="max-w-lg">
        <CardHeader><CardTitle>Informasi Akun</CardTitle></CardHeader>
        <CardContent>
          <form onSubmit={handleSave} className="space-y-4">
            <div className="space-y-2"><Label>Nama</Label><Input value={name} onChange={(e) => setName(e.target.value)} required /></div>
            <div className="space-y-2"><Label>Email</Label><Input value={session.user.email} disabled /></div>
            <Button type="submit">Simpan</Button>
            {saved && <p className="text-sm text-green-600">Tersimpan!</p>}
          </form>
        </CardContent>
      </Card>
    </div>
  );
}
```

### Step 3: Commit
- [ ] `git add src/routes/_auth/settings.tsx src/routes/_auth/profile.tsx`
- [ ] `git commit -m "feat: settings and profile — branding customization, user profile"`

## Verification
- [ ] TypeScript compiles
- [ ] `/settings` loads tenant data and allows editing
- [ ] `/profile` shows user name (editable) and email (read-only)
- [ ] Save button shows success feedback

## Commit
```
feat: settings and profile — branding customization, user profile
```
