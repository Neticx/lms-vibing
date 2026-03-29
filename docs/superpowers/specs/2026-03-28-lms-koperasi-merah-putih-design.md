# LMS for Koperasi Merah Putih — Design Spec

**Product**: SaaS LMS by Nusalab
**Target Market**: Koperasi Desa/Kelurahan Merah Putih (80,000+ cooperatives nationwide)
**Buyer**: Dinas Koperasi (regional government cooperative offices)
**Scope**: MVP / Pilot — one Dinas region
**Date**: 2026-03-28

---

## 1. Context

Koperasi Merah Putih is a national program launched by President Prabowo targeting 80,000 village/sub-district cooperatives across Indonesia. These cooperatives manage local economies including grocery stores, pharmacies, savings & loans, clinics, cold storage, and logistics.

Training is mandated — cooperative boards (pengurus, pengawas) are required to undergo training on management, financial transparency, compliance, audit, and digital tools. Target users are village-level staff with limited tech-savviness and potentially limited internet connectivity.

Nusalab is building a SaaS LMS product to serve this market. The primary sales model is government/institutional contracts — sold to Dinas Koperasi at the regional level, who roll it out to cooperatives in their area.

## 2. User Roles & Tenant Hierarchy

### Hierarchy

```
Dinas Koperasi (tenant) → Koperasi → Learner
```

### Roles

| Role | Scope | Capabilities |
|------|-------|-------------|
| **Super Admin** (Nusalab) | Platform-wide | Manage all tenants, system config, platform health |
| **Dinas Admin** | One Dinas tenant | Manage Koperasi, create courses, add YouTube links, manage branding, view reports |
| **Koperasi Admin** | One Koperasi | Assign members, view assigned courses, track member progress |
| **Learner** | Self | Browse assigned courses, watch videos, read text, take quizzes, download certificates |

### Multi-tenancy

Single database with `tenant_id` (dinas_id) on every tenant-scoped table. Data isolation enforced at the query layer.

### Tenant Resolution

Subdomain-based: `dinas-jatim.nusalab.id`. The tenant middleware extracts the subdomain, looks up the tenant by slug. For future custom domains, a `tenant_domains` table maps external domains to tenants — the middleware checks this table first, then falls back to subdomain matching. The `tenant_domains` table ships empty for MVP but the resolution logic is wired from day one.

Resolution order:
1. Check `tenant_domains` table for `Host` header match → return tenant
2. Extract subdomain from `Host` header → look up tenant by slug
3. No match → 404

### White-labeling

Each Dinas tenant gets configurable: logo, primary color, platform name. Stored in a `tenants` table, applied at render time via CSS variables.

## 3. Data Model

```
tenants
├── id, name, slug, logo_url, primary_color
├── created_at, updated_at

tenant_domains (empty for MVP, wired for custom domains)
├── id, tenant_id, domain (unique), verified (boolean)
├── created_at

koperasi
├── id, tenant_id, name, code, address, village, district
├── created_at, updated_at

users
├── id, tenant_id, koperasi_id (nullable for dinas_admin/super_admin)
├── email, name, password_hash
├── role (super_admin | dinas_admin | koperasi_admin | learner)
├── created_at, updated_at

courses
├── id, tenant_id, title, description, thumbnail_url
├── status (draft | published | archived)
├── created_at, updated_at

lessons
├── id, course_id, title, order
├── type (video | text | video_text)
├── video_url (nullable — YouTube unlisted embed URL)
├── duration_seconds (nullable)
├── text_content (nullable — markdown/rich text)
├── created_at, updated_at

quizzes
├── id, lesson_id, title, passing_score
├── questions (jsonb: [{question, options[], correct_answer}])

course_assignments
├── id, course_id, koperasi_id
├── assigned_at

enrollments
├── id, user_id, course_id
├── progress_percent, status (in_progress | completed)
├── enrolled_at, completed_at

lesson_progress
├── id, enrollment_id, lesson_id
├── watched_seconds (nullable), completed (boolean)
├── quiz_score (nullable), quiz_passed (boolean)

certificates
├── id, enrollment_id, user_id, course_id
├── certificate_number (unique), issued_at
├── pdf_url
```

