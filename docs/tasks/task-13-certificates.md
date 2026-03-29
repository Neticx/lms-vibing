# Task 13: Certificate Generation

## Summary
Create server functions for certificate generation, learner certificate listing page, and public certificate verification page.

## Prerequisites
- Task 12 (Lesson Viewer & Progress) — completed and committed

## Goal
When a learner completes a course (all lessons + quizzes passed), they get a certificate with a unique number. Certificates can be listed and publicly verified.

## Files to Create
- `src/server/functions/certificates.ts`
- `src/routes/_auth/certificates.tsx`
- `src/routes/verify.$certificateNumber.tsx`

## Steps

### Step 1: Install PDF generation library
- [ ] Run: `npm install @react-pdf/renderer`

### Step 2: Create src/server/functions/certificates.ts
- [ ] Write the file with these functions:

```typescript
import { createServerFn } from "@tanstack/react-start";
import { db } from "@/lib/db";
import { certificates, enrollments, courses } from "@/lib/db/schema";
import { eq, and } from "drizzle-orm";
import { z } from "zod";
import { zodValidator } from "@tanstack/zod-adapter";

function generateCertNumber(): string {
  const now = new Date();
  const datePart = now.toISOString().slice(0, 10).replace(/-/g, "");
  const randPart = Math.random().toString(36).substring(2, 8).toUpperCase();
  return `LMS-${datePart}-${randPart}`;
}

export const generateCertificate = createServerFn({ method: "POST" })
  .inputValidator(zodValidator(z.object({ enrollmentId: z.number(), userId: z.string(), courseId: z.number() })))
  .handler(async ({ data }) => {
    const [existing] = await db.select().from(certificates).where(eq(certificates.enrollmentId, data.enrollmentId)).limit(1);
    if (existing) return existing;

    const [enrollment] = await db.select().from(enrollments)
      .where(and(eq(enrollments.id, data.enrollmentId), eq(enrollments.status, "completed"))).limit(1);
    if (!enrollment) throw new Error("Kursus belum selesai");

    const [cert] = await db.insert(certificates).values({
      enrollmentId: data.enrollmentId, userId: data.userId, courseId: data.courseId, certificateNumber: generateCertNumber(),
    }).returning();
    return cert;
  });

export const getMyCertificates = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ userId: z.string() })))
  .handler(async ({ data }) => {
    return db.select({ certificate: certificates, courseTitle: courses.title })
      .from(certificates).innerJoin(courses, eq(certificates.courseId, courses.id))
      .where(eq(certificates.userId, data.userId)).orderBy(certificates.issuedAt);
  });

export const verifyCertificate = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ certificateNumber: z.string() })))
  .handler(async ({ data }) => {
    const [cert] = await db.select({ certificate: certificates, courseTitle: courses.title })
      .from(certificates).innerJoin(courses, eq(certificates.courseId, courses.id))
      .where(eq(certificates.certificateNumber, data.certificateNumber)).limit(1);
    return cert ?? null;
  });
```

### Step 3: Create src/routes/_auth/certificates.tsx
- [ ] Write the file — lists user's certificates with Award icon, course name, date, and certificate number badge.

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { getMyCertificates } from "@/server/functions/certificates";
import { Card, CardContent } from "@/components/ui/card";
import { Badge } from "@/components/ui/badge";
import { Award } from "lucide-react";

export const Route = createFileRoute("/_auth/certificates")({
  loader: async ({ context }) => getMyCertificates({ data: { userId: context.session.user.id } }),
  component: CertificatesPage,
});

function CertificatesPage() {
  const certs = Route.useLoaderData();
  return (
    <div className="space-y-4">
      <h1 className="text-2xl font-bold">Sertifikat Saya</h1>
      <div className="space-y-3">
        {certs.map((c) => (
          <Card key={c.certificate.id}>
            <CardContent className="flex items-center gap-4 py-4">
              <Award className="h-8 w-8 text-yellow-500" />
              <div className="flex-1">
                <p className="font-medium">{c.courseTitle}</p>
                <p className="text-sm text-muted-foreground">Diterbitkan: {new Date(c.certificate.issuedAt).toLocaleDateString("id-ID")}</p>
              </div>
              <Badge variant="secondary" className="font-mono">{c.certificate.certificateNumber}</Badge>
            </CardContent>
          </Card>
        ))}
        {certs.length === 0 && <p className="text-muted-foreground">Belum ada sertifikat. Selesaikan kursus untuk mendapatkan sertifikat.</p>}
      </div>
    </div>
  );
}
```

### Step 4: Create src/routes/verify.$certificateNumber.tsx
- [ ] Write the file — public page (no auth required) showing valid/invalid certificate status.

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { verifyCertificate } from "@/server/functions/certificates";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { CheckCircle2, XCircle } from "lucide-react";

export const Route = createFileRoute("/verify/$certificateNumber")({
  loader: async ({ params }) => verifyCertificate({ data: { certificateNumber: params.certificateNumber } }),
  component: VerifyPage,
});

function VerifyPage() {
  const result = Route.useLoaderData();
  return (
    <div className="flex min-h-screen items-center justify-center bg-muted">
      <Card className="w-full max-w-md">
        <CardHeader className="text-center"><CardTitle>Verifikasi Sertifikat</CardTitle></CardHeader>
        <CardContent className="text-center">
          {result ? (
            <div className="space-y-3">
              <CheckCircle2 className="mx-auto h-12 w-12 text-green-600" />
              <p className="font-bold text-green-600">Sertifikat Valid</p>
              <div className="space-y-1 text-sm">
                <p><span className="font-medium">Kursus:</span> {result.courseTitle}</p>
                <p><span className="font-medium">Nomor:</span> {result.certificate.certificateNumber}</p>
                <p><span className="font-medium">Tanggal:</span> {new Date(result.certificate.issuedAt).toLocaleDateString("id-ID")}</p>
              </div>
            </div>
          ) : (
            <div className="space-y-3">
              <XCircle className="mx-auto h-12 w-12 text-destructive" />
              <p className="font-bold text-destructive">Sertifikat Tidak Ditemukan</p>
              <p className="text-sm text-muted-foreground">Nomor sertifikat yang Anda masukkan tidak valid.</p>
            </div>
          )}
        </CardContent>
      </Card>
    </div>
  );
}
```

### Step 5: Commit
- [ ] `git add src/server/functions/certificates.ts src/routes/_auth/certificates.tsx src/routes/verify*`
- [ ] `git commit -m "feat: certificates — generation, listing, and public verification"`

## Verification
- [ ] TypeScript compiles
- [ ] `/certificates` page renders (empty state for no certs)
- [ ] `/verify/LMS-INVALID` shows "not found" state
- [ ] Certificate generation creates unique numbers

## Commit
```
feat: certificates — generation, listing, and public verification
```
