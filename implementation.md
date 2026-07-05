# FreelanceOps: Product Requirements + Technical Design Document

**Owner:** Akash Bhowmick
**Purpose:** Build spec for Claude Code. This document is the source of truth for architecture, data design, and build sequence. Follow the milestones in order. Each milestone has acceptance criteria that must pass before moving on.

---

## 1. Product Summary

FreelanceOps is a freelance operations platform that combines a client command center with automated website monitoring. Every client onboarded to the platform automatically gets their production site monitored for uptime, SSL expiry, and performance.

**Admin (Akash) can:**

- Manage clients, projects, invoices, and deliverable files from one dashboard
- Get alerted immediately when a client site goes down, SSL is expiring, or an invoice is overdue
- Generate PDF client agreements from a template
- Accept deposit and invoice payments via Stripe

**Clients can:**

- Log into a portal scoped to only their own data
- View project status and download deliverables
- View and pay invoices
- See a live health dashboard for their own website (uptime history, SSL status, performance scores)

**Business rationale:** The health dashboard justifies a monthly retainer. It answers "what am I paying for" every time a client logs in.

---

## 2. Goals and Non-Goals

### Goals

- Fully AWS-native, event-driven architecture (this is a learning project as much as a product)
- All infrastructure defined in AWS CDK v2 (TypeScript). Zero console-clicked resources except the initial CDK bootstrap and SES email verification.
- Stay within AWS free tier where possible. Hard budget guardrail from day one.
- Production-quality patterns: DLQs, retries, idempotency, least-privilege IAM, alarms.

### Non-Goals (v1)

- Multi-tenancy beyond one admin (this is single-operator software)
- Mobile app
- Team members / sub-contractor roles
- Custom domains per client portal
- Recurring subscription billing logic (Stripe invoices are created manually per project; recurring retainers can be v2)

---

## 3. Users and Roles

| Role   | Cognito Group | Capabilities                                                                                |
| ------ | ------------- | ------------------------------------------------------------------------------------------- |
| Admin  | `admin`       | Full CRUD on all clients, projects, invoices, sites, files. Receives operational alerts.    |
| Client | `client`      | Read-only on own projects, sites, health data. Read + pay own invoices. Download own files. |

Every client user record in Cognito carries a custom attribute `custom:clientId` linking the login to a client entity in DynamoDB. All client-facing API handlers must enforce that the authenticated user's `clientId` matches the requested resource. Never trust a clientId from the request body or path alone.

---

## 4. High-Level Architecture

```
                          ┌─────────────────────────────────────────────┐
                          │                  Frontend                    │
                          │      Next.js (Amplify Hosting)               │
                          └───────────────┬─────────────────────────────┘
                                          │ JWT (Cognito)
                                          ▼
┌──────────────┐          ┌─────────────────────────────┐
│   Cognito     │◄────────┤  API Gateway (HTTP API v2)   │
│  User Pool    │  auth   │  + JWT Authorizer            │
└──────────────┘          └──────────┬──────────────────┘
                                     │
                          ┌──────────▼──────────┐        ┌──────────────┐
                          │   API Lambdas        │◄──────►│  DynamoDB     │
                          │  (per-resource)      │        │ single table  │
                          └──────────┬──────────┘        └──────▲───────┘
                                     │ presigned URLs            │
                          ┌──────────▼──────────┐               │
                          │        S3            │               │
                          │  files + agreements  │               │
                          └─────────────────────┘               │
                                                                 │
  ┌──────────────┐   rate(5 min)  ┌────────────┐   ┌───────────┴────────┐
  │ EventBridge   ├───────────────►│ Scheduler  ├──►│  SQS check queue    │
  │ rules         │                │ Lambda     │   │  (+ DLQ)            │
  └──────┬───────┘                └────────────┘   └─────────┬──────────┘
         │ daily                                              ▼
         │                 ┌──────────────┐        ┌────────────────────┐
         └────────────────►│ Lighthouse    │        │  Checker Lambda     │
                           │ Lambda (image)│        │  HTTP/SSL checks    │
                           └──────┬───────┘        └─────────┬──────────┘
                                  │ scores                    │ results + state
                                  └──────────┬────────────────┘
                                             ▼
                                   ┌──────────────────┐     ┌─────────────┐
                                   │  DynamoDB         │────►│ SNS alerts   │
                                   │  (check history)  │     │ → SES email  │
                                   └──────────────────┘     └─────────────┘

  ┌────────┐   webhook   ┌──────────────┐   ┌──────────────────────┐
  │ Stripe  ├────────────►│ API Gateway  ├──►│ Webhook Lambda        │
  └────────┘             └──────────────┘   │ (sig verify, idempot.)│
                                            └──────────────────────┘
```

