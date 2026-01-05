# CampReady - Observability & Logging Strategy

## Overview

This document outlines the observability, monitoring, and logging strategy for CampReady. The approach is designed to provide production-grade insights while remaining cost-effective and learning-focused.

---

## Philosophy

**Key Principles:**
- **Plan from the start** - Observability is not an afterthought
- **Privacy-first** - Never log sensitive student data (PII)
- **Actionable alerts** - Only alert on things that require action
- **Learn by doing** - Use industry-standard tools to build good habits
- **Start free, scale smart** - Free tiers for MVP, upgrade as needed

---

## Technology Stack

### **Error Tracking: Sentry**

**Purpose:** Catch and diagnose application errors in production

**Features:**
- Automatic error catching in Next.js
- Stack traces with source maps (see TypeScript, not compiled JS)
- User context (what they were doing when error occurred)
- Session replay (watch user actions leading to error)
- Performance monitoring (slow API routes, database queries)
- Release tracking (know which deployment broke)
- Alerts (Slack, email when errors spike)

**Why Sentry:**
- Industry standard (used by most modern web apps)
- Excellent Next.js integration
- Best-in-class error grouping and deduplication
- Shows full context around errors
- Free tier is generous

**Cost:**
- **Free tier:** 5,000 errors/month, 10,000 performance transactions/month
- **Growth tier:** $26/month for 50,000 errors/month
- **Start with:** Free tier

**Installation:**
```bash
npx @sentry/wizard@latest -i nextjs
```

---

### **Logging: Axiom**

**Purpose:** Structured logging for debugging and analytics

**Features:**
- Structured JSON logging
- Fast queries (SQL-like syntax)
- Live tail (watch logs in real-time)
- Integrates with Next.js middleware
- Dashboard and visualizations
- Retention: 30 days on free tier

**Why Axiom:**
- Built for serverless/edge (perfect for Vercel)
- Generous free tier
- Great developer experience
- Fast query performance
- Modern, clean UI

**Cost:**
- **Free tier:** 500MB/month, 30-day retention
- **Pro tier:** $25/month for 50GB/month
- **Start with:** Free tier

**Installation:**
```bash
npm install next-axiom
```

---

### **Analytics: Vercel Analytics**

**Purpose:** Page views, user behavior, performance metrics

**Features:**
- Web Analytics (page views, visitors)
- Web Vitals (Core Web Vitals monitoring)
- Audience insights (geography, devices)
- Real User Monitoring (RUM)
- Zero configuration (built into Vercel)

**Why Vercel Analytics:**
- Included with Vercel deployment
- Zero setup required
- Privacy-friendly (GDPR compliant)
- Lightweight (no performance impact)

**Cost:**
- **Hobby tier:** Free (basic analytics)
- **Pro tier:** Included in Vercel Pro ($20/month)
- **Start with:** Free tier

---

### **Database Monitoring: Neon Dashboard**

**Purpose:** PostgreSQL query performance and connection metrics

**Features:**
- Query performance insights
- Connection pooling metrics
- Storage usage
- Built into Neon database

**Why Neon:**
- Included with database
- No extra configuration
- Serverless-optimized

**Cost:**
- Included in all Neon tiers (free to start)

---

## What to Log

### **Application Events**

**User Actions:**
```typescript
log.info('user.login', { userId, organizationId, method: 'google' });
log.info('user.logout', { userId, sessionDuration });
```

**Trip Management:**
```typescript
log.info('trip.created', { tripId, organizationId, userId, studentCount: 0 });
log.info('trip.updated', { tripId, changes: ['name', 'dates'] });
log.info('trip.deleted', { tripId, organizationId, userId });
```

**Student Operations:**
```typescript
log.info('student.added', { tripId, studentId, organizationId });
log.info('student.removed', { tripId, studentId, reason: 'cancellation' });
log.info('student.updated', { studentId, fields: ['dietaryRestrictions'] });
```