### Key decisions

- **Course assignments at Koperasi level** — Dinas Admin assigns a course to a Koperasi, all learners in that Koperasi can access it
- **Quiz questions as JSONB** — simple for MVP, avoids deep table hierarchy
- **Lesson progress per-lesson** — enables resume playback and granular reporting
- **Hybrid lessons** — `type` field drives the renderer: video only, text only, or video + text
- **Videos hosted on YouTube (unlisted)** — zero storage/bandwidth cost, adaptive streaming built-in, works well on low bandwidth

## 4. Core Features & User Flows

### Dinas Admin

1. **Onboarding** — Nusalab Super Admin creates tenant, Dinas Admin gets invite link, sets up branding
2. **Manage Koperasi** — CRUD koperasi under their Dinas, add Koperasi Admins
3. **Course Builder** — Create course → add lessons (video/text/hybrid) → attach quizzes → publish
4. **Assign Courses** — Pick a course → assign to one or more Koperasi
5. **Dashboard** — Completion rates per Koperasi, active learner count, course progress overview
6. **Reports** — Basic completion reports, exportable as CSV

### Koperasi Admin

1. **Manage Members** — Add/remove learners in their Koperasi
2. **View Assignments** — See which courses are assigned to their Koperasi
3. **Track Progress** — View members' completion status and quiz scores

### Learner

1. **Login** — Email + password
2. **My Courses** — Assigned courses with progress indicators
3. **Take a Lesson** — Watch video / read text / both, auto-track progress
4. **Take a Quiz** — Multiple choice, immediate score feedback, must pass to proceed
5. **Get Certificate** — On course completion (all lessons + quizzes passed), generate and download PDF

### Super Admin (Nusalab)

1. **Manage Tenants** — Create/edit Dinas tenants
2. **Manage Dinas Admins** — Invite admins per tenant
3. **Platform Overview** — High-level stats across all tenants

## 5. Page Map

### Super Admin (`/admin`)

- `/admin/tenants` — List all Dinas tenants
- `/admin/tenants/new` — Create new tenant
- `/admin/tenants/:id` — Tenant detail & settings
- `/admin/overview` — Platform-wide stats

### Dinas Admin

- `/dashboard` — Overview: completion rates, active learners
- `/koperasi` — List Koperasi under this Dinas
- `/koperasi/new` — Register new Koperasi
- `/koperasi/:id` — Koperasi detail, members, progress
- `/courses` — Course catalog
- `/courses/new` — Course builder (multi-step form)
- `/courses/:id/edit` — Edit course, lessons, quizzes
- `/courses/:id/assign` — Assign to Koperasi
- `/reports` — Completion reports, export CSV
- `/settings` — Branding (logo, color, name)

### Koperasi Admin

- `/dashboard` — Koperasi overview: member progress
- `/members` — Manage learners (add/remove)
- `/courses` — View assigned courses
- `/members/:id` — Individual member progress

### Learner

- `/my-courses` — Assigned courses with progress bars
- `/courses/:id` — Course overview (lesson list)
- `/courses/:id/lessons/:lessonId` — Lesson page (video/text + quiz)
- `/certificates` — My certificates
- `/profile` — Edit profile, change password

### Public

- `/login` — Login page (tenant-branded)
- `/verify/:certificateNumber` — Public certificate verification

## 6. Tech Stack

### Application

| Concern | Choice |
|---------|--------|
| Framework | TanStack Start (SSR + server functions) |
| UI | Tailwind CSS + shadcn/ui |
| Auth | Better Auth or Lucia |
| ORM | Drizzle ORM |
| Validation | Zod |
| Video Player | YouTube embed (iframe) |
| PDF Generation | @react-pdf/renderer |
| Rich Text Editor | Tiptap (for lesson text content) |
| File Upload | Presigned URLs to R2/S3 (thumbnails, logos only) |

### Storage

| What | Where |
|------|-------|
| Application data | PostgreSQL (Neon — managed, free tier for MVP) |
| Videos | YouTube (unlisted links) |
| Thumbnails, logos, certificates | Cloudflare R2 (zero egress fees) |

