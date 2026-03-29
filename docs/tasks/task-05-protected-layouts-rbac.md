# Task 05: Protected Layouts & RBAC

## Summary
Create the authenticated layout (`_auth`) and super admin layout (`_admin`) with role-based sidebar navigation and header with user menu.

## Prerequisites
- Task 04 (Tenant Resolution) — completed and committed

## Goal
Two layout routes that protect child pages: `_auth` requires any authenticated user, `_admin` requires `super_admin` role. Both render a sidebar + header shell.

## Files to Create
- `src/routes/_auth.tsx`
- `src/routes/_admin.tsx`
- `src/components/layout/sidebar.tsx`
- `src/components/layout/header.tsx`

## Steps

### Step 1: Create src/components/layout/sidebar.tsx
- [ ] Write `src/components/layout/sidebar.tsx`:
```tsx
import { Link } from "@tanstack/react-router";
import {
  LayoutDashboard,
  Building2,
  BookOpen,
  Users,
  GraduationCap,
  Award,
  BarChart3,
  Settings,
  Shield,
} from "lucide-react";

type Role = "super_admin" | "dinas_admin" | "koperasi_admin" | "learner";

const navItems: Record<Role, { to: string; label: string; icon: React.ElementType }[]> = {
  super_admin: [
    { to: "/admin/overview", label: "Overview", icon: LayoutDashboard },
    { to: "/admin/tenants", label: "Tenants", icon: Shield },
  ],
  dinas_admin: [
    { to: "/dashboard", label: "Dashboard", icon: LayoutDashboard },
    { to: "/koperasi", label: "Koperasi", icon: Building2 },
    { to: "/courses", label: "Kursus", icon: BookOpen },
    { to: "/reports", label: "Laporan", icon: BarChart3 },
    { to: "/settings", label: "Pengaturan", icon: Settings },
  ],
  koperasi_admin: [
    { to: "/dashboard", label: "Dashboard", icon: LayoutDashboard },
    { to: "/members", label: "Anggota", icon: Users },
    { to: "/courses", label: "Kursus", icon: BookOpen },
  ],
  learner: [
    { to: "/my-courses", label: "Kursus Saya", icon: GraduationCap },
    { to: "/certificates", label: "Sertifikat", icon: Award },
    { to: "/profile", label: "Profil", icon: Settings },
  ],
};

export function Sidebar({ role }: { role: Role }) {
  const items = navItems[role] ?? [];

  return (
    <aside className="flex w-60 flex-col border-r bg-card">
      <div className="flex h-14 items-center border-b px-4 font-bold">
        LMS Koperasi
      </div>
      <nav className="flex-1 space-y-1 p-2">
        {items.map((item) => (
          <Link
            key={item.to}
            to={item.to}
            className="flex items-center gap-3 rounded-md px-3 py-2 text-sm text-muted-foreground hover:bg-accent hover:text-accent-foreground [&.active]:bg-accent [&.active]:text-accent-foreground"
          >
            <item.icon className="h-4 w-4" />
            {item.label}
          </Link>
        ))}
      </nav>
    </aside>
  );
}
```

### Step 2: Create src/components/layout/header.tsx
- [ ] Write `src/components/layout/header.tsx`:
```tsx
import { authClient } from "@/lib/auth-client";
import { useNavigate } from "@tanstack/react-router";
import { Button } from "@/components/ui/button";
import { Avatar, AvatarFallback } from "@/components/ui/avatar";
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from "@/components/ui/dropdown-menu";
import { LogOut } from "lucide-react";

type User = { id: string; name: string; email: string };

export function Header({ user }: { user: User }) {
  const navigate = useNavigate();
  const initials = user.name
    .split(" ")
    .map((n) => n[0])
    .join("")
    .toUpperCase()
    .slice(0, 2);

  async function handleLogout() {
    await authClient.signOut();
    navigate({ to: "/login" });
  }

  return (
    <header className="flex h-14 items-center justify-end border-b px-6">
      <DropdownMenu>
        <DropdownMenuTrigger asChild>
          <Button variant="ghost" className="gap-2">
            <Avatar className="h-7 w-7">
              <AvatarFallback className="text-xs">{initials}</AvatarFallback>
            </Avatar>
            <span className="text-sm">{user.name}</span>
          </Button>
        </DropdownMenuTrigger>
        <DropdownMenuContent align="end">
          <DropdownMenuItem onClick={handleLogout}>
            <LogOut className="mr-2 h-4 w-4" />
            Keluar
          </DropdownMenuItem>
        </DropdownMenuContent>
      </DropdownMenu>
    </header>
  );
}
```

### Step 3: Create src/routes/_auth.tsx
- [ ] Write `src/routes/_auth.tsx`:
```tsx
import { createFileRoute, Outlet, redirect } from "@tanstack/react-router";
import { ensureSession } from "@/server/functions/auth";
import { Sidebar } from "@/components/layout/sidebar";
import { Header } from "@/components/layout/header";

export const Route = createFileRoute("/_auth")({
  beforeLoad: async () => {
    const sessionData = await ensureSession();
    return { session: sessionData };
  },
  component: AuthLayout,
});

function AuthLayout() {
  const { session } = Route.useRouteContext();

  return (
    <div className="flex h-screen">
      <Sidebar role={session.profile.role} />
      <div className="flex flex-1 flex-col overflow-hidden">
        <Header user={session.user} />
        <main className="flex-1 overflow-y-auto p-6">
          <Outlet />
        </main>
      </div>
    </div>
  );
}
```

### Step 4: Create src/routes/_admin.tsx
- [ ] Write `src/routes/_admin.tsx`:
```tsx
import { createFileRoute, Outlet, redirect } from "@tanstack/react-router";
import { ensureSession } from "@/server/functions/auth";
import { Sidebar } from "@/components/layout/sidebar";
import { Header } from "@/components/layout/header";

export const Route = createFileRoute("/_admin")({
  beforeLoad: async () => {
    const sessionData = await ensureSession();
    if (sessionData.profile.role !== "super_admin") {
      throw redirect({ to: "/dashboard" });
    }
    return { session: sessionData };
  },
  component: AdminLayout,
});

function AdminLayout() {
  const { session } = Route.useRouteContext();

  return (
    <div className="flex h-screen">
      <Sidebar role="super_admin" />
      <div className="flex flex-1 flex-col overflow-hidden">
        <Header user={session.user} />
        <main className="flex-1 overflow-y-auto p-6">
          <Outlet />
        </main>
      </div>
    </div>
  );
}
```

### Step 5: Commit
- [ ] Run:
```bash
git add src/routes/_auth.tsx src/routes/_admin.tsx src/components/layout/
git commit -m "feat: protected layouts with role-based sidebar navigation"
```

## Verification
- [ ] TypeScript compiles without errors
- [ ] Unauthenticated access to any `/_auth/*` route redirects to `/login`
- [ ] Super admin layout only accessible to `super_admin` role
- [ ] Sidebar shows correct navigation items per role

## Commit
```
feat: protected layouts with role-based sidebar navigation
```