**Bus/Room Assignments:**
```typescript
log.info('bus.assigned', { tripId, busId, studentId });
log.info('room.assigned', { tripId, roomId, studentIds: [1, 2, 3] });
log.warn('bus.capacity.exceeded', { busId, capacity: 50, assigned: 52 });
```

**Rebalancing Events:**
```typescript
log.info('rebalance.triggered', { tripId, reason: 'student_cancellation' });
log.info('rebalance.completed', { tripId, busesAffected: 2, studentsReassigned: 15 });
```

---

### **Performance Metrics**

**Database Queries:**
```typescript
log.info('db.query.slow', {
  query: 'SELECT trips WHERE org_id = ?',
  duration: 1500,
  threshold: 1000
});
```

**API Response Times:**
```typescript
log.info('api.response', {
  route: '/api/trips',
  method: 'POST',
  duration: 250,
  status: 200
});
```

---

### **Security Events**

**Authentication:**
```typescript
log.warn('auth.failed', { organizationId, userId, reason: 'invalid_token' });
log.error('auth.unauthorized', { userId, resource: 'trip', resourceId });
```

**Data Access:**
```typescript
log.warn('access.denied', {
  userId,
  organizationId,
  attemptedOrg: 'different_org',
  resource: 'students'
});
```

**Bulk Operations:**
```typescript
log.info('bulk.import', {
  organizationId,
  userId,
  recordCount: 150,
  source: 'csv'
});
```

---

### **Errors**

**Application Errors:**
```typescript
log.error('trip.create.failed', error, {
  organizationId,
  userId,
  attemptedData: sanitize(data)
});
```

**External Service Failures:**
```typescript
log.error('email.send.failed', error, {
  recipient: 'parent@school.com',
  template: 'trip_reminder'
});
```

---

## Privacy & Compliance

### **What NOT to Log**

**Never log these fields:**
```typescript
// ❌ NEVER LOG
{
  studentName: 'John Doe',           // PII
  parentEmail: 'parent@email.com',   // PII
  phoneNumber: '555-1234',           // PII
  medicalInfo: 'Peanut allergy',     // Sensitive health data
  address: '123 Main St',            // PII
  socialSecurity: '...',             // Sensitive ID
  ipAddress: '192.168.1.1',          // Can be PII under GDPR
}
```

**Always log IDs instead:**
```typescript
// ✅ SAFE TO LOG
{
  studentId: 123,
  parentId: 456,
  organizationId: 'org_abc',
  userId: 'user_xyz',
  tripId: 789
}
```

### **Data Sanitization**

Create a helper to strip sensitive data:

```typescript
// lib/logging.ts
const SENSITIVE_FIELDS = [
  'name', 'email', 'phone', 'address',
  'medicalInfo', 'dietaryRestrictions',
  'emergencyContact', 'parentName'
];

export function sanitize(data: any): any {
  const sanitized = { ...data };
  SENSITIVE_FIELDS.forEach(field => {
    if (field in sanitized) {
      sanitized[field] = '[REDACTED]';
    }
  });
  return sanitized;
}
```

### **Sentry Configuration**

```typescript
// sentry.client.config.ts
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,

  // Don't send PII to Sentry
  beforeSend(event) {
    // Remove user email
    if (event.user) {
      delete event.user.email;
      delete event.user.ip_address;
    }

    // Remove sensitive breadcrumbs
    if (event.breadcrumbs) {
      event.breadcrumbs = event.breadcrumbs.filter(
        crumb => !crumb.message?.includes('password')
      );
    }

    return event;
  },

  // Sample performance events (don't capture everything)
  tracesSampleRate: 0.1, // 10% of transactions

  // Environment
  environment: process.env.NODE_ENV,
});
```

---

## Implementation Guide

### **1. Install Dependencies**

```bash
# Error tracking
npx @sentry/wizard@latest -i nextjs

# Logging
npm install next-axiom

# Analytics (included with Vercel)
```

---

### **2. Configure Axiom**

**Add to middleware:**
```typescript
// middleware.ts
import { Logger } from 'next-axiom';

export async function middleware(request: NextRequest) {
  const logger = new Logger();
  logger.middleware(request);
  await logger.flush();

  return NextResponse.next();
}
```