### Deployment (MVP)

| Component | Platform |
|-----------|----------|
| App server | Railway or Fly.io |
| Database | Neon (serverless PostgreSQL) |
| Static assets | Cloudflare R2 |
| CDN | Cloudflare |

## 7. Project Structure

```
lms/
├── app/
│   ├── routes/
│   │   ├── __root.tsx                  # Root layout, tenant theme provider
│   │   ├── _auth.tsx                   # Layout: requires authentication
│   │   ├── _auth.dashboard.tsx         # Role-based dashboard
│   │   ├── _auth.koperasi.tsx
│   │   ├── _auth.koperasi.new.tsx
│   │   ├── _auth.koperasi.$id.tsx
│   │   ├── _auth.courses.tsx
│   │   ├── _auth.courses.new.tsx
│   │   ├── _auth.courses.$id.edit.tsx
│   │   ├── _auth.courses.$id.assign.tsx
│   │   ├── _auth.courses.$id.tsx
│   │   ├── _auth.courses.$id.lessons.$lessonId.tsx
│   │   ├── _auth.members.tsx
│   │   ├── _auth.members.$id.tsx
│   │   ├── _auth.my-courses.tsx
│   │   ├── _auth.certificates.tsx
│   │   ├── _auth.reports.tsx
│   │   ├── _auth.settings.tsx
│   │   ├── _auth.profile.tsx
│   │   ├── _admin.tsx                  # Layout: requires super_admin
│   │   ├── _admin.tenants.tsx
│   │   ├── _admin.tenants.new.tsx
│   │   ├── _admin.tenants.$id.tsx
│   │   ├── _admin.overview.tsx
│   │   ├── login.tsx
│   │   └── verify.$certificateNumber.tsx
│   ├── components/
│   │   ├── ui/                         # shadcn components
│   │   ├── course-builder/             # Course creation multi-step form
│   │   ├── lesson-viewer/              # Video/text/hybrid renderer
│   │   ├── quiz/                       # Quiz components
│   │   ├── certificate/                # Certificate template & preview
│   │   └── dashboard/                  # Dashboard widgets & charts
│   ├── lib/
│   │   ├── db/
│   │   │   ├── schema.ts              # Drizzle schema definitions
│   │   │   ├── index.ts               # DB connection
│   │   │   └── migrations/
│   │   ├── auth.ts                     # Auth configuration
│   │   ├── tenant.ts                   # Tenant resolution & theme
│   │   └── s3.ts                       # R2/S3 upload helpers
│   ├── server/
│   │   ├── functions/                  # TanStack server functions
│   │   │   ├── auth.ts
│   │   │   ├── courses.ts
│   │   │   ├── lessons.ts
│   │   │   ├── quizzes.ts
│   │   │   ├── koperasi.ts
│   │   │   ├── members.ts
│   │   │   ├── enrollments.ts
│   │   │   ├── certificates.ts
│   │   │   └── reports.ts
│   │   └── middleware/
│   │       ├── auth.ts                 # Session validation
│   │       ├── tenant.ts               # Tenant resolution
│   │       └── rbac.ts                 # Role-based access control
│   └── styles/
│       └── globals.css                 # Tailwind + tenant CSS variables
├── drizzle.config.ts
├── app.config.ts                       # TanStack Start config
├── package.json
└── tsconfig.json
```

## 8. MVP Scope Boundaries

### In scope (MVP)

- Single-tenant pilot (one Dinas)
- Course CRUD with hybrid lessons (video/text)
- Quiz engine (multiple choice, auto-graded)
- Course assignment to Koperasi
- Learner enrollment and progress tracking
- PDF certificate generation
- Basic dashboard (completion rates, active learners)
- White-label branding (logo, color, name)
- Email + password authentication

### Out of scope (post-MVP)

- Custom domains per tenant
- Live/synchronous training sessions
- Mobile app
- Offline video playback
- Advanced analytics (comparative, predictive)
- Discussion forums / social learning
- SCORM/xAPI compliance
- Payment/billing integration
- Multi-language support
- Notification system (email/push)
- Gamification (badges, leaderboards)
