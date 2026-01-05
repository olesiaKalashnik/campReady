# CampReady - Project Structure

## Overview

This document defines the recommended project structure for CampReady, a Next.js 15 application using the App Router, TypeScript, Drizzle ORM, and Clerk authentication.

---

## Complete Directory Structure

```
campReady/
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions for CI/CD
├── .vscode/
│   └── settings.json                 # VSCode workspace settings
├── app/                              # Next.js 15 App Router
│   ├── (auth)/                       # Auth route group (layout without navbar)
│   │   ├── sign-in/
│   │   │   └── page.tsx
│   │   └── sign-up/
│   │       └── page.tsx
│   ├── (dashboard)/                  # Protected routes (layout with navbar)
│   │   ├── trips/
│   │   │   ├── page.tsx              # Trip list
│   │   │   ├── [tripId]/
│   │   │   │   ├── page.tsx          # Trip details
│   │   │   │   ├── students/
│   │   │   │   │   └── page.tsx      # Student management
│   │   │   │   ├── buses/
│   │   │   │   │   └── page.tsx      # Bus planning
│   │   │   │   └── rooms/
│   │   │   │       └── page.tsx      # Room assignments
│   │   │   └── new/
│   │   │       └── page.tsx          # Create trip
│   │   ├── layout.tsx                # Dashboard layout (navbar, sidebar)
│   │   └── page.tsx                  # Dashboard home
│   ├── api/                          # API routes
│   │   ├── trips/
│   │   │   ├── route.ts              # GET /api/trips, POST /api/trips
│   │   │   └── [tripId]/
│   │   │       ├── route.ts          # GET/PATCH/DELETE /api/trips/:id
│   │   │       ├── students/
│   │   │       │   └── route.ts
│   │   │       ├── buses/
│   │   │       │   └── route.ts
│   │   │       └── rooms/
│   │   │           └── route.ts
│   │   └── webhooks/
│   │       └── clerk/
│   │           └── route.ts          # Clerk webhooks
│   ├── layout.tsx                    # Root layout
│   ├── page.tsx                      # Landing page
│   └── globals.css                   # Global styles
├── components/                       # React components
│   ├── ui/                           # shadcn/ui components
│   │   ├── button.tsx
│   │   ├── dialog.tsx
│   │   ├── form.tsx
│   │   ├── input.tsx
│   │   ├── label.tsx
│   │   ├── select.tsx
│   │   ├── table.tsx
│   │   └── ...
│   ├── trips/                        # Trip-specific components
│   │   ├── trip-card.tsx
│   │   ├── trip-form.tsx
│   │   ├── trip-list.tsx
│   │   └── trip-header.tsx
│   ├── students/                     # Student components
│   │   ├── student-form.tsx
│   │   ├── student-list.tsx
│   │   ├── student-card.tsx
│   │   └── student-table.tsx
│   ├── buses/                        # Bus components
│   │   ├── bus-assignment.tsx
│   │   ├── bus-planner.tsx
│   │   ├── bus-card.tsx
│   │   └── bus-capacity-indicator.tsx
│   ├── rooms/                        # Room components
│   │   ├── room-assignment.tsx
│   │   ├── room-planner.tsx
│   │   ├── room-card.tsx
│   │   └── roommate-suggestions.tsx
│   └── layout/                       # Layout components
│       ├── navbar.tsx
│       ├── sidebar.tsx
│       ├── footer.tsx
│       └── page-header.tsx
├── lib/                              # Utilities and shared code
│   ├── db/                           # Database
│   │   ├── index.ts                  # Drizzle client instance
│   │   ├── schema.ts                 # Database schema (all tables)
│   │   └── migrations/               # SQL migrations
│   ├── actions/                      # Server Actions
│   │   ├── trips.ts                  # Trip CRUD actions
│   │   ├── students.ts               # Student CRUD actions
│   │   ├── buses.ts                  # Bus assignment actions
│   │   └── rooms.ts                  # Room assignment actions
│   ├── validations/                  # Zod schemas
│   │   ├── trip.ts                   # Trip validation schemas
│   │   ├── student.ts                # Student validation schemas
│   │   ├── bus.ts                    # Bus validation schemas
│   │   ├── room.ts                   # Room validation schemas
│   │   └── common.ts                 # Shared validation utilities
│   ├── utils/                        # Utility functions
│   │   ├── cn.ts                     # Class name merger (clsx + tailwind-merge)
│   │   ├── formatting.ts             # Date, number formatting
│   │   ├── calculations.ts           # Bus/room calculations
│   │   └── sanitize.ts               # PII sanitization for logs
│   ├── logger.ts                     # Axiom logger wrapper
│   ├── auth.ts                       # Clerk helpers
│   └── constants.ts                  # App constants (bus capacity, etc.)
├── hooks/                            # Custom React hooks
│   ├── use-trips.ts                  # Trip data fetching
│   ├── use-students.ts               # Student data fetching
│   ├── use-buses.ts                  # Bus data fetching
│   ├── use-rooms.ts                  # Room data fetching
│   └── use-toast.ts                  # Toast notifications
├── types/                            # TypeScript types
│   ├── database.ts                   # Generated from Drizzle schema
│   ├── api.ts                        # API request/response types
│   ├── components.ts                 # Component prop types
│   └── index.ts                      # Re-exports all types
├── public/                           # Static assets
│   ├── images/
│   │   ├── logo.svg
│   │   └── placeholders/
│   └── fonts/
├── tests/                            # Test files
│   ├── unit/
│   │   ├── utils/
│   │   └── components/
│   ├── integration/
│   │   └── api/
│   └── e2e/
│       └── trips.spec.ts
├── docs/                             # Project documentation
│   ├── CLAUDE.md                     # Project guidelines
│   ├── FEATURES.md                   # Feature roadmap
│   ├── OBSERVABILITY.md              # Monitoring & logging
│   ├── DATA_MODEL.md                 # Database schema (to be created)
│   ├── API.md                        # API documentation (to be created)
│   └── DEPLOYMENT.md                 # Deployment guide (to be created)
├── drizzle/                          # Drizzle migrations output
├── .env.example                      # Example environment variables
├── .env.local                        # Local environment (gitignored)
├── .eslintrc.json                    # ESLint config
├── .gitignore                        # Git ignore rules
├── .prettierrc                       # Prettier config
├── components.json                   # shadcn/ui config
├── drizzle.config.ts                 # Drizzle config
├── middleware.ts                     # Next.js middleware (auth, logging)
├── next.config.js                    # Next.js config
├── package.json                      # Dependencies
├── postcss.config.js                 # PostCSS config (for Tailwind)
├── README.md                         # Project README
├── sentry.client.config.ts           # Sentry client config
├── sentry.server.config.ts           # Sentry server config
├── tailwind.config.ts                # Tailwind config
└── tsconfig.json                     # TypeScript config
```