**Environment variables:**
```env
# .env.local
NEXT_PUBLIC_AXIOM_DATASET=campready
AXIOM_TOKEN=your_token_here
```

---

### **3. Create Logging Helper**

```typescript
// lib/logger.ts
import { Logger } from 'next-axiom';

export type LogLevel = 'info' | 'warn' | 'error' | 'debug';

export class AppLogger {
  private logger: Logger;
  private context: string;

  constructor(context: string) {
    this.logger = new Logger();
    this.context = context;
  }

  info(message: string, meta?: object) {
    this.logger.info(`[${this.context}] ${message}`, meta);
  }

  warn(message: string, meta?: object) {
    this.logger.warn(`[${this.context}] ${message}`, meta);
  }

  error(message: string, error?: Error, meta?: object) {
    this.logger.error(`[${this.context}] ${message}`, {
      error: error?.message,
      stack: error?.stack,
      ...meta
    });
  }

  debug(message: string, meta?: object) {
    if (process.env.NODE_ENV === 'development') {
      this.logger.debug(`[${this.context}] ${message}`, meta);
    }
  }

  async flush() {
    await this.logger.flush();
  }
}

// Factory function
export function createLogger(context: string): AppLogger {
  return new AppLogger(context);
}
```

---

### **4. Use in API Routes**

```typescript
// app/api/trips/route.ts
import { createLogger } from '@/lib/logger';
import * as Sentry from '@sentry/nextjs';
import { auth } from '@clerk/nextjs/server';

export async function POST(req: Request) {
  const log = createLogger('api.trips.create');

  try {
    const { userId, orgId } = await auth();

    if (!orgId) {
      log.warn('Missing organization', { userId });
      return Response.json({ error: 'No organization' }, { status: 403 });
    }

    const body = await req.json();
    log.info('Creating trip', { userId, orgId });

    const trip = await db.insert(trips).values({
      ...body,
      organizationId: orgId,
    }).returning();

    log.info('Trip created successfully', {
      tripId: trip[0].id,
      orgId
    });

    return Response.json(trip[0]);

  } catch (error) {
    log.error('Failed to create trip', error as Error, { userId });
    Sentry.captureException(error);

    return Response.json(
      { error: 'Failed to create trip' },
      { status: 500 }
    );
  } finally {
    await log.flush();
  }
}
```

---

### **5. Use in Server Actions**

```typescript
// app/actions/trips.ts
'use server';

import { createLogger } from '@/lib/logger';
import * as Sentry from '@sentry/nextjs';

export async function createTrip(data: CreateTripInput) {
  const log = createLogger('actions.trips.create');

  try {
    log.info('Action called', { tripName: data.name });

    // Your logic here
    const trip = await db.insert(trips).values(data);

    log.info('Trip created', { tripId: trip.id });
    return { success: true, trip };

  } catch (error) {
    log.error('Action failed', error as Error);
    Sentry.captureException(error);
    return { success: false, error: 'Failed to create trip' };
  } finally {
    await log.flush();
  }
}
```

---

### **6. Use in Client Components**

```typescript
// components/TripForm.tsx
'use client';

import * as Sentry from '@sentry/nextjs';

export function TripForm() {
  const handleSubmit = async (data) => {
    try {
      const result = await createTrip(data);
      if (!result.success) throw new Error(result.error);
    } catch (error) {
      // Capture client-side errors
      Sentry.captureException(error);
      console.error('Failed to create trip', error);
    }
  };

  return <form onSubmit={handleSubmit}>...</form>;
}
```

---

## Alerts & Notifications

### **Sentry Alerts**

Configure in Sentry dashboard:

**Critical Alerts (Immediate Notification):**
- Error rate > 10 errors/minute
- New error type appears
- Database connection failures
- Authentication service down

**Warning Alerts (Daily Digest):**
- Slow API routes (>3 seconds)
- High memory usage
- Deprecated API usage

**Delivery:**
- Slack channel: #campready-alerts
- Email: developer email

---