### AWS Service Map

| Concern               | Service                      | Notes                                                                                                   |
| --------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------- |
| Auth                  | Cognito User Pool            | Groups: admin, client. Custom attribute custom:clientId. Hosted UI not used; frontend uses SDK auth.    |
| API                   | API Gateway HTTP API (v2)    | JWT authorizer against Cognito. Cheaper and simpler than REST API.                                      |
| Compute               | Lambda (Node 20, TypeScript) | Bundled with NodejsFunction (esbuild). One handler file per resource.                                   |
| PDF generation        | Lambda (Python 3.12)         | ReportLab, ported from existing agreement generation scripts.                                           |
| Performance audits    | Lambda container image       | Chromium + Lighthouse. 2048 MB memory, 120 s timeout.                                                   |
| Database              | DynamoDB single table        | On-demand billing. TTL on check history items.                                                          |
| Files                 | S3 (one bucket, prefixed)    | Private. All access via presigned URLs. Lifecycle rule to IA after 90 days.                             |
| Scheduling            | EventBridge rules            | rate(5 minutes) for checks, cron daily for Lighthouse and invoice reminders.                            |
| Queueing              | SQS + DLQ                    | Fan-out of site checks. maxReceiveCount 3, then DLQ. Alarm on DLQ depth.                                |
| Alerts (admin)        | SNS → email subscription     | Site down/recovered, SSL expiring, DLQ non-empty, Lambda error spikes.                                  |
| Email (client-facing) | SES                          | Invoice reminders, quote-ready style notifications. Sandbox mode initially; verify recipient addresses. |
| Payments              | Stripe                       | Checkout Sessions for invoices. Webhook with signature verification.                                    |
| Frontend hosting      | Amplify Hosting              | Connected to GitHub repo, auto-deploys on push.                                                         |
| IaC                   | CDK v2 (TypeScript)          | All stacks in one CDK app.                                                                              |
| Cost guardrail        | AWS Budgets                  | $10/month budget with email alert at 50/80/100%. Created in Milestone 0.                                |

---

## 5. Repository Structure

Monorepo with npm workspaces.

```
freelance-ops/
├── package.json                 # workspaces: infra, services/*, web
├── tsconfig.base.json
├── README.md                    # architecture diagram + setup guide (written in M7)
├── infra/                       # CDK app
│   ├── bin/
│   │   └── app.ts               # instantiates all stacks, env config
│   ├── lib/
│   │   ├── data-stack.ts        # DynamoDB table, S3 bucket
│   │   ├── auth-stack.ts        # Cognito pool, groups, app client
│   │   ├── api-stack.ts         # HTTP API, authorizer, API Lambdas, routes
│   │   ├── monitoring-stack.ts  # EventBridge, SQS+DLQ, scheduler/checker/alerter Lambdas, SNS
│   │   ├── lighthouse-stack.ts  # container image Lambda + daily rule
│   │   ├── billing-stack.ts     # Stripe webhook Lambda + route, reminder cron
│   │   └── ops-stack.ts         # budget, CloudWatch alarms, dashboards
│   ├── test/                    # CDK assertion tests
│   └── cdk.json
├── services/
│   ├── shared/                  # workspace package: db client, entity types, response helpers, auth helpers
│   │   └── src/
│   │       ├── db.ts            # DynamoDB DocumentClient wrapper + key builders
│   │       ├── entities.ts      # TypeScript types for all entities
│   │       ├── auth.ts          # extract claims, assertAdmin, assertOwnClient
│   │       └── http.ts          # JSON response helpers, error handling middleware
│   ├── api/
│   │   └── src/
│   │       ├── clients.ts       # CRUD handlers
│   │       ├── projects.ts
│   │       ├── invoices.ts
│   │       ├── sites.ts
│   │       ├── files.ts         # presign upload/download
│   │       └── me.ts            # client-portal reads (own data)
│   ├── monitoring/
│   │   └── src/
│   │       ├── scheduler.ts     # query active sites → enqueue SQS messages
│   │       ├── checker.ts       # perform HTTP + SSL check, write result, detect state change
│   │       └── alerter.ts       # (optional split) format + publish SNS alerts
│   ├── billing/
│   │   └── src/
│   │       ├── stripe-webhook.ts
│   │       └── invoice-reminders.ts   # daily cron
│   ├── lighthouse/
│   │   ├── Dockerfile
│   │   └── src/handler.ts
│   └── pdf/
│       ├── requirements.txt     # reportlab
│       └── handler.py           # agreement generation
└── web/                         # Next.js 14+ app router
    ├── app/
    │   ├── (admin)/dashboard/...
    │   ├── (client)/portal/...
    │   └── login/
    └── lib/
        ├── api.ts               # typed fetch wrapper attaching Cognito JWT
        └── auth.ts
```

