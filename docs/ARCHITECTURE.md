# Architecture Overview

## Project Goal

Build an MVP Learning Management System (LMS) for **Koperasi Merah Putih** — Indonesia's national program of 80,000+ village cooperatives. The LMS enables Dinas Koperasi (regional government cooperative offices) to deliver training courses to cooperative staff at the village level.

**Product**: SaaS LMS by Nusalab
**Buyer**: Dinas Koperasi (regional government)
**End Users**: Cooperative staff (pengurus, pengawas) — village-level, low tech-savviness
**Scope**: MVP / Pilot for one Dinas region

## Business Model

Government/institutional contracts: Nusalab sells to Dinas Koperasi at the regional level. The Dinas rolls out the platform to cooperatives under them. Each Dinas gets a white-labeled tenant with their own branding.

## System Architecture

**Monolithic full-stack application.** One deployable unit handles SSR, API, and business logic.

```
                          ┌─────────────────────┐
                          │   Cloudflare CDN     │
                          └──────────┬──────────┘
                                     │
                          ┌──────────▼──────────┐
                          │   TanStack Start     │
                          │   (SSR + Server Fns) │
                          └──┬──────────────┬───┘
                             │              │
                  ┌──────────▼──┐    ┌──────▼───────┐
                  │ PostgreSQL  │    │ Cloudflare R2 │
                  │   (Neon)    │    │ (static files)│
                  └─────────────┘    └──────────────┘
                                            │
                                     ┌──────▼───────┐
                                     │   YouTube     │
                                     │ (video embed) │
                                     └──────────────┘
```

## Tenant Hierarchy

```
Platform (Nusalab)
└── Dinas Koperasi (tenant)        ← one per regional government office
    └── Koperasi                   ← village cooperative
        └── Learner                ← cooperative staff member
```

## User Roles & RBAC

| Role | Scope | Access |
|------|-------|--------|
| **Super Admin** | Platform-wide | Manage tenants, system config, platform stats |
| **Dinas Admin** | One tenant | Manage Koperasi, create courses, assign courses, view reports, branding |
| **Koperasi Admin** | One Koperasi | Manage members, view assigned courses, track member progress |
| **Learner** | Self | View assigned courses, take lessons/quizzes, download certificates |

**Access control rules:**
- Super Admin routes are under `/_admin` layout — enforced by `beforeLoad` checking `role === "super_admin"`
- All other authenticated routes are under `/_auth` layout — enforced by `beforeLoad` checking session exists
- Within `/_auth`, server functions check the user's role before executing. Dinas Admin functions verify `tenantId` matches. Koperasi Admin functions verify `koperasiId` matches.
- Learners can only access their own enrollments and progress.

## Multi-Tenancy

**Single database, shared schema.** Every tenant-scoped table has a `tenant_id` column. Data isolation is enforced at the query layer — every query includes a `WHERE tenant_id = ?` clause.

**Tenant resolution** uses subdomain-based routing:

1. Check `tenant_domains` table for `Host` header match (for future custom domains)
2. Extract subdomain from `Host` header → look up tenant by `slug`
3. No match → 404

Example: `dinas-jatim.nusalab.id` → subdomain `dinas-jatim` → tenant with `slug = "dinas-jatim"`

**White-labeling:** Each tenant has `logo_url`, `primary_color`, and `name`. Applied at render time via CSS variables (`--tenant-primary`).

## Data Model

```
tenants
├── id, name, slug, logo_url, primary_color
├── created_at, updated_at

tenant_domains (empty for MVP — wired for future custom domains)
├── id, tenant_id, domain (unique), verified
├── created_at

koperasi
├── id, tenant_id, name, code, address, village, district
├── created_at, updated_at

lms_profiles (extends Better Auth user with LMS-specific fields)
├── id, auth_user_id (unique), tenant_id, koperasi_id
├── role (super_admin | dinas_admin | koperasi_admin | learner)
├── created_at, updated_at

courses
├── id, tenant_id, title, description, thumbnail_url
├── status (draft | published | archived)
├── created_at, updated_at

lessons
├── id, course_id, title, order
├── type (video | text | video_text)
├── video_url (YouTube unlisted), duration_seconds
├── text_content (markdown)
├── created_at, updated_at

quizzes
├── id, lesson_id, title, passing_score
├── questions (jsonb: [{question, options[], correctAnswer}])

course_assignments
├── id, course_id, koperasi_id, assigned_at

enrollments
├── id, user_id, course_id
├── progress_percent, status (in_progress | completed)
├── enrolled_at, completed_at

lesson_progress
├── id, enrollment_id, lesson_id
├── watched_seconds, completed
├── quiz_score, quiz_passed

certificates
├── id, enrollment_id, user_id, course_id
├── certificate_number (unique), issued_at, pdf_url
```

