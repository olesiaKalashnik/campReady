# CampReady Project Guidelines

## Project Overview

**Project Name:** CampReady (working title)

**Primary Goal:** Learning modern web technologies (2026 stack)

**Secondary Goal:** Build a usable product for school staff to plan and organize kids' summer camp trips efficiently

**Target Users:** Teachers, camp coordinators, and school administrators responsible for organizing summer camps

**Current Stage:** Planning and design phase

## Core Features (Initial Brainstorming)

- **Bus Planning:** Calculate and arrange bus transportation needs
- **Seating Arrangements:** Organize students at dining tables
- **Lodging Management:** Handle roommate assignments and room allocations
- **Student Management:** Track student information, special needs, dietary restrictions

## Technology Stack (Recommended - 2026)

### Frontend
- **Framework:** Next.js 15 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS + shadcn/ui
- **Why:** Modern, full-stack capable, excellent developer experience

### Backend
- **Database:** PostgreSQL (via Neon or Supabase)
- **ORM:** Drizzle ORM
- **Authentication:** Clerk
- **Why:** Relational data fits the domain perfectly, modern tooling

### Authentication Strategy
- **Provider:** Clerk
- **Multi-tenancy:** Organization-based (each school is an organization)
- **OAuth:** Google and Microsoft (teachers use work accounts)
- **Rationale:**
  - Security & compliance handled professionally (SOC 2, GDPR, COPPA)
  - Built-in organizations perfect for multi-school support
  - Minimal risk of security errors in solo development
  - Handles kids' data with appropriate safeguards
  - Free tier up to 10,000 MAU, then $25/month

### Deployment
- **Platform:** Vercel
- **Why:** Zero-config for Next.js, free tier, preview deployments

## Development Preferences

### Workflow
- **Branching Strategy:** main + feature branches (solo developer)
- **Current Branch:** feature/planning-and-design
- **Approach:** Plan first, then implement

### Coding Style
- No rushing into implementation
- Avoid over-engineering
- Keep solutions simple and focused
- TypeScript for type safety
- Document decisions and rationale

## Growth Expectations

- **Initial Users:** Small number (school staff)
- **Potential:** Room for growth if successful
- **Scalability:** Build with modern practices but don't over-optimize prematurely

## Open Questions

- Exact feature priority and MVP scope
- Data model details
- UI/UX requirements
- Offline capabilities needed?

## Project Philosophy

- **Learning First:** This is primarily a learning project to master modern 2026 technologies
- **Quality Output:** While learning is the goal, the end result should be a genuinely useful product
- **Modern Best Practices:** Use this as an opportunity to learn current industry standards and patterns
- **Simple Deployment:** Keep hosting simple and cost-effective (free tier initially)
- **User-Focused:** Build something that non-technical school staff can actually use reliably

---

*Last Updated: 2026-01-04*
