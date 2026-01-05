# CampReady - Feature Specification

## Overview
This document outlines all planned features for CampReady, organized by development phase. The focus is on solving the real-world workflow of teachers organizing summer camp trips, particularly handling the dynamic nature of student registrations and cancellations.

---

## Core User Workflow

**Primary User:** Teacher/Camp Coordinator at a school
**Primary Task:** Organize a summer camp trip for students

**Key Challenges:**
- Students register and cancel frequently up until the trip
- Transportation, lodging, and seating need constant re-arrangement
- Managing kids' data requires security and compliance
- Multiple schools may use the system independently

---

## MVP - Phase 1 (First Working Version)

### 1.1 Trip Management
**Purpose:** Create and manage individual camp trips

**Features:**
- Create new trip with basic information:
  - Trip name
  - Destination
  - Start and end dates
  - Maximum capacity
  - Description/notes
- View list of all trips for the organization
- Edit trip details
- Archive/delete trips
- Trip status indicators (Planning, Active, Completed)

**Database Entities:**
- `trips` table with organizationId for multi-tenancy

---

### 1.2 Student Management
**Purpose:** Add students to trips and manage their information

**Features:**
- Add student to trip with:
  - Full name
  - Age/Grade
  - Dietary restrictions
  - Medical notes/allergies
  - Emergency contact info (parent name, phone)
- Edit student information
- Remove student from trip (cancellation)
- View student roster for a trip
- Search/filter students

**Database Entities:**
- `students` table with organizationId
- Relationship to trips (many-to-many via junction table)

**Critical UX:**
- Quick add form (minimal fields to start)
- Confirmation before removal
- Visual indication of recently added/removed students

---

### 1.3 Bus Planning
**Purpose:** Calculate buses needed and assign students

**Features:**
- Configure bus capacity (default: 50 seats, configurable per trip)
- Auto-calculate number of buses needed based on student count
- Assign students to specific buses
- View bus assignments (which students on which bus)
- Handle unassigned students (show warnings)
- Reassign students between buses (drag-and-drop or select interface)

**Smart Features:**
- Suggest balanced distribution across buses
- Flag overloaded buses
- Show remaining capacity per bus

**Database Entities:**
- `buses` table (linked to trip)
- `bus_assignments` junction table (student ↔ bus)

---

### 1.4 Room Assignments
**Purpose:** Assign students to rooms/roommates

**Features:**
- Configure room capacity (2-bed, 4-bed, etc.)
- Create rooms for the trip
- Assign students to rooms
- View room assignments
- Handle gender separation (boys/girls in different rooms)
- Flag capacity issues

**Smart Features:**
- Show compatible roommate suggestions (same gender, similar age)
- Highlight incomplete rooms (not at capacity)
- Warn about odd numbers needing single rooms

**Database Entities:**
- `rooms` table (linked to trip)
- `room_assignments` junction table (student ↔ room)

---

### 1.5 Basic Reporting
**Purpose:** Export essential trip information

**Features:**
- Generate trip roster PDF:
  - Student list with emergency contacts
  - Bus assignments
  - Room assignments
  - Medical/dietary notes
- Print-friendly format for drivers and chaperones

---

### 1.6 Cancellation Handling (Basic)
**Purpose:** Handle student cancellations gracefully

**Features:**
- Remove student from trip
- Automatically remove from bus/room assignments
- Show summary of what was affected:
  - "John was removed from Bus 2 (now 23/50 capacity)"
  - "Room 5 now has 1 vacant bed"
- Simple reassignment suggestions (manual for MVP)

---

## Phase 2 - Enhanced Features

### 2.1 Seating Arrangements (Dining Tables)
**Purpose:** Organize students at meal tables

**Features:**
- Configure table capacities
- Assign students to tables
- Multiple seatings if needed
- Account for dietary restrictions (group by meal type)
- Visual table layout

---

### 2.2 Chaperone/Staff Management
**Purpose:** Manage adult supervision

**Features:**
- Add chaperones to trip
- Assign chaperones to buses
- Assign chaperone rooms
- Track student:adult ratios
- Display chaperone contact info

**Database Entities:**
- `chaperones` table
- Assignments to buses/rooms

---

### 2.3 Permission Slip Tracking
**Purpose:** Track which students have submitted required forms

**Features:**
- Mark permission slip as received
- Show which students are missing forms
- Filter/sort by form status
- Send reminders (basic)

---

### 2.4 Auto-Rebalancing on Cancellations
**Purpose:** Intelligently reorganize after student cancels

**Features:**
- Detect if buses can be consolidated
- Suggest new bus arrangement
- Suggest roommate reassignments
- Preview all changes before applying
- One-click accept/reject suggestions

**Smart Logic:**
- Minimize disruption (keep as many existing assignments as possible)
- Maintain gender separation in rooms
- Balance bus loads evenly

---

### 2.5 Student Profiles (Reusable)
**Purpose:** Save student info across multiple trips