Conventions:

- All Lambdas use a shared error-handling wrapper that logs structured JSON and returns consistent error shapes.
- Environment variables injected via CDK, never hardcoded. Stripe secret and webhook secret stored in SSM Parameter Store (SecureString) and read at cold start.
- Stack naming: `FreelanceOps-<StackName>` with a `stage` context variable (default `dev`).

---

## 6. DynamoDB Design (Single Table)

Table: `FreelanceOps`. On-demand capacity. TTL attribute: `expiresAt`.

### Key Schema

| Entity            | PK                  | SK                    | Notes                                                                                                 |
| ----------------- | ------------------- | --------------------- | ----------------------------------------------------------------------------------------------------- |
| Client            | `CLIENT#<clientId>` | `METADATA`            | name, company, email, phone, status, createdAt                                                        |
| Project           | `CLIENT#<clientId>` | `PROJECT#<projectId>` | name, status (proposal/active/review/delivered/closed), description, startDate                        |
| Invoice           | `CLIENT#<clientId>` | `INVOICE#<invoiceId>` | amountCents, status (draft/sent/paid/overdue), dueDate, stripeCheckoutUrl, projectId                  |
| Site config       | `CLIENT#<clientId>` | `SITE#<siteId>`       | url, active, checkIntervalMin, lastStatus (UP/DOWN), consecutiveFailures, sslExpiresAt, lastCheckedAt |
| File              | `CLIENT#<clientId>` | `FILE#<fileId>`       | s3Key, fileName, sizeBytes, projectId, uploadedAt                                                     |
| Check result      | `SITE#<siteId>`     | `CHECK#<iso8601>`     | statusCode, latencyMs, up (bool), sslDaysRemaining, expiresAt (TTL, 30 days)                          |
| Lighthouse result | `SITE#<siteId>`     | `LH#<yyyy-mm-dd>`     | performance, accessibility, bestPractices, seo (0-100 each)                                           |
| Stripe event      | `STRIPE#<eventId>`  | `METADATA`            | processedAt. Written with conditional put for idempotency. expiresAt TTL 90 days.                     |

### GSI1 (admin list queries)

| Entity      | GSI1PK             | GSI1SK                               |
| ----------- | ------------------ | ------------------------------------ |
| Client      | `ENTITY#CLIENT`    | `<clientName>`                       |
| Site config | `ENTITY#SITE`      | `ACTIVE#<siteId>` (only when active) |
| Invoice     | `INVOICE#<status>` | `<dueDate>`                          |

### Access Patterns Covered

1. Get everything for a client (portal load): Query PK = `CLIENT#<id>` — returns metadata, projects, invoices, sites, files in one query.
2. List all clients (admin): Query GSI1PK = `ENTITY#CLIENT`.
3. List all active sites (scheduler): Query GSI1PK = `ENTITY#SITE`, SK begins_with `ACTIVE#`.
4. Get check history for a site: Query PK = `SITE#<id>`, SK begins_with `CHECK#`, ScanIndexForward false, Limit 100.
5. List unpaid/overdue invoices (reminder cron): Query GSI1PK = `INVOICE#sent` where GSI1SK < today.
6. Stripe idempotency: conditional PutItem on `STRIPE#<eventId>`, fail silently if exists.

---

## 7. API Design

HTTP API with two route groups. All routes require JWT except the Stripe webhook.

### Admin routes (require `admin` group, enforced in handler via claims)

```
POST   /clients                    create client (also creates Cognito user + sends invite email via Cognito)
GET    /clients                    list clients
GET    /clients/{clientId}         client detail (full item collection)
PATCH  /clients/{clientId}
POST   /clients/{clientId}/projects
PATCH  /clients/{clientId}/projects/{projectId}
POST   /clients/{clientId}/invoices          creates Stripe Checkout Session, stores URL
POST   /clients/{clientId}/sites             registers site for monitoring
PATCH  /clients/{clientId}/sites/{siteId}    toggle active, edit URL
GET    /sites/{siteId}/checks                check history (admin or owning client)
POST   /files/presign-upload                 returns presigned PUT URL, writes FILE item on confirm
POST   /agreements                           invokes PDF Lambda, stores to S3, returns presigned GET
```