---

## Key Design Patterns

### 1. App Router Route Groups

**Route groups** organize routes without affecting URLs.

#### `(auth)` Group
- **Purpose:** Authentication pages
- **Layout:** No navbar/sidebar, centered forms
- **Routes:**
  - `/sign-in` → `app/(auth)/sign-in/page.tsx`
  - `/sign-up` → `app/(auth)/sign-up/page.tsx`

#### `(dashboard)` Group
- **Purpose:** Protected application pages
- **Layout:** Navbar, sidebar, organization context
- **Routes:**
  - `/trips` → `app/(dashboard)/trips/page.tsx`
  - `/trips/123` → `app/(dashboard)/trips/[tripId]/page.tsx`
  - `/trips/123/students` → `app/(dashboard)/trips/[tripId]/students/page.tsx`

**Benefits:**
- Different layouts without URL nesting
- Clean URLs (no `/dashboard` prefix)
- Shared layouts via `layout.tsx`

---

### 2. Component Organization

**Domain-based organization** (not type-based):

```
components/
  trips/          # All trip-related components
  students/       # All student-related components
  buses/          # All bus-related components
  rooms/          # All room-related components
  ui/             # Shared UI primitives (shadcn/ui)
  layout/         # Layout components
```

**Why?**
- Easy to find related code
- Can delete entire feature folder if needed
- Scales better than organizing by component type

**Naming conventions:**
- Files: `kebab-case.tsx`
- Components: `PascalCase`
- Props: `ComponentNameProps`

**Example:**
```typescript
// components/trips/trip-card.tsx
interface TripCardProps {
  trip: Trip;
  onEdit?: () => void;
}

export function TripCard({ trip, onEdit }: TripCardProps) {
  // ...
}
```

---

### 3. Database Layer

**Centralized schema:**
```typescript
// lib/db/schema.ts
import { pgTable, serial, text, timestamp } from 'drizzle-orm/pg-core';

export const trips = pgTable('trips', {
  id: serial('id').primaryKey(),
  organizationId: text('organization_id').notNull(),
  name: text('name').notNull(),
  createdAt: timestamp('created_at').defaultNow(),
});

export const students = pgTable('students', { /* ... */ });
export const buses = pgTable('buses', { /* ... */ });
export const rooms = pgTable('rooms', { /* ... */ });
```