**Relationships:**
- `tenant` 1:N `koperasi`
- `tenant` 1:N `lms_profiles` (users)
- `tenant` 1:N `courses`
- `koperasi` 1:N `lms_profiles`
- `course` 1:N `lessons`
- `lesson` 1:1 `quiz` (optional)
- `course` N:N `koperasi` (via `course_assignments`)
- `user` 1:N `enrollments`
- `enrollment` 1:N `lesson_progress`
- `enrollment` 1:1 `certificate` (on completion)

**Key decisions:**
- Quiz questions stored as JSONB — simple for MVP, avoids deep table hierarchy
- Course assignments at Koperasi level — Dinas Admin assigns a course to a Koperasi, all learners in that Koperasi get access
- `lms_profiles` is separate from Better Auth's `user` table — decouples auth from LMS domain
- Videos hosted on YouTube (unlisted) — zero storage/bandwidth cost, adaptive streaming built-in

## Tech Stack

| Concern | Choice | Why |
|---------|--------|-----|
| Framework | TanStack Start | Full-stack SSR + server functions in one process |
| UI | Tailwind CSS v4 + shadcn/ui | Rapid UI development, accessible components |
| Auth | Better Auth | Lightweight, self-hosted, TypeScript-native |
| ORM | Drizzle ORM | Type-safe, lightweight, great PostgreSQL support |
| Validation | Zod | Schema validation shared between client/server |
| Video | YouTube embed (iframe) | Zero cost, adaptive streaming, familiar to users |
| PDF | @react-pdf/renderer | Server-side certificate PDF generation |
| Rich Text | Tiptap | Lesson text content editing |
| Markdown | react-markdown | Lesson text content rendering |

## Storage

| What | Where | Why |
|------|-------|-----|
| Application data | PostgreSQL (Neon) | Managed, free tier for MVP |
| Videos | YouTube (unlisted) | Zero storage/bandwidth cost |
| Thumbnails, logos, certificates | Cloudflare R2 | Zero egress fees |

## Deployment (MVP)

| Component | Platform | Why |
|-----------|----------|-----|
| App server | Railway or Fly.io | Simple container deployment |
| Database | Neon (serverless PostgreSQL) | Free tier, auto-scaling |
| Static assets | Cloudflare R2 | Zero egress |
| CDN | Cloudflare | Cache delivery |

## Project Structure

```
lms/
├── src/
│   ├── routes/                    # TanStack Start file-based routes
│   │   ├── __root.tsx             # HTML shell, tenant theme
│   │   ├── _auth.tsx              # Protected layout (session required)
│   │   ├── _auth/                 # All authenticated pages
│   │   ├── _admin.tsx             # Super Admin layout
│   │   ├── _admin/                # Super Admin pages
│   │   ├── api/auth/$.ts          # Better Auth catch-all
│   │   ├── login.tsx              # Public login
│   │   └── verify.$certNum.tsx    # Public cert verification
│   ├── components/
│   │   ├── ui/                    # shadcn components
│   │   ├── layout/                # Sidebar, header
│   │   ├── course-builder/        # Course creation forms
│   │   ├── lesson-viewer/         # Video/text renderers
│   │   ├── quiz/                  # Quiz player/result
│   │   └── dashboard/             # Stats widgets
│   ├── lib/
│   │   ├── db/schema.ts           # Drizzle table definitions
│   │   ├── db/index.ts            # DB connection
│   │   ├── auth.ts                # Better Auth server config
│   │   ├── auth-client.ts         # Better Auth client
│   │   ├── tenant.ts              # Tenant resolution
│   │   └── utils.ts               # cn() utility
│   ├── server/
│   │   ├── functions/             # Server functions by domain
│   │   └── middleware/            # Auth, tenant, RBAC middleware
│   └── styles/globals.css         # Tailwind + shadcn theme
├── tests/                         # Vitest test files
├── scripts/seed.ts                # Database seed script
├── drizzle.config.ts
├── vite.config.ts
├── components.json
├── tsconfig.json
└── package.json
```

## MVP Scope

### In scope
- Single-tenant pilot (one Dinas)
- Course CRUD with hybrid lessons (video/text/both)
- Quiz engine (multiple choice, auto-graded)
- Course assignment to Koperasi (auto-enrolls learners)
- Learner progress tracking
- PDF certificate generation with public verification
- Basic dashboard (completion rates, active learners)
- White-label branding (logo, color, name)
- Email + password authentication
- CSV report export

### Out of scope (post-MVP)
- Custom domains per tenant
- Live/synchronous training
- Mobile app
- Offline video playback
- Advanced analytics
- Discussion forums
- SCORM/xAPI compliance
- Payment/billing
- Multi-language support
- Notifications (email/push)
- Gamification
