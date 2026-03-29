# Task 16: Seed Script & Smoke Test

## Summary
Create a seed script that populates the database with test data for all 4 user roles, and document the manual smoke test flow.

## Prerequisites
- ALL previous tasks (01–15) — completed and committed

## Goal
Running `npm run seed` creates test accounts for Super Admin, Dinas Admin, Koperasi Admin, and Learner. A documented smoke test verifies the full user flow.

## Files to Create
- `scripts/seed.ts`
- Modify: `package.json` (add seed script)

## Steps

### Step 1: Create scripts/seed.ts
- [ ] Write `scripts/seed.ts`:
```typescript
import "dotenv/config";
import { db } from "../src/lib/db";
import { tenants, koperasi, lmsProfiles } from "../src/lib/db/schema";
import { auth } from "../src/lib/auth";

async function seed() {
  console.log("Seeding database...");

  const [tenant] = await db.insert(tenants).values({
    name: "Dinas Koperasi Jawa Timur", slug: "dinas-jatim", primaryColor: "#dc2626",
  }).returning();
  console.log(`Created tenant: ${tenant.name} (${tenant.slug})`);

  const [kop] = await db.insert(koperasi).values({
    tenantId: tenant.id, name: "Koperasi Merah Putih Desa Sukamaju", code: "KMP-001", village: "Sukamaju", district: "Kediri",
  }).returning();
  console.log(`Created koperasi: ${kop.name}`);

  const superAdmin = await auth.api.signUpEmail({ body: { name: "Super Admin", email: "admin@nusalab.id", password: "password123" } });
  await db.insert(lmsProfiles).values({ authUserId: superAdmin.user!.id, role: "super_admin" });
  console.log("Created super admin: admin@nusalab.id");

  const dinasAdmin = await auth.api.signUpEmail({ body: { name: "Admin Dinas Jatim", email: "dinas@jatim.go.id", password: "password123" } });
  await db.insert(lmsProfiles).values({ authUserId: dinasAdmin.user!.id, tenantId: tenant.id, role: "dinas_admin" });
  console.log("Created dinas admin: dinas@jatim.go.id");

  const kopAdmin = await auth.api.signUpEmail({ body: { name: "Ketua Koperasi", email: "ketua@sukamaju.id", password: "password123" } });
  await db.insert(lmsProfiles).values({ authUserId: kopAdmin.user!.id, tenantId: tenant.id, koperasiId: kop.id, role: "koperasi_admin" });
  console.log("Created koperasi admin: ketua@sukamaju.id");

  const learner = await auth.api.signUpEmail({ body: { name: "Budi Santoso", email: "budi@sukamaju.id", password: "password123" } });
  await db.insert(lmsProfiles).values({ authUserId: learner.user!.id, tenantId: tenant.id, koperasiId: kop.id, role: "learner" });
  console.log("Created learner: budi@sukamaju.id");

  console.log("\nSeed complete! Test accounts:");
  console.log("  Super Admin:    admin@nusalab.id / password123");
  console.log("  Dinas Admin:    dinas@jatim.go.id / password123");
  console.log("  Koperasi Admin: ketua@sukamaju.id / password123");
  console.log("  Learner:        budi@sukamaju.id / password123");
}

seed().then(() => process.exit(0)).catch((err) => { console.error(err); process.exit(1); });
```

### Step 2: Add seed script to package.json
- [ ] Add to `scripts`: `"seed": "tsx scripts/seed.ts"`

### Step 3: Run the seed
- [ ] Run: `npm run seed`
- [ ] Expected: all test accounts created successfully

### Step 4: Manual Smoke Test Checklist
- [ ] Open `http://dinas-jatim.localhost:3000/login`
- [ ] Login as `dinas@jatim.go.id` / `password123` → see Dinas Admin dashboard with stats
- [ ] Go to `/koperasi` → see "Koperasi Merah Putih Desa Sukamaju"
- [ ] Go to `/courses` → create a new course, add a video lesson (paste any YouTube URL), add a text lesson, attach a quiz
- [ ] Publish the course
- [ ] Go to `/courses/:id/assign` → assign to Koperasi Sukamaju
- [ ] Go to `/reports` → see completion report, click Export CSV
- [ ] Go to `/settings` → change platform name, verify it saves
- [ ] Logout

- [ ] Login as `ketua@sukamaju.id` → see Koperasi Admin dashboard
- [ ] Go to `/members` → see Budi Santoso listed
- [ ] Logout

- [ ] Login as `budi@sukamaju.id` → see Learner view
- [ ] Go to `/my-courses` → see the assigned course
- [ ] Open the course → see lesson list
- [ ] Complete a lesson → mark as complete / take quiz
- [ ] After completing all lessons → verify certificate is generated
- [ ] Go to `/certificates` → see the certificate
- [ ] Visit `/verify/:certificateNumber` → see valid certificate

### Step 5: Commit
- [ ] `git add scripts/seed.ts package.json`
- [ ] `git commit -m "feat: seed script with test accounts for all roles"`

## Verification
- [ ] `npm run seed` completes without errors
- [ ] All 4 test accounts can log in
- [ ] Full smoke test passes (all checklist items above)

## Commit
```
feat: seed script with test accounts for all roles
```