**Database client:**
```typescript
// lib/db/index.ts
import { drizzle } from 'drizzle-orm/neon-http';
import { neon } from '@neondatabase/serverless';
import * as schema from './schema';

const sql = neon(process.env.DATABASE_URL!);
export const db = drizzle(sql, { schema });
```

**Future:** If schema grows, split into multiple files:
```
lib/db/schema/
  trips.ts
  students.ts
  buses.ts
  rooms.ts
  index.ts      # Re-exports all
```

---

### 4. Server Actions vs API Routes

**Use Server Actions for:**
- Form submissions
- CRUD operations from React components
- Simple mutations

```typescript
// lib/actions/trips.ts
'use server';

import { auth } from '@clerk/nextjs/server';
import { revalidatePath } from 'next/cache';

export async function createTrip(data: CreateTripInput) {
  const { orgId } = await auth();
  if (!orgId) throw new Error('Unauthorized');

  const trip = await db.insert(trips).values({
    ...data,
    organizationId: orgId,
  });

  revalidatePath('/trips');
  return trip;
}
```

**Use API Routes for:**
- Webhooks (Clerk, Stripe, etc.)
- External API integrations
- When you need REST endpoints
- Complex operations requiring middleware

```typescript
// app/api/webhooks/clerk/route.ts
export async function POST(req: Request) {
  // Handle Clerk webhook
}
```

**For CampReady:**
- **Primarily Server Actions** (simpler, less boilerplate)
- **API routes** only for webhooks

---

### 5. Validation Layer

**Zod schemas for type-safe validation:**

```typescript
// lib/validations/trip.ts
import { z } from 'zod';

export const createTripSchema = z.object({
  name: z.string().min(1, 'Name required').max(100),
  startDate: z.coerce.date(),
  endDate: z.coerce.date(),
  maxCapacity: z.number().positive(),
});

export type CreateTripInput = z.infer<typeof createTripSchema>;
```

**Use in Server Actions:**
```typescript
export async function createTrip(rawData: unknown) {
  const data = createTripSchema.parse(rawData); // Validates & types
  // data is now typed as CreateTripInput
}
```

**Use in forms:**
```typescript
// With React Hook Form + Zod
const form = useForm<CreateTripInput>({
  resolver: zodResolver(createTripSchema),
});
```

---

### 6. Type Safety

**Database types from Drizzle:**
```typescript
// types/database.ts
import { InferSelectModel, InferInsertModel } from 'drizzle-orm';
import { trips, students, buses, rooms } from '@/lib/db/schema';

// Select types (from DB)
export type Trip = InferSelectModel<typeof trips>;
export type Student = InferSelectModel<typeof students>;
export type Bus = InferSelectModel<typeof buses>;
export type Room = InferSelectModel<typeof rooms>;

// Insert types (to DB)
export type NewTrip = InferInsertModel<typeof trips>;
export type NewStudent = InferInsertModel<typeof students>;
```

**Composite types for API:**
```typescript
// types/api.ts
export type TripWithStudents = Trip & {
  students: Student[];
};

export type TripWithAssignments = Trip & {
  students: Student[];
  buses: Bus[];
  rooms: Room[];
};
```

---

### 7. Import Aliases

**Configure in `tsconfig.json`:**
```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./*"],
      "@/components/*": ["./components/*"],
      "@/lib/*": ["./lib/*"],
      "@/types/*": ["./types/*"],
      "@/hooks/*": ["./hooks/*"]
    }
  }
}
```

**Usage:**
```typescript
// Instead of: import { Button } from '../../../components/ui/button'
import { Button } from '@/components/ui/button';
import { createTrip } from '@/lib/actions/trips';
import { Trip } from '@/types/database';
import { useTrips } from '@/hooks/use-trips';
```

---

### 8. Environment Variables

**`.env.example`** (committed to git):
```env
# Database
DATABASE_URL=postgresql://user:password@host/database

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...

# Observability
NEXT_PUBLIC_SENTRY_DSN=https://...
SENTRY_AUTH_TOKEN=...
NEXT_PUBLIC_AXIOM_DATASET=campready
AXIOM_TOKEN=...

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

**`.env.local`** (gitignored, actual values):
- Developer fills in real values
- Never committed

**Access in code:**
```typescript
// Server-side
const dbUrl = process.env.DATABASE_URL;

