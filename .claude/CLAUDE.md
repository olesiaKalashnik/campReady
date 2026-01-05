# CampReady Project Guidelines

## Project Overview

**Project Name:** CampReady (working title)

**Primary Goal:** Learning modern web technologies (2026 stack)

**Secondary Goal:** Build a usable product for school staff to plan and organize kids' summer camp trips efficiently

**Target Users:** Teachers, camp coordinators, and school administrators responsible for organizing summer camps

**Current Stage:** Planning and design phase

## Documentation

This project has comprehensive planning documentation that Claude should reference:

- **[/docs/FEATURES.md](../docs/FEATURES.md)** - Complete feature roadmap (MVP through Phase 4)
  - Core features: Trips, Students, Buses, Rooms
  - Enhanced features: Auto-rebalancing, Chaperones, Batch import
  - Advanced features: Parent portal, Payments, Communications
  - Critical UX flows and success metrics

- **[/docs/OBSERVABILITY.md](../docs/OBSERVABILITY.md)** - Monitoring and logging strategy
  - Technology stack: Sentry (errors), Axiom (logs), Vercel Analytics
  - Privacy-first logging (no PII)
  - Implementation guide with code examples
  - Alert configuration and cost estimates

- **[/docs/PROJECT_STRUCTURE.md](../docs/PROJECT_STRUCTURE.md)** - Project organization guide
  - Directory structure (App Router, components, lib, etc.)
  - Route groups, Server Actions vs API routes
  - Type safety patterns, validation with Zod
  - Import aliases and naming conventions

- **[/docs/DATA_MODEL.md](../docs/DATA_MODEL.md)** - Database schema design
  - Entity relationships (Organization → Trips → Students/Buses/Rooms)
  - 6 core tables for MVP with Drizzle schema definitions
  - Multi-tenancy patterns and security considerations
  - Common queries, validation, and migration strategy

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

## Observability Stack

- **Error Tracking:** Sentry (free tier)
- **Logging:** Axiom (free tier)
- **Analytics:** Vercel Analytics (included)
- **Database Monitoring:** Neon Dashboard (included)
- **Total Cost:** $0/month for MVP

See [/docs/OBSERVABILITY.md](../docs/OBSERVABILITY.md) for implementation details.

## Open Questions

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