### **Axiom Monitors**

Create monitors in Axiom:

**Security Monitor:**
```sql
['level'] == 'error'
AND ['message'] contains 'unauthorized'
```
Alert if > 5 in 5 minutes

**Performance Monitor:**
```sql
['api.duration'] > 2000
```
Alert if > 10 slow requests in 1 hour

---

## Dashboard & Queries

### **Useful Axiom Queries**

**Top Errors:**
```sql
['level'] == 'error'
| summarize count() by ['message']
| order by count_desc
| limit 10
```

**Slow API Routes:**
```sql
['api.duration'] > 1000
| project ['timestamp'], ['api.route'], ['api.duration']
| order by ['api.duration'] desc
```

**Authentication Failures:**
```sql
['message'] contains 'auth'
AND ['level'] == 'error'
| project ['timestamp'], ['userId'], ['organizationId']
```

**Most Active Organizations:**
```sql
['organizationId'] != ''
| summarize count() by ['organizationId']
| order by count_desc
```

---

## Cost Estimates

### **MVP Phase (0-100 users)**

| Service | Tier | Cost |
|---------|------|------|
| Sentry | Free | $0 |
| Axiom | Free | $0 |
| Vercel Analytics | Free | $0 |
| Neon Monitoring | Free | $0 |
| **Total** | | **$0/month** |

### **Growth Phase (100-1,000 users)**

| Service | Tier | Cost |
|---------|------|------|
| Sentry | Growth | $26/month |
| Axiom | Pro | $25/month |
| Vercel Analytics | Pro | Included in Vercel Pro |
| Neon Monitoring | Included | $0 |
| **Total** | | **~$51/month** |

### **Scale Phase (1,000+ users)**

Reevaluate based on actual usage patterns.

---

## Best Practices

### **Do:**
✅ Log IDs, not names or emails
✅ Include context (userId, orgId, tripId)
✅ Use structured logging (JSON format)
✅ Set up alerts for critical errors
✅ Review logs weekly during development
✅ Use log levels appropriately (info, warn, error)
✅ Flush logs in finally blocks

### **Don't:**
❌ Log passwords or tokens
❌ Log full request/response bodies (may contain PII)
❌ Over-log in hot paths (hurts performance)
❌ Log in tight loops
❌ Ignore Sentry alerts
❌ Use console.log in production (use proper logger)
❌ Log sensitive student/parent data

---

## Testing Observability

### **Local Development**

**Test Sentry locally:**
```typescript
// Trigger a test error
throw new Error('Test error for Sentry');
```

**Test Axiom locally:**
```typescript
const log = createLogger('test');
log.info('Test log message', { foo: 'bar' });
await log.flush();
```

Check dashboards to verify events are received.

---

### **Production Checklist**

Before deploying to production:

- [ ] Sentry configured with correct DSN
- [ ] Sentry source maps uploaded
- [ ] Axiom token set in environment variables
- [ ] PII scrubbing tested
- [ ] Alerts configured in Sentry
- [ ] Slack/email notifications working
- [ ] Axiom monitors created
- [ ] Vercel Analytics enabled
- [ ] Test error sent and received
- [ ] Test log sent and queryable

---

## Learning Resources

**Sentry:**
- Official Docs: https://docs.sentry.io/platforms/javascript/guides/nextjs/
- Best Practices: https://docs.sentry.io/product/best-practices/

**Axiom:**
- Official Docs: https://axiom.co/docs
- Next.js Integration: https://axiom.co/docs/send-data/nextjs

**Vercel Analytics:**
- Official Docs: https://vercel.com/docs/analytics

---

## Future Enhancements

**Phase 2:**
- Custom Sentry dashboards
- Axiom alerts via webhook
- Performance budgets (alert if page > 3s)

**Phase 3:**
- APM (Application Performance Monitoring) deep dive
- User session analysis
- Funnel tracking (registration → payment flow)

**Phase 4:**
- OpenTelemetry integration (if scaling significantly)
- Custom metrics dashboards
- Distributed tracing

---

*Last Updated: 2026-01-04*