// Client-side (must be NEXT_PUBLIC_*)
const clerkKey = process.env.NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY;
```

---

### 9. Middleware

**`middleware.ts`** at root level:

```typescript
import { clerkMiddleware } from '@clerk/nextjs/server';
import { Logger } from 'next-axiom';

export default clerkMiddleware((auth, req) => {
  // Log all requests
  const logger = new Logger();
  logger.middleware(req);

  // Protect dashboard routes
  if (req.nextUrl.pathname.startsWith('/trips')) {
    auth().protect();
  }
});

export const config = {
  matcher: ['/((?!.*\\..*|_next).*)', '/', '/(api|trpc)(.*)'],
};
```

---

### 10. File Naming Conventions

**Folders & files:**
- `kebab-case` for all folders and files
- Examples: `trip-card.tsx`, `student-list.tsx`, `use-trips.ts`

**React components:**
- `PascalCase` for component names
- Examples: `TripCard`, `StudentList`, `BusPlanner`

**Functions & variables:**
- `camelCase` for functions and variables
- Examples: `createTrip`, `calculateBusCapacity`

**Constants:**
- `UPPER_SNAKE_CASE` for constants
- Examples: `MAX_BUS_CAPACITY`, `DEFAULT_ROOM_SIZE`

**Types & Interfaces:**
- `PascalCase` for types and interfaces
- Examples: `Trip`, `CreateTripInput`, `TripCardProps`

---

## Documentation Structure

**All docs in `/docs` folder:**

```
docs/
  CLAUDE.md              # Project guidelines & context
  FEATURES.md            # Feature roadmap
  OBSERVABILITY.md       # Monitoring & logging
  DATA_MODEL.md          # Database schema (to be created)
  API.md                 # API documentation (to be created)
  DEPLOYMENT.md          # Deployment guide (to be created)
```

**Root-level docs:**
- `README.md` - Quick start guide for developers
- `PROJECT_STRUCTURE.md` - This file

---

## Best Practices

### Code Organization
✅ Group by feature/domain, not by type
✅ Use route groups for different layouts
✅ Co-locate related code
✅ Keep components small and focused
✅ Use Server Actions for mutations
✅ Use API routes only for webhooks

### Imports
✅ Use import aliases (`@/components/*`)
✅ Sort imports: external → internal → relative
✅ Group imports logically

### Type Safety
✅ Infer types from Drizzle schemas
✅ Use Zod for runtime validation
✅ Define API types explicitly
✅ Avoid `any`, use `unknown` for uncertain types

### File Structure
✅ One component per file
✅ Co-locate tests near source files
✅ Keep files under 300 lines (refactor if larger)
✅ Use barrel exports (`index.ts`) sparingly

---

## Migration Path

**Starting point:** Empty repository

**Phase 1: Setup**
1. Initialize Next.js with TypeScript
2. Set up ESLint, Prettier
3. Configure Tailwind CSS
4. Initialize shadcn/ui
5. Set up Clerk authentication

**Phase 2: Database**
1. Configure Drizzle ORM
2. Create initial schema
3. Set up migrations
4. Connect to Neon database

**Phase 3: Observability**
1. Configure Sentry
2. Set up Axiom logging
3. Add error boundaries
4. Create logger utilities

**Phase 4: Features**
1. Build MVP features (trips, students, buses, rooms)
2. Add tests
3. Deploy to Vercel

---

## Future Considerations

**When to refactor:**

**From single schema file → multiple schema files:**
- When `schema.ts` exceeds 500 lines
- Split by domain (trips, students, buses, rooms)

**From domain components → feature modules:**
- When features become very complex
- When you need strict boundaries
- Consider feature-first structure

**From Server Actions → API routes:**
- When you need REST APIs for external consumption
- When operations become very complex
- When you need custom middleware

---

## Tooling Recommendations

**VSCode Extensions:**
- ESLint
- Prettier
- Tailwind CSS IntelliSense
- Error Lens
- Prisma (works with Drizzle for syntax highlighting)

**VSCode Settings (`.vscode/settings.json`):**
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "typescript.preferences.importModuleSpecifier": "non-relative"
}
```

---

## Summary

**Key Principles:**
1. **Domain-based organization** - Group by feature, not type
2. **Type safety everywhere** - TypeScript, Zod, Drizzle
3. **Server Actions first** - Simpler than API routes for CRUD
4. **Import aliases** - Clean, maintainable imports
5. **Documentation in `/docs`** - Centralized knowledge base

This structure is designed to:
- Scale from MVP to production
- Maintain clarity as complexity grows
- Follow Next.js 15 best practices
- Support learning and iteration

---

*Last Updated: 2026-01-04*