**Features:**
- Create student profile in organization
- Reuse info when adding to new trips
- Update profile once, applies to all trips
- Batch add students from saved profiles

---

### 2.6 Batch Import
**Purpose:** Import student lists from spreadsheets

**Features:**
- CSV upload
- Map columns to fields
- Validation and error reporting
- Preview before import

---

## Phase 3 - Advanced Features

### 3.1 Parent Portal
**Purpose:** Allow parents to view trip info and submit forms

**Features:**
- View trip details and itinerary
- Submit permission slips digitally
- Update emergency contact info
- View their child's assignments (bus, room, table)
- Receive trip updates

**Authentication:**
- Parent accounts via Clerk
- Link to student records securely

---

### 3.2 Payment Tracking
**Purpose:** Track who has paid trip fees

**Features:**
- Set trip cost
- Mark payments as received
- Show outstanding balances
- Payment reminders
- Payment history

---

### 3.3 Communication Tools
**Purpose:** Send updates to parents and staff

**Features:**
- Email templates
- Bulk email to all parents on a trip
- Trip update notifications
- Reminder scheduling (auto-send before deadlines)

**Integration:**
- Email service (SendGrid, Resend, or similar)

---

### 3.4 Document Storage
**Purpose:** Attach files to trips and students

**Features:**
- Upload permission slips
- Upload medical forms
- Attach itineraries
- Store emergency procedures
- Per-student document folders

**Storage:**
- Cloud storage (Vercel Blob, S3, or similar)

---

### 3.5 During-Trip Features
**Purpose:** Tools to use while at camp

**Features:**
- Attendance check-ins at activities
- Incident reporting (injuries, behavioral issues)
- Mobile-optimized interface
- Offline mode (basic caching)
- Quick access to emergency contacts

---

### 3.6 Advanced Reporting
**Purpose:** Detailed exports and analytics

**Features:**
- Medical summary report (allergies, medications)
- Dietary restrictions summary for caterers
- Emergency contact sheets
- Cost breakdown reports
- Attendance history
- Custom report builder

---

### 3.7 Trip Templates
**Purpose:** Reuse configurations for annual camps

**Features:**
- Save trip as template
- Create new trip from template
- Include default bus/room configurations
- Template library per organization

---

### 3.8 Waitlist Management
**Purpose:** Handle trips that reach capacity

**Features:**
- Automatic waitlist when trip is full
- Waitlist order (first-come-first-serve or manual)
- Auto-promote from waitlist when spot opens
- Waitlist notifications

---

## Phase 4 - Future Considerations

### 4.1 Mobile App
- Native iOS/Android apps
- Better offline support
- Push notifications

### 4.2 Integration with School Systems
- Import student data from school databases
- SSO with school accounts
- Sync with school calendars

### 4.3 Multi-Trip Planning
- Calendar view of all trips
- Resource sharing across trips
- Shared chaperone pools

### 4.4 Analytics Dashboard
- Trip history
- Utilization metrics (bus capacity trends)
- Cost analysis over time

---

## Critical UX Flows

### Flow 1: Creating a Trip (Happy Path)
1. Teacher clicks "New Trip"
2. Fills in basic info (name, dates, capacity)
3. Trip created, redirected to trip dashboard
4. Add students (one by one or batch import)
5. Plan buses → Auto-calculate needed, assign students
6. Plan rooms → Create rooms, assign roommates
7. Generate and print rosters
8. Trip is ready!

### Flow 2: Handling a Cancellation
1. Teacher finds student on roster
2. Clicks "Remove from trip"
3. System shows impact preview:
   - "Bus 2 will have 1 free seat"
   - "Room 5 needs a new roommate for Sarah"
4. Suggests auto-rebalance (Phase 2) or manual fix
5. Teacher confirms
6. Student removed, assignments updated
7. Updated roster available

### Flow 3: Day of Trip - Bus Departure
1. Teacher opens trip on mobile
2. Views Bus 1 roster
3. Checks off students as they board
4. All students checked? Bus ready to depart
5. Moves to Bus 2, repeats

---

## Non-Functional Requirements

### Security
- All student data encrypted at rest and in transit
- COPPA compliance for children's data
- GDPR compliance for data deletion requests
- Row-level security (organizationId filtering on all queries)
- Audit logs for sensitive operations

### Performance
- Page load < 2 seconds
- CSV import handles 500+ students
- Real-time updates for multi-user scenarios (Phase 3+)

### Accessibility
- WCAG 2.1 AA compliance
- Keyboard navigation
- Screen reader compatible
- High contrast mode support

### Mobile
- Responsive design (works on tablets/phones)
- Touch-friendly interfaces
- Works on iOS Safari and Android Chrome

---

## Success Metrics (Future)

- Time to create a trip: < 30 minutes
- Cancellation handling: < 2 minutes
- User satisfaction: > 4.5/5 stars
- Reduction in manual errors compared to spreadsheets

---

*Last Updated: 2026-01-04*
