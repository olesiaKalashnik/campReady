# CampReady - Data Model Design

## Overview

This document defines the database schema for CampReady MVP (Phase 1). The schema is designed for PostgreSQL with Drizzle ORM and follows multi-tenancy patterns using organization-based isolation.

---

## Schema Principles

### Multi-Tenancy
- **Every table** with user data includes `organization_id`
- **All queries** must filter by organization to prevent data leaks
- Organization IDs come from Clerk authentication

### Data Privacy
- Student data is sensitive (children's PII)
- Medical and dietary information requires special handling
- Emergency contact data must be secure
- Comply with COPPA, GDPR requirements

### Scalability
- Designed for MVP but extensible for future phases
- Use integer IDs for performance
- Index frequently queried columns
- Foreign key constraints for data integrity

---

## Entity Relationship Diagram

```
                    ┌──────────────────┐
                    │   Organization   │ (Managed by Clerk)
                    └────────┬─────────┘
                             │ 1:N
                             ▼
                    ┌──────────────────┐
                    │      Trips       │
                    └────────┬─────────┘
                             │ 1:N
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
       ┌───────────┐  ┌───────────┐  ┌───────────┐
       │   Buses   │  │ Students  │  │   Rooms   │
       └─────┬─────┘  └─────┬─────┘  └─────┬─────┘
             │         ╱    │    ╲         │
             │ N:M    ╱     │     ╲ N:M    │ N:M
             │       ╱      │      ╲       │
             │      ╱       │       ╲      │
             │     ╱        │        ╲     │
             │    ╱         │         ╲    │
             │   ╱          │          ╲   │
             │  ╱           │           ╲  │
             │ ╱            │            ╲ │
             ▼╱             │             ╲▼
       ┌──────────────┐     │        ┌──────────────┐
       │     Bus      │     │        │     Room     │
       │ Assignments  │     │        │ Assignments  │
       └──────────────┘     │        └──────────────┘
                            │
                            ▼
                       (Students connect
                        to both junctions)
```

---

## Core Tables (MVP - Phase 1)

### 1. Trips

**Purpose:** Represents a summer camp trip/event

```typescript
// lib/db/schema.ts
import { pgTable, serial, text, timestamp, integer, date } from 'drizzle-orm/pg-core';

export const trips = pgTable('trips', {
  id: serial('id').primaryKey(),
  organizationId: text('organization_id').notNull(),

  // Basic info
  name: text('name').notNull(),
  destination: text('destination'),
  description: text('description'),

  // Dates
  startDate: date('start_date').notNull(),
  endDate: date('end_date').notNull(),

  // Capacity
  maxCapacity: integer('max_capacity').notNull().default(100),

  // Metadata
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
  createdBy: text('created_by').notNull(), // Clerk user ID
});
```

**Indexes:**
```sql
CREATE INDEX idx_trips_organization ON trips(organization_id);
CREATE INDEX idx_trips_dates ON trips(start_date, end_date);
```

**Constraints:**
- `end_date` must be >= `start_date`
- `max_capacity` must be > 0

---

### 2. Students

**Purpose:** Student roster for trips

```typescript
export const students = pgTable('students', {
  id: serial('id').primaryKey(),
  organizationId: text('organization_id').notNull(),
  tripId: integer('trip_id').notNull().references(() => trips.id, { onDelete: 'cascade' }),

  // Basic info
  firstName: text('first_name').notNull(),
  lastName: text('last_name').notNull(),
  age: integer('age'),
  grade: text('grade'),
  gender: text('gender'), // For room assignment logic

  // Health & dietary
  dietaryRestrictions: text('dietary_restrictions'),
  allergies: text('allergies'),
  medicalNotes: text('medical_notes'),
  medications: text('medications'),

  // Emergency contact
  emergencyContactName: text('emergency_contact_name').notNull(),
  emergencyContactPhone: text('emergency_contact_phone').notNull(),
  emergencyContactRelation: text('emergency_contact_relation'),

  // Metadata
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
});
```

**Indexes:**
```sql
CREATE INDEX idx_students_trip ON students(trip_id);
CREATE INDEX idx_students_organization ON students(organization_id);
CREATE INDEX idx_students_name ON students(last_name, first_name);
```

**Notes:**
- Medical data is sensitive - log only IDs, never values
- `gender` is optional but helps with room assignments
- `onDelete: cascade` - if trip deleted, students are removed

---

### 3. Buses

**Purpose:** Bus/transportation configuration for a trip

```typescript
export const buses = pgTable('buses', {
  id: serial('id').primaryKey(),
  organizationId: text('organization_id').notNull(),
  tripId: integer('trip_id').notNull().references(() => trips.id, { onDelete: 'cascade' }),

  // Bus info
  name: text('name').notNull(), // "Bus 1", "Bus A", etc.
  capacity: integer('capacity').notNull().default(50),

  // Optional details
  driverName: text('driver_name'),
  driverPhone: text('driver_phone'),

  // Metadata
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
});
```

**Indexes:**
```sql
CREATE INDEX idx_buses_trip ON buses(trip_id);
CREATE INDEX idx_buses_organization ON buses(organization_id);
```

---

### 4. Bus Assignments

**Purpose:** Junction table - which students are on which bus

```typescript
export const busAssignments = pgTable('bus_assignments', {
  id: serial('id').primaryKey(),
  organizationId: text('organization_id').notNull(),

  busId: integer('bus_id').notNull().references(() => buses.id, { onDelete: 'cascade' }),
  studentId: integer('student_id').notNull().references(() => students.id, { onDelete: 'cascade' }),

  // Optional: specific seat number
  seatNumber: integer('seat_number'),

  // Metadata
  assignedAt: timestamp('assigned_at').defaultNow().notNull(),
});
```

**Indexes:**
```sql
CREATE INDEX idx_bus_assignments_bus ON bus_assignments(bus_id);
CREATE INDEX idx_bus_assignments_student ON bus_assignments(student_id);
CREATE UNIQUE INDEX idx_bus_assignments_unique_student ON bus_assignments(student_id);
```

**Constraints:**
- A student can only be on ONE bus (enforced by unique index)
- Cannot exceed bus capacity (enforced in application logic)

---

### 5. Rooms

**Purpose:** Lodging/room configuration for a trip

```typescript
export const rooms = pgTable('rooms', {
  id: serial('id').primaryKey(),
  organizationId: text('organization_id').notNull(),
  tripId: integer('trip_id').notNull().references(() => trips.id, { onDelete: 'cascade' }),

  // Room info
  name: text('name').notNull(), // "Room 101", "Cabin A", etc.
  capacity: integer('capacity').notNull().default(4),
  roomType: text('room_type'), // "bunk", "standard", "accessible"
  gender: text('gender'), // "male", "female", "mixed" - for filtering

  // Metadata
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
});
```

**Indexes:**
```sql
CREATE INDEX idx_rooms_trip ON rooms(trip_id);
CREATE INDEX idx_rooms_organization ON rooms(organization_id);
CREATE INDEX idx_rooms_gender ON rooms(gender);
```

---

### 6. Room Assignments

**Purpose:** Junction table - which students are in which room

```typescript
export const roomAssignments = pgTable('room_assignments', {
  id: serial('id').primaryKey(),
  organizationId: text('organization_id').notNull(),

  roomId: integer('room_id').notNull().references(() => rooms.id, { onDelete: 'cascade' }),
  studentId: integer('student_id').notNull().references(() => students.id, { onDelete: 'cascade' }),

  // Optional: specific bed assignment
  bedNumber: integer('bed_number'),

  // Metadata
  assignedAt: timestamp('assigned_at').defaultNow().notNull(),
});
```

**Indexes:**
```sql
CREATE INDEX idx_room_assignments_room ON room_assignments(room_id);
CREATE INDEX idx_room_assignments_student ON room_assignments(student_id);
CREATE UNIQUE INDEX idx_room_assignments_unique_student ON room_assignments(student_id);
```

**Constraints:**
- A student can only be in ONE room (enforced by unique index)
- Cannot exceed room capacity (enforced in application logic)

---

## Phase 2 Tables (Future)

### 7. Chaperones

**Purpose:** Adult supervision for trips

```typescript
export const chaperones = pgTable('chaperones', {
  id: serial('id').primaryKey(),
  organizationId: text('organization_id').notNull(),
  tripId: integer('trip_id').notNull().references(() => trips.id, { onDelete: 'cascade' }),

  // Basic info
  firstName: text('first_name').notNull(),
  lastName: text('last_name').notNull(),
  phone: text('phone').notNull(),
  email: text('email'),

  // Assignments
  busId: integer('bus_id').references(() => buses.id),
  roomId: integer('room_id').references(() => rooms.id),

  // Certifications
  firstAidCertified: boolean('first_aid_certified').default(false),
  backgroundCheckDate: date('background_check_date'),

  // Metadata
  createdAt: timestamp('created_at').defaultNow().notNull(),
});
```

---

### 8. Tables (Dining/Seating)

**Purpose:** Meal table assignments

```typescript
export const diningTables = pgTable('dining_tables', {
  id: serial('id').primaryKey(),
  organizationId: text('organization_id').notNull(),
  tripId: integer('trip_id').notNull().references(() => trips.id, { onDelete: 'cascade' }),

  name: text('name').notNull(), // "Table 1", "Table A"
  capacity: integer('capacity').notNull().default(8),

  createdAt: timestamp('created_at').defaultNow().notNull(),
});

export const tableAssignments = pgTable('table_assignments', {
  id: serial('id').primaryKey(),
  organizationId: text('organization_id').notNull(),

  tableId: integer('table_id').notNull().references(() => diningTables.id, { onDelete: 'cascade' }),
  studentId: integer('student_id').notNull().references(() => students.id, { onDelete: 'cascade' }),

  assignedAt: timestamp('assigned_at').defaultNow().notNull(),
});
```

---

## Common Queries

### Get all trips for an organization
```typescript
const orgTrips = await db
  .select()
  .from(trips)
  .where(eq(trips.organizationId, orgId))
  .orderBy(desc(trips.startDate));
```

### Get trip with student count
```typescript
const tripWithCount = await db
  .select({
    ...trips,
    studentCount: sql<number>`count(${students.id})`,
  })
  .from(trips)
  .leftJoin(students, eq(students.tripId, trips.id))
  .where(and(
    eq(trips.id, tripId),
    eq(trips.organizationId, orgId)
  ))
  .groupBy(trips.id);
```

### Get students with bus and room assignments
```typescript
const studentsWithAssignments = await db
  .select({
    student: students,
    bus: buses,
    room: rooms,
  })
  .from(students)
  .leftJoin(busAssignments, eq(busAssignments.studentId, students.id))
  .leftJoin(buses, eq(buses.id, busAssignments.busId))
  .leftJoin(roomAssignments, eq(roomAssignments.studentId, students.id))
  .leftJoin(rooms, eq(rooms.id, roomAssignments.roomId))
  .where(and(
    eq(students.tripId, tripId),
    eq(students.organizationId, orgId)
  ));
```

### Get bus with assigned students
```typescript
const busWithStudents = await db.query.buses.findFirst({
  where: and(
    eq(buses.id, busId),
    eq(buses.organizationId, orgId)
  ),
  with: {
    assignments: {
      with: {
        student: true,
      },
    },
  },
});
```

### Check if bus is over capacity
```typescript
const assignmentCount = await db
  .select({ count: sql<number>`count(*)` })
  .from(busAssignments)
  .where(eq(busAssignments.busId, busId));

const bus = await db.query.buses.findFirst({
  where: eq(buses.id, busId),
});

const isOverCapacity = assignmentCount[0].count > bus.capacity;
```

---

## Data Validation

### Trip Validation (Zod)
```typescript
// lib/validations/trip.ts
import { z } from 'zod';

export const createTripSchema = z.object({
  name: z.string().min(1).max(100),
  destination: z.string().max(200).optional(),
  description: z.string().max(1000).optional(),
  startDate: z.coerce.date(),
  endDate: z.coerce.date(),
  maxCapacity: z.number().int().positive().max(1000),
}).refine(
  (data) => data.endDate >= data.startDate,
  { message: "End date must be after start date", path: ["endDate"] }
);
```

### Student Validation (Zod)
```typescript
// lib/validations/student.ts
export const createStudentSchema = z.object({
  tripId: z.number().int().positive(),
  firstName: z.string().min(1).max(50),
  lastName: z.string().min(1).max(50),
  age: z.number().int().positive().max(25).optional(),
  grade: z.string().max(20).optional(),
  gender: z.enum(['male', 'female', 'other', 'prefer_not_to_say']).optional(),
  dietaryRestrictions: z.string().max(500).optional(),
  allergies: z.string().max(500).optional(),
  medicalNotes: z.string().max(1000).optional(),
  medications: z.string().max(1000).optional(),
  emergencyContactName: z.string().min(1).max(100),
  emergencyContactPhone: z.string().min(10).max(20),
  emergencyContactRelation: z.string().max(50).optional(),
});
```

---

## Drizzle Relations (for query builder)

```typescript
// lib/db/schema.ts
import { relations } from 'drizzle-orm';

export const tripsRelations = relations(trips, ({ many }) => ({
  students: many(students),
  buses: many(buses),
  rooms: many(rooms),
}));

export const studentsRelations = relations(students, ({ one, many }) => ({
  trip: one(trips, {
    fields: [students.tripId],
    references: [trips.id],
  }),
  busAssignment: one(busAssignments, {
    fields: [students.id],
    references: [busAssignments.studentId],
  }),
  roomAssignment: one(roomAssignments, {
    fields: [students.id],
    references: [roomAssignments.studentId],
  }),
}));

export const busesRelations = relations(buses, ({ one, many }) => ({
  trip: one(trips, {
    fields: [buses.tripId],
    references: [trips.id],
  }),
  assignments: many(busAssignments),
}));

export const busAssignmentsRelations = relations(busAssignments, ({ one }) => ({
  bus: one(buses, {
    fields: [busAssignments.busId],
    references: [buses.id],
  }),
  student: one(students, {
    fields: [busAssignments.studentId],
    references: [students.id],
  }),
}));

// Similar for rooms...
```

---

## Migration Strategy

### Initial Migration
```bash
# Generate migration from schema
npx drizzle-kit generate

# Review generated SQL in drizzle/ folder

# Apply migration
npx drizzle-kit migrate
```

### Migration Files
Drizzle generates SQL migrations in `drizzle/` folder:
```sql
-- 0000_initial_schema.sql
CREATE TABLE trips (
  id SERIAL PRIMARY KEY,
  organization_id TEXT NOT NULL,
  name TEXT NOT NULL,
  -- ...
);

CREATE INDEX idx_trips_organization ON trips(organization_id);
-- ...
```

---

## Security Considerations

### Row-Level Security Pattern

**Always filter by organization:**
```typescript
// ❌ BAD - Can access other orgs' data
const trip = await db.query.trips.findFirst({
  where: eq(trips.id, tripId),
});

// ✅ GOOD - Org filter enforced
const trip = await db.query.trips.findFirst({
  where: and(
    eq(trips.id, tripId),
    eq(trips.organizationId, orgId)
  ),
});
```

### Helper Function
```typescript
// lib/db/helpers.ts
import { auth } from '@clerk/nextjs/server';

export async function getOrgId(): Promise<string> {
  const { orgId } = await auth();
  if (!orgId) throw new Error('No organization context');
  return orgId;
}

// Usage
const orgId = await getOrgId();
const trips = await db.query.trips.findMany({
  where: eq(trips.organizationId, orgId),
});
```

### Sensitive Data Logging
```typescript
// ❌ NEVER log sensitive fields
log.info('Student created', {
  studentName: student.firstName, // NO!
  allergies: student.allergies,   // NO!
});

// ✅ Log only IDs and metadata
log.info('Student created', {
  studentId: student.id,
  tripId: student.tripId,
  organizationId: orgId,
  hasAllergies: !!student.allergies,
});
```

---

## Performance Optimization

### Indexes to Add
```sql
-- Critical for multi-tenancy
CREATE INDEX idx_trips_organization ON trips(organization_id);
CREATE INDEX idx_students_organization ON students(organization_id);
CREATE INDEX idx_buses_organization ON buses(organization_id);
CREATE INDEX idx_rooms_organization ON rooms(organization_id);

-- Query performance
CREATE INDEX idx_students_trip ON students(trip_id);
CREATE INDEX idx_buses_trip ON buses(trip_id);
CREATE INDEX idx_rooms_trip ON rooms(trip_id);

-- Assignment lookups
CREATE INDEX idx_bus_assignments_bus ON bus_assignments(bus_id);
CREATE INDEX idx_room_assignments_room ON room_assignments(room_id);

-- Prevent duplicate assignments
CREATE UNIQUE INDEX idx_bus_assignments_unique_student ON bus_assignments(student_id);
CREATE UNIQUE INDEX idx_room_assignments_unique_student ON room_assignments(student_id);
```

### Connection Pooling
```typescript
// lib/db/index.ts
import { neon } from '@neondatabase/serverless';
import { drizzle } from 'drizzle-orm/neon-http';

const sql = neon(process.env.DATABASE_URL!, {
  // Neon handles pooling automatically
});

export const db = drizzle(sql, { schema });
```

---

## Future Schema Additions

### Phase 2
- `chaperones` table
- `dining_tables` and `table_assignments`
- `permission_slips` table (track submission status)

### Phase 3
- `payments` table (track who paid)
- `documents` table (file attachments)
- `messages` table (communication log)
- Parent portal integration (link to Clerk user accounts)

### Phase 4
- `trip_templates` (reusable trip configurations)
- `student_profiles` (reusable student data across trips)
- Activity scheduling tables
- Incident reporting tables

---

## Testing Data

### Seed Data Script
```typescript
// lib/db/seed.ts
import { db } from './index';
import { trips, students, buses, rooms } from './schema';

async function seed() {
  const orgId = 'org_test123';

  // Create a trip
  const [trip] = await db.insert(trips).values({
    organizationId: orgId,
    name: 'Summer Camp 2026',
    destination: 'Lake Tahoe',
    startDate: new Date('2026-07-01'),
    endDate: new Date('2026-07-07'),
    maxCapacity: 100,
    createdBy: 'user_test123',
  }).returning();

  // Create students
  const studentData = Array.from({ length: 50 }, (_, i) => ({
    organizationId: orgId,
    tripId: trip.id,
    firstName: `Student${i + 1}`,
    lastName: `LastName${i + 1}`,
    age: 10 + (i % 5),
    gender: i % 2 === 0 ? 'male' : 'female',
    emergencyContactName: `Parent${i + 1}`,
    emergencyContactPhone: `555-0${String(i).padStart(3, '0')}`,
  }));

  await db.insert(students).values(studentData);

  console.log('Seed complete!');
}

seed();
```

---

*Last Updated: 2026-01-04*
