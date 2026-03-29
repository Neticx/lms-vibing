# Task 03: Authentication (Better Auth)

## Summary
Set up Better Auth with email/password authentication, create the auth API route, session helpers, and login page.

## Prerequisites
- Task 02 (Database Schema) — completed and committed

## Goal
Working authentication system: users can log in at `/login`, session is managed via cookies, server functions can access the current session.

## Files to Create
- `src/lib/auth.ts`
- `src/lib/auth-client.ts`
- `src/server/functions/auth.ts`
- `src/routes/api/auth/$.ts`
- `src/routes/login.tsx`

## Steps

### Step 1: Install Better Auth Drizzle adapter
- [ ] Run:
```bash
npm install @better-auth/drizzle
```

### Step 2: Create src/lib/auth.ts
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/src/lib/auth.ts`:
```typescript
import { betterAuth } from "better-auth";
import { drizzleAdapter } from "@better-auth/drizzle";
import { tanstackStartCookies } from "better-auth/tanstack-start";
import { db } from "@/lib/db";

export const auth = betterAuth({
  database: drizzleAdapter(db, { provider: "pg" }),
  emailAndPassword: { enabled: true },
  plugins: [tanstackStartCookies()],
});
```

### Step 3: Generate Better Auth tables
- [ ] Run:
```bash
npx better-auth generate
npx drizzle-kit push
```

### Step 4: Create src/lib/auth-client.ts
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/src/lib/auth-client.ts`:
```typescript
import { createAuthClient } from "better-auth/react";

export const authClient = createAuthClient();
```

### Step 5: Create src/routes/api/auth/$.ts
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/src/routes/api/auth/$.ts`:
```typescript
import { createFileRoute } from "@tanstack/react-router";
import { auth } from "@/lib/auth";

export const Route = createFileRoute("/api/auth/$")({
  server: {
    handlers: {
      GET: async ({ request }: { request: Request }) => {
        return auth.handler(request);
      },
      POST: async ({ request }: { request: Request }) => {
        return auth.handler(request);
      },
    },
  },
});
```

### Step 6: Create src/server/functions/auth.ts
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/src/server/functions/auth.ts`:
```typescript
import { createServerFn } from "@tanstack/react-start";
import { getRequestHeaders } from "@tanstack/react-start/server";
import { redirect } from "@tanstack/react-router";
import { auth } from "@/lib/auth";
import { db } from "@/lib/db";
import { lmsProfiles } from "@/lib/db/schema";
import { eq } from "drizzle-orm";

export const getSession = createServerFn({ method: "GET" }).handler(
  async () => {
    const headers = getRequestHeaders();
    const session = await auth.api.getSession({ headers });
    return session;
  }
);

export const getSessionWithProfile = createServerFn({ method: "GET" }).handler(
  async () => {
    const headers = getRequestHeaders();
    const session = await auth.api.getSession({ headers });
    if (!session) return null;

    const [profile] = await db
      .select()
      .from(lmsProfiles)
      .where(eq(lmsProfiles.authUserId, session.user.id))
      .limit(1);

    return { ...session, profile: profile ?? null };
  }
);

export const ensureSession = createServerFn({ method: "GET" }).handler(
  async () => {
    const headers = getRequestHeaders();
    const session = await auth.api.getSession({ headers });
    if (!session) {
      throw redirect({ to: "/login" });
    }

    const [profile] = await db
      .select()
      .from(lmsProfiles)
      .where(eq(lmsProfiles.authUserId, session.user.id))
      .limit(1);

    if (!profile) {
      throw redirect({ to: "/login" });
    }

    return { ...session, profile };
  }
);
```

### Step 7: Create src/routes/login.tsx
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/src/routes/login.tsx`:
```tsx
import { createFileRoute, useNavigate } from "@tanstack/react-router";
import { useState } from "react";
import { authClient } from "@/lib/auth-client";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export const Route = createFileRoute("/login")({
  component: LoginPage,
});

function LoginPage() {
  const navigate = useNavigate();
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    setError("");
    setLoading(true);

    const result = await authClient.signIn.email({
      email,
      password,
    });

    setLoading(false);

    if (result.error) {
      setError(result.error.message ?? "Login gagal");
      return;
    }

    navigate({ to: "/dashboard" });
  }

  return (
    <div className="flex min-h-screen items-center justify-center bg-muted">
      <Card className="w-full max-w-sm">
        <CardHeader className="text-center">
          <CardTitle className="text-2xl">Masuk</CardTitle>
        </CardHeader>
        <CardContent>
          <form onSubmit={handleSubmit} className="space-y-4">
            {error && (
              <p className="text-sm text-destructive">{error}</p>
            )}
            <div className="space-y-2">
              <Label htmlFor="email">Email</Label>
              <Input
                id="email"
                type="email"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                required
              />
            </div>
            <div className="space-y-2">
              <Label htmlFor="password">Password</Label>
              <Input
                id="password"
                type="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                required
              />
            </div>
            <Button type="submit" className="w-full" disabled={loading}>
              {loading ? "Memproses..." : "Masuk"}
            </Button>
          </form>
        </CardContent>
      </Card>
    </div>
  );
}
```

### Step 8: Commit
- [ ] Run:
```bash
git add src/lib/auth.ts src/lib/auth-client.ts src/server/functions/auth.ts src/routes/api/ src/routes/login.tsx
git commit -m "feat: authentication — Better Auth with email/password login"
```

## Verification
- [ ] `http://localhost:3000/login` renders the login form
- [ ] Login form shows email and password fields with "Masuk" button
- [ ] TypeScript compiles without errors

## Commit
```
feat: authentication — Better Auth with email/password login
```