### Client portal routes (scoped to caller's `custom:clientId`)

```
GET    /me                         own client record + projects + invoices + sites
GET    /me/sites/{siteId}/checks   own site health history
GET    /me/sites/{siteId}/lighthouse
POST   /me/files/presign-download
```

### Unauthenticated

```
POST   /webhooks/stripe            signature-verified via raw body
```

Handler rules:

- Validate all input with Zod (Ben's existing pattern). Reject unknown fields.
- Admin check: `cognito:groups` claim contains `admin`.
- Client scoping: compare `custom:clientId` claim to path/resource. 403 on mismatch, and log the attempt.

---

## 8. Monitoring Pipeline (Detailed)

**Scheduler (every 5 minutes):** EventBridge rule → scheduler Lambda → Query GSI1 for active sites → send one SQS message per site `{ siteId, clientId, url }`. Use SendMessageBatch in groups of 10.

**Checker (SQS consumer, batch size 5, partial batch failure reporting enabled):**

1. HTTPS GET the URL with a 10 s timeout. Record `statusCode`, `latencyMs`. `up = status 200-399 and latency < 10 s`.
2. On the same connection (or a raw TLS socket to host:443), read the peer certificate `valid_to` and compute `sslDaysRemaining`.
3. Write CHECK item with 30-day TTL.
4. Read the SITE item. State transition logic:
   - If check failed: increment `consecutiveFailures`. If it hits 2 AND `lastStatus` is UP, set `lastStatus = DOWN` and publish a **SITE DOWN** alert to SNS.
   - If check succeeded: if `lastStatus` is DOWN, set UP and publish **SITE RECOVERED**. Reset `consecutiveFailures` to 0.
   - Update `sslExpiresAt`, `lastCheckedAt`.
5. SSL alert: if `sslDaysRemaining` <= 14 and no SSL alert sent in the last 7 days (track `lastSslAlertAt` on SITE item), publish **SSL EXPIRING**.
6. Any thrown error lets SQS retry; after 3 receives the message lands in the DLQ.

**Alerting:** SNS topic `FreelanceOps-Alerts` with Akash's email subscribed. Alert messages include site URL, client name, timestamp, and last 3 check results. CloudWatch alarm on DLQ `ApproximateNumberOfMessagesVisible > 0` also publishes here.

**Lighthouse (daily, 6am ET):** EventBridge cron → for each active site, invoke the container Lambda (async, one invocation per site). Runs Lighthouse against the URL in headless Chromium, writes the four category scores as an LH item. If performance score drops more than 20 points versus the previous run, publish a **PERFORMANCE DEGRADED** alert.

---

## 9. Billing Flow (Stripe)

1. Admin creates invoice → handler creates a Stripe Checkout Session (mode: payment, amount from invoice) → stores `stripeCheckoutUrl` and `stripeSessionId` on the INVOICE item, status `sent`.
2. Client sees invoice in portal with a Pay button linking to the Checkout URL.
3. Stripe fires `checkout.session.completed` → webhook Lambda:
   - Verify signature with the webhook secret (raw body required; configure the route accordingly).
   - Idempotency: conditional put of `STRIPE#<eventId>`. If it already exists, return 200 and stop.
   - Look up invoice by `stripeSessionId` (store a GSI mapping or put sessionId into the event metadata at creation time; prefer metadata: set `metadata.clientId` and `metadata.invoiceId` on the Checkout Session so the webhook can address the item directly).
   - Set invoice status `paid`, `paidAt`.
4. Daily reminder cron: query `INVOICE#sent` with dueDate past → SES email to client (max one reminder per 3 days per invoice, track `lastReminderAt`).

Use Stripe test mode for the entire build. Going live is a config change.

---

## 10. Auth Flows

- **Admin bootstrap:** one-time script (or CDK custom resource) creates the admin user and adds to `admin` group.
- **Client onboarding:** `POST /clients` creates the DynamoDB client entity, then `AdminCreateUser` in Cognito with `custom:clientId` set, which sends a temporary-password invite email. First login forces password change (Cognito default flow). This mirrors the invite flow Ben built for the Glass Quote System, so keep the UX consistent: invite email → set password → land in portal.
- **Frontend:** use `amazon-cognito-identity-js` or Amplify Auth library. Store tokens in memory, refresh via refresh token. Attach ID token as Bearer to API calls.

---

## 11. Frontend Requirements (Next.js)

Keep v1 lean. Two route groups behind auth:

**Admin dashboard:**

- Clients table with health status dots (green/red per site) and unpaid invoice badges
- Client detail page: projects, invoices (create + mark status), sites (add/toggle), files (upload via presigned URL), generate agreement button
- Global alerts feed (recent SNS-worthy events read from check history)

**Client portal:**

- Overview: active projects with status, open invoices with Pay buttons
- Site health page: uptime last 24h/7d (computed from CHECK items), latency sparkline, SSL days remaining, Lighthouse score trend
- Files: download list

Charts: use Recharts. Styling: Tailwind. No component library needed for v1 beyond what's quick.

---

## 12. Milestones and Acceptance Criteria

Build in this order. Do not skip ahead.

### M0: Scaffold + Guardrails

- Monorepo with workspaces, CDK app boots with an empty stack, `cdk synth` passes
- AWS Budgets: $10/month with email alerts (in ops-stack, deployed first)
- GitHub repo, .gitignore, README stub
- ✅ Accept: `cdk deploy FreelanceOps-Ops` creates the budget; alert email confirmed received on subscription

### M1: Data + Auth

- DataStack: table with GSI1 + TTL, S3 bucket (private, CORS for presigned PUT)
- AuthStack: user pool, groups, app client, custom:clientId attribute
- Bootstrap script for admin user
- ✅ Accept: admin can authenticate via a small script and receive a JWT containing the admin group claim

### M2: Watchdog Core

- MonitoringStack: EventBridge rate rule, SQS + DLQ, scheduler + checker Lambdas, SNS topic + email subscription
- Manually seed one SITE item pointing at Akash's portfolio site and one at the Oliveri app
- ✅ Accept: CHECK items appear every 5 min; killing a test site (or pointing at a known-dead URL) produces a DOWN alert email within ~10 min and a RECOVERED email after; DLQ alarm fires when checker is forced to error

### M3: API Layer

- ApiStack: HTTP API, JWT authorizer, all admin routes + /me routes
- Shared package: db helpers, zod schemas, auth guards
- ✅ Accept: full client lifecycle via curl/Postman: create client (Cognito invite received), add project, add site (starts getting checked automatically), presigned upload + download round-trip works; client JWT cannot read another client's data (403)

### M4: Frontend

- Next.js app on Amplify, login, admin dashboard, client portal with health page
- ✅ Accept: end-to-end demo: onboard a client in the UI, client logs in from invite email, sees their project and a live-updating health dashboard

### M5: Billing

- Stripe Checkout invoice creation, webhook with signature verification + idempotency, reminder cron
- ✅ Accept: test-mode payment flips invoice to paid exactly once even when the webhook is replayed; overdue test invoice triggers a reminder email

### M6: Lighthouse + Agreements

- Container Lambda running Lighthouse daily, scores rendered in portal
- Python PDF Lambda generating an agreement from client + project data, stored in S3
- ✅ Accept: LH items appear daily with plausible scores; agreement endpoint returns a presigned URL to a valid PDF

### M7: Hardening + Docs

- CloudWatch alarms: Lambda error rate, API 5xx, DLQ depth
- CDK assertion tests for critical resources (table TTL, bucket privacy, DLQ wiring)
- README with architecture diagram, setup instructions, cost notes
- ✅ Accept: `npm test` green; README is sufficient for a stranger to deploy

---

## 13. Security Requirements

- Every Lambda gets a scoped IAM role: table access limited to needed actions, S3 access limited to needed prefixes
- S3 bucket: block all public access, presigned URLs expire in 15 minutes
- Stripe secrets in SSM SecureString, never in env files committed to git
- Webhook route bypasses JWT but must fail closed on signature mismatch
- Client-scoped routes must derive clientId from the token claim, never from client input
- Log auth failures and cross-client access attempts

## 14. Cost Guardrails

- On-demand DynamoDB, no provisioned capacity
- No VPC, no NAT Gateway, no RDS anywhere in this project
- Lighthouse Lambda is the priciest component; at ~5 sites x 1 run/day it is pennies
- SES sandbox is fine for v1 (verify your own + test recipient addresses)
- Expected steady-state cost: under $2/month. Budget alarm at $10 is the tripwire.

## 15. Future (v2 candidates, do not build now)

- Recurring retainer billing via Stripe subscriptions
- Broken-link crawler as an additional daily check
- Client-facing status page (public, per-site)
- Weekly digest email to clients summarizing uptime + scores (retention feature)
- Multi-region checks for latency comparison
