# Task 01: Project Scaffolding

## Summary
Initialize the project with TanStack Start, Tailwind CSS v4, and shadcn/ui. This is the foundation for everything else.

## Prerequisites
None — this is the first task.

## Goal
A working TanStack Start application that renders a page at `http://localhost:3000` with Tailwind styling and shadcn components available.

## Files to Create
- `package.json`
- `tsconfig.json`
- `vite.config.ts`
- `.env`
- `.gitignore`
- `src/lib/utils.ts`
- `src/styles/globals.css`
- `components.json`
- `src/router.tsx`
- `src/routes/__root.tsx`
- `src/routes/index.tsx`

## Steps

### Step 1: Initialize npm project
- [ ] Run:
```bash
cd /Users/okyirmawan/code/nusalab/lms
npm init -y
```

### Step 2: Install dependencies
- [ ] Run:
```bash
npm install @tanstack/react-start @tanstack/react-router @tanstack/react-query react react-dom
npm install drizzle-orm pg better-auth zod dotenv
npm install tailwindcss @tailwindcss/vite class-variance-authority clsx tailwind-merge lucide-react tw-animate-css
npm install -D @vitejs/plugin-react typescript @types/react @types/react-dom @types/pg drizzle-kit tsx vite vitest @testing-library/react
```

### Step 3: Create tsconfig.json
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/tsconfig.json`:
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src", "tests"]
}
```

### Step 4: Create vite.config.ts
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/vite.config.ts`:
```typescript
import { defineConfig } from "vite";
import { tanstackStart } from "@tanstack/react-start/plugin/vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  server: { port: 3000 },
  resolve: {
    alias: {
      "@": "/src",
    },
  },
  plugins: [tanstackStart(), react(), tailwindcss()],
});
```

### Step 5: Create .env
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/.env`:
```
DATABASE_URL=postgresql://user:password@localhost:5432/lms_dev
BETTER_AUTH_SECRET=change-me-to-a-random-string
BETTER_AUTH_URL=http://localhost:3000
BASE_DOMAIN=localhost:3000
```

### Step 6: Create .gitignore
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/.gitignore`:
```
node_modules
dist
.output
.vinxi
.env
drizzle/meta
.superpowers
```

### Step 7: Create src/lib/utils.ts
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/src/lib/utils.ts`:
```typescript
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

### Step 8: Create src/styles/globals.css
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/src/styles/globals.css`:
```css
@import "tailwindcss";
@import "tw-animate-css";

@custom-variant dark (&:is(.dark *));

@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-card: var(--card);
  --color-card-foreground: var(--card-foreground);
  --color-popover: var(--popover);
  --color-popover-foreground: var(--popover-foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-secondary: var(--secondary);
  --color-secondary-foreground: var(--secondary-foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-accent: var(--accent);
  --color-accent-foreground: var(--accent-foreground);
  --color-destructive: var(--destructive);
  --color-destructive-foreground: var(--destructive-foreground);
  --color-border: var(--border);
  --color-input: var(--input);
  --color-ring: var(--ring);
  --radius-sm: calc(var(--radius) * 0.6);
  --radius-md: calc(var(--radius) * 0.8);
  --radius-lg: var(--radius);
  --radius-xl: calc(var(--radius) * 1.4);
  --color-tenant-primary: var(--tenant-primary, var(--primary));
}

:root {
  --radius: 0.625rem;
  --background: oklch(1 0 0);
  --foreground: oklch(0.145 0 0);
  --card: oklch(1 0 0);
  --card-foreground: oklch(0.145 0 0);
  --popover: oklch(1 0 0);
  --popover-foreground: oklch(0.145 0 0);
  --primary: oklch(0.205 0 0);
  --primary-foreground: oklch(0.985 0 0);
  --secondary: oklch(0.97 0 0);
  --secondary-foreground: oklch(0.205 0 0);
  --muted: oklch(0.97 0 0);
  --muted-foreground: oklch(0.556 0 0);
  --accent: oklch(0.97 0 0);
  --accent-foreground: oklch(0.205 0 0);
  --destructive: oklch(0.577 0.245 27.325);
  --destructive-foreground: oklch(0.577 0.245 27.325);
  --border: oklch(0.922 0 0);
  --input: oklch(0.922 0 0);
  --ring: oklch(0.708 0 0);
}

@layer base {
  * {
    @apply border-border outline-ring/50;
  }
  body {
    @apply bg-background text-foreground;
  }
}
```

### Step 9: Create components.json
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/components.json`:
```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "default",
  "rsc": false,
  "tsx": true,
  "tailwind": {
    "config": "",
    "css": "src/styles/globals.css",
    "baseColor": "neutral",
    "cssVariables": true,
    "prefix": ""
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  },
  "iconLibrary": "lucide"
}
```

### Step 10: Create src/router.tsx
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/src/router.tsx`:
```typescript
import { createRouter } from "@tanstack/react-router";
import { routeTree } from "./routeTree.gen";

export function getRouter() {
  const router = createRouter({ routeTree, scrollRestoration: true });
  return router;
}

declare module "@tanstack/react-router" {
  interface Register {
    router: ReturnType<typeof getRouter>;
  }
}
```

### Step 11: Create src/routes/__root.tsx
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/src/routes/__root.tsx`:
```tsx
import {
  createRootRoute,
  HeadContent,
  Outlet,
  Scripts,
} from "@tanstack/react-router";
import "@/styles/globals.css";

export const Route = createRootRoute({
  head: () => ({
    meta: [
      { charSet: "utf-8" },
      { name: "viewport", content: "width=device-width, initial-scale=1" },
      { title: "LMS Koperasi Merah Putih" },
    ],
  }),
  component: RootLayout,
});

function RootLayout() {
  return (
    <html lang="id">
      <head>
        <HeadContent />
      </head>
      <body>
        <Outlet />
        <Scripts />
      </body>
    </html>
  );
}
```

### Step 12: Create src/routes/index.tsx
- [ ] Write `/Users/okyirmawan/code/nusalab/lms/src/routes/index.tsx`:
```tsx
import { createFileRoute } from "@tanstack/react-router";

export const Route = createFileRoute("/")({
  component: () => <h1>LMS Koperasi Merah Putih</h1>,
});
```

### Step 13: Add shadcn components
- [ ] Run:
```bash
npx shadcn@latest add button card input label table badge separator dropdown-menu dialog form select textarea tabs avatar progress
```

### Step 14: Initialize git and commit
- [ ] Run:
```bash
git init
git add .
git commit -m "feat: project scaffolding — TanStack Start, Tailwind v4, shadcn"
```

## Verification
- [ ] `npm run dev` starts without errors
- [ ] `http://localhost:3000` shows "LMS Koperasi Merah Putih"
- [ ] `src/components/ui/` contains shadcn components
- [ ] TypeScript compiles without errors

## Commit
```
feat: project scaffolding — TanStack Start, Tailwind v4, shadcn
```
