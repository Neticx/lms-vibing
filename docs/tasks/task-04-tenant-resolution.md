# Task 04: Tenant Resolution

## Summary
Implement tenant resolution from subdomain and custom domain lookup, with unit tests.

## Prerequisites
- Task 03 (Authentication) — completed and committed

## Goal
A `resolveTenant()` function that takes a `Host` header and returns the matching tenant. Tested with unit tests for subdomain extraction logic.

## Files to Create
- `src/lib/tenant.ts`
- `tests/server/tenant-resolution.test.ts`

## Steps

### Step 1: Create src/lib/tenant.ts
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/src/lib/tenant.ts`:
```typescript
import { db } from "@/lib/db";
import { tenants, tenantDomains } from "@/lib/db/schema";
import { eq } from "drizzle-orm";

export type Tenant = typeof tenants.$inferSelect;

export async function resolveTenant(host: string): Promise<Tenant | null> {
  // 1. Check tenant_domains table first (for future custom domains)
  const [domainMatch] = await db
    .select({ tenant: tenants })
    .from(tenantDomains)
    .innerJoin(tenants, eq(tenantDomains.tenantId, tenants.id))
    .where(eq(tenantDomains.domain, host))
    .limit(1);

  if (domainMatch) return domainMatch.tenant;

  // 2. Extract subdomain and look up by slug
  const baseDomain = process.env.BASE_DOMAIN ?? "localhost:3000";
  const subdomain = extractSubdomain(host, baseDomain);
  if (!subdomain) return null;

  const [tenant] = await db
    .select()
    .from(tenants)
    .where(eq(tenants.slug, subdomain))
    .limit(1);

  return tenant ?? null;
}

export function extractSubdomain(host: string, baseDomain: string): string | null {
  if (!host.endsWith(baseDomain)) return null;
  const prefix = host.slice(0, -(baseDomain.length + 1));
  if (!prefix || prefix.includes(".")) return null;
  return prefix;
}

export function tenantCssVars(tenant: Tenant): Record<string, string> {
  return {
    "--tenant-primary": tenant.primaryColor ?? "#dc2626",
  };
}
```

### Step 2: Create tests/server/tenant-resolution.test.ts
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/tests/server/tenant-resolution.test.ts`:
```typescript
import { describe, expect, it } from "vitest";
import { extractSubdomain } from "@/lib/tenant";

describe("extractSubdomain", () => {
  it("extracts subdomain from host", () => {
    expect(extractSubdomain("dinas-jatim.nusalab.id", "nusalab.id")).toBe(
      "dinas-jatim"
    );
  });

  it("returns null for bare domain", () => {
    expect(extractSubdomain("nusalab.id", "nusalab.id")).toBeNull();
  });

  it("returns null for nested subdomains", () => {
    expect(extractSubdomain("a.b.nusalab.id", "nusalab.id")).toBeNull();
  });

  it("works with localhost", () => {
    expect(
      extractSubdomain("dinas-jatim.localhost:3000", "localhost:3000")
    ).toBe("dinas-jatim");
  });

  it("returns null when host does not match base domain", () => {
    expect(extractSubdomain("dinas-jatim.other.com", "nusalab.id")).toBeNull();
  });
});
```

### Step 3: Run tests
- [ ] Run:
```bash
npx vitest run tests/server/tenant-resolution.test.ts
```
Expected: all 5 tests pass.

### Step 4: Commit
- [ ] Run:
```bash
git add src/lib/tenant.ts tests/
git commit -m "feat: tenant resolution — subdomain + custom domain lookup"
```

## Verification
- [ ] All 5 tests pass
- [ ] `extractSubdomain` is exported and testable
- [ ] `resolveTenant` handles both custom domain and subdomain lookup
- [ ] TypeScript compiles without errors

## Commit
```
feat: tenant resolution — subdomain + custom domain lookup
```
