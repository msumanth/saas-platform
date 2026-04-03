# Features Research

**Domain:** .NET SaaS Boilerplate / Starter Kit
**Researched:** 2026-04-02
**Confidence note:** WebSearch and WebFetch were unavailable. All competitor comparisons are based on training knowledge (cutoff August 2025), which covers Bullet Train, Jumpstart Pro, SaaS Pegasus, and apptension's SaaS Boilerplate in detail. Findings marked LOW confidence where recency matters.

---

## Table Stakes

Features that users of a SaaS boilerplate expect to exist. Missing any of these will cause rejection or immediate post-fork work before the product is usable.

| Feature | Why Expected | Complexity | In Spec? | Notes |
|---------|--------------|------------|----------|-------|
| Email/password auth with JWT | Every SaaS needs auth | Low | YES (Keycloak) | OIDC covers this |
| Password reset flow | Basic security requirement | Low | YES | Keycloak + email template |
| Multi-tenancy | Core SaaS requirement | High | YES | Shared-DB + discriminator |
| Role-based access control | Auth without authorization is useless | Medium | YES | 4 roles |
| Stripe subscriptions | Monetization foundation | High | YES | Full lifecycle |
| Stripe webhook handling | Required for reliable billing | Medium | YES | Signature verification included |
| Stripe Customer Portal | Users expect self-service billing management | Low | YES | Session endpoint present |
| Transactional email | Welcome, reset, payment-failed are non-negotiable | Medium | YES | 6 templates |
| User profile management | Users expect to update their name/avatar | Low | YES | User Service |
| Environment-based config | Secrets in env vars, not committed | Low | YES | .env.example |
| Docker-based local dev | Developer experience baseline | Medium | YES | Docker Compose stack |
| OpenAPI/Swagger | Required for developer ergonomics | Low | YES | Per-service |
| Structured error responses | RFC 7807 or similar | Low | YES | GlobalExceptionHandler |
| Health check endpoints | Required for any production deployment | Low | YES | Aspire ServiceDefaults |
| CORS configuration | Required for browser SPA frontends | Low | YES | ALLOWED_ORIGINS env var |
| HTTPS/security headers | HSTS, CSP, X-Frame-Options | Low | YES | Security middleware |
| CI pipeline | Baseline for any maintained codebase | Medium | YES | GitHub Actions |
| README with quickstart | Required for any boilerplate to be usable | Low | YES | Specified |

**Assessment:** The spec covers all table stakes. No gaps here.

---

## Differentiators

Features that go beyond what most boilerplates offer and create competitive advantage for this template.

| Feature | Value Proposition | Complexity | In Spec? | Notes |
|---------|-------------------|------------|----------|-------|
| .NET Aspire dev orchestration | Near-zero setup friction; unified OTEL dashboard in dev | High | YES | Most .NET boilerplates don't have this yet |
| Full OTEL + Prometheus + Grafana + Jaeger stack | Production-ready observability out of the box | High | YES | Almost no boilerplate ships this pre-wired |
| MassTransit event bus with dead-letter queues | Reliable async messaging with retry; most boilerplates use direct HTTP | High | YES | Significant operational advantage |
| Keycloak with realm export | Self-hostable identity; SSO stubs; no vendor lock-in to Auth0/Cognito | High | YES | Unusual — most ship Auth0 integration |
| HaveIBeenPwned k-anonymity check | Proactive password security; rare in boilerplates | Low | YES | High signal-to-effort ratio |
| Audit logging middleware | GDPR/SOC2 readiness; most boilerplates skip this | Medium | YES | Fire-and-forget, low overhead |
| Tenant lifecycle state machine | Trial/Active/Suspended/Cancelled with event transitions | Medium | YES | Usually left as TODO in other boilerplates |
| Cursor-based pagination | Production-correct pagination; most use offset-only | Low | YES | Prevents deep pagination performance issues |
| Service-to-service JWT (HS256) | Secure internal calls without exposing Keycloak to all services | Low | YES | Often forgotten in microservices boilerplates |
| Admin BFF with cross-tenant visibility | Operators need real-time MRR and suspension controls | Medium | YES | Rare in boilerplates |
| MinIO avatar uploads with presigned URLs | Self-hosted S3-compatible; no AWS dependency | Low | YES | Others typically hardcode S3 |
| YARP API Gateway (native .NET) | Single entry point with tenant-header injection; avoids Nginx config complexity | Medium | YES | Most .NET boilerplates skip the gateway layer entirely |
| Docker Compose self-hosted VPS deployment | Targets indie hackers and small teams avoiding K8s | Medium | YES | Strong niche match |
| Tenant isolation integration tests | Proves the discriminator column isolation actually works | Medium | YES | Critical; most boilerplates skip this |
| Zero-downtime rolling deploy pipeline | Production deployment quality from day one | Medium | YES | Most boilerplates stop at "push to server" |

**Assessment:** This spec has unusually strong differentiators. The observability stack and Aspire integration alone put it ahead of virtually every existing .NET boilerplate. The MassTransit + dead-letter queue approach is production-grade in a way competitors rarely achieve.

---

## Anti-Features

Features deliberately excluded — each exclusion is a correct decision worth documenting.

| Anti-Feature | Why Excluded | Rationale Quality |
|--------------|--------------|-------------------|
| Per-tenant database isolation | Out of scope per spec | STRONG — adds migration complexity that 95% of SaaS products never need at launch |
| Kubernetes / Helm charts | Out of scope | STRONG — most SaaS boilerplate users are pre-K8s scale; Docker Compose covers the target audience |
| GraphQL API | Out of scope | STRONG — doubles API surface, REST + BFF pattern covers the use cases |
| Mobile apps | Out of scope | STRONG — out of web-first scope |
| Cloud-managed services (RDS, SQS, etc.) | Out of scope | STRONG — docker-hosted services maintain dev/prod parity without cloud vendor dependency |
| Multi-region / HA clustering | Out of scope | STRONG — single VPS is the correct starting point; premature optimization otherwise |
| Custom JWT issuer | Replaced by Keycloak | STRONG — maintaining a token issuer is a security liability; Keycloak is battle-tested |

**No disagreements with any exclusion.** The tradeoffs are well-reasoned.

---

## Missing from Spec

Gaps identified by comparing against Bullet Train (Ruby), Jumpstart Pro (Rails), SaaS Pegasus (Django/React), apptension SaaS Boilerplate (Node/React), and common .NET SaaS patterns. Confidence is MEDIUM (training knowledge, not verified against current competitor feature pages).

### High Priority Gaps

| Feature | Found In | Why It Matters | Effort to Add |
|---------|----------|----------------|---------------|
| Team invitation flow (email invite → accept → join tenant) | Bullet Train, Jumpstart Pro, SaaS Pegasus | Users can't add teammates without this; it's the #1 post-install addition | Medium |
| Invitation token expiry + resend | All major boilerplates | Invites that never expire are a security issue; resend is expected UX | Low |
| Plan feature gating / feature flags (entitlements) | SaaS Pegasus, Bullet Train | "Show upgrade prompt when feature is locked" — without this, billing has no UX teeth | Medium |
| Grace period / dunning handling (failed payment → retry window → suspension) | Stripe-native boilerplates | Without a grace period, one failed payment immediately locks out a paying customer | Medium |
| Subscription upgrade/downgrade with proration | All billing-focused boilerplates | Plan changes need proration logic; Stripe supports it but it must be wired | Medium |
| Trial end → conversion prompt (in-app) | Jumpstart Pro, SaaS Pegasus | Trial ending email is in spec, but in-app prompt/CTA is not | Low |
| Tenant onboarding wizard / setup checklist | Bullet Train | Guides new tenants through initial config; dramatically reduces first-week churn | Medium |

### Medium Priority Gaps

| Feature | Found In | Why It Matters | Effort to Add |
|---------|----------|----------------|---------------|
| User impersonation (super-admin acts as any tenant user) | Bullet Train, Jumpstart Pro | Critical for support workflows; without it admins have no way to debug user issues | Medium |
| Webhook delivery system (outbound, tenant-configurable) | Bullet Train, some others | Tenants increasingly expect to receive webhooks for their own integrations | High |
| API key management (per-tenant machine-to-machine tokens) | SaaS Pegasus, Bullet Train | Needed when tenants integrate their own systems | Medium |
| Two-factor authentication (TOTP) | All major boilerplates | Keycloak supports TOTP; just needs frontend flow and enforcement policy | Low (Keycloak already supports it) |
| Social login completion (Google/Microsoft beyond stubs) | All major boilerplates | The IdP stubs are in spec but wiring frontend flows is not explicitly called out | Low |
| Billing seat limits / per-seat enforcement | Jumpstart Pro, SaaS Pegasus | Starter/Growth/Enterprise plans need seat count enforcement, not just feature gating | Medium |
| GDPR data export (user data download) | EU-focused boilerplates | Legal requirement in EU; increasingly expected globally | Medium |
| GDPR account deletion (right to erasure) | EU-focused boilerplates | Soft-delete is present implicitly but full erasure pipeline is not specified | Medium |

### Lower Priority Gaps

| Feature | Found In | Why It Matters | Effort to Add |
|---------|----------|----------------|---------------|
| Notification preferences (email opt-out per category) | Most mature boilerplates | GDPR/CAN-SPAM compliance requires unsubscribe; users expect granular control | Medium |
| In-app notifications / notification bell | Bullet Train, some others | Nice UX; not required for v1 | High |
| Changelog / announcement system | Some boilerplates | Low value for a boilerplate template | High |
| Activity feed per tenant | Some boilerplates | Audit log exists; surfacing it to tenant-admins is a separate concern | Low |
| IP allowlisting per tenant | Enterprise-focused boilerplates | Only relevant for enterprise tier | Medium |

---

## Common Pain Points

Features that look simple in a boilerplate but cause significant pain in production. These are the items where "it works in the demo" masks real complexity.

### Critical Pain Points

**1. Token Refresh Handling (Frontend)**
Most boilerplates wire the happy path (inject token in Axios) but not the edge cases. The spec mentions "401 retry" in the Axios client, but the following must be explicit:
- Single-flight refresh (two concurrent 401s must not trigger two refresh calls, causing a race that logs the user out)
- Queue of pending requests while refresh is in flight
- What happens when the refresh token itself is expired (silent vs. forced logout)
- Keycloak's `min-validity` / `updateToken()` call from `@react-keycloak/web` has subtle timing bugs with React strict mode
Confidence: HIGH (personal knowledge of this class of bug in Keycloak + React combinations)

**2. Tenant Isolation Verification**
The spec includes integration tests for this, which is correct. The pain is that EF global query filters are bypassed by:
- Raw SQL queries
- `context.Database.ExecuteSqlRaw()`
- Any DbContext instance not going through the `ITenantContext` pipeline (background jobs, seeding, admin endpoints using `IgnoreQueryFilters()`)
The `[AdminBypass]` guard is a good pattern but needs airtight code review practices around it.

**3. Stripe Subscription Edge Cases**
The spec covers the main webhook events, but the following are commonly underimplemented:
- `customer.subscription.updated` with `status: past_due` vs `status: unpaid` — different retry semantics
- Plan changes mid-cycle with proration vs. immediate effect — user expectation mismatches
- Coupon/discount codes applied at checkout — need `discount` object handling in subscription entity
- Subscription cancellation at period end (cancel_at_period_end: true) vs. immediate — most boilerplates handle only immediate
- Stripe test clock usage in integration tests (without this, billing integration tests only cover the happy path)
Confidence: HIGH (well-documented Stripe pain point in every billing integration)

**4. Tenant Provisioning Race Conditions**
The registration flow triggers `UserCreatedEvent` + optionally `TenantProvisionedEvent` via MassTransit. The sequence matters:
- If the tenant is provisioned asynchronously, the user's first request after registration may arrive before tenant provisioning completes
- The frontend needs a "pending" state or the gateway needs to wait for tenant readiness
- MassTransit's eventual consistency model is correct but the UX contract must be defined: does register() return before or after the tenant exists?

**5. Keycloak Realm Export Drift**
The realm export JSON is committed to the repo. Over time, manual changes to the Keycloak admin UI cause drift between the committed export and the running instance. This is a common operational problem:
- New developers import the stale export and get different behavior than production
- Need a documented process for re-exporting and committing
- The realm README mentions export instructions, which is good, but this needs to be a CI check or at minimum a very prominent warning

**6. Multi-Tenancy and Background Jobs**
Background jobs (via MassTransit consumers) run without a request context, so `ITenantContext` / `HttpTenantContext` has no value. Any consumer that touches tenant-scoped data must explicitly set the tenant context before querying. This is easy to get wrong silently — the query succeeds but returns all tenants' data.

**7. Email Deliverability**
The email service supports SendGrid + SMTP. What's commonly missing:
- SPF/DKIM/DMARC setup guidance in documentation (emails send but land in spam)
- From-address per tenant (some SaaS products send "from" the tenant's domain)
- Bounce/complaint handling webhook from SendGrid
- Unsubscribe header and list-unsubscribe for transactional emails (RFC 8058)

### Moderate Pain Points

**8. Pagination Consistency**
The spec includes both cursor-based and page-based pagination. Mixing strategies across endpoints creates inconsistent client code. A clear rule for which to use where (cursor for feeds/lists, offset for admin grids with jump-to-page) should be documented.

**9. Presigned URL Expiry for Avatars**
MinIO presigned URLs have an expiry. If the frontend caches them in Zustand or localStorage past expiry, image loads silently break. Need either short-lived URLs regenerated on each profile fetch, or public-read bucket policy for avatars (different security model).

**10. Audit Log Volume**
Fire-and-forget audit logging on all mutating requests will generate significant volume. Without a retention policy or archival strategy (e.g., PostgreSQL partitioning or shipping to Elasticsearch), the audit table becomes a performance liability within months on a busy system. The spec mentions Elasticsearch in the infrastructure stack — the connection between audit logs and Elasticsearch is not explicit.

**11. CORS and the API Gateway**
CORS must be handled at the gateway level, not in individual downstream services. If individual services also set CORS headers, preflight responses can double-set headers and break browsers. The spec's CORS setup appears to be gateway-level which is correct, but downstream services must have CORS disabled.

---

## Quick Wins

Low-effort features worth adding to v1 that have high impact on perceived completeness.

| Feature | Effort | Value | Notes |
|---------|--------|-------|-------|
| 2FA enforcement toggle per tenant | Low | High | Keycloak supports TOTP natively; wire a `require_2fa` tenant setting that triggers Keycloak's required action |
| Trial days remaining banner (frontend) | Low | High | Add `trial_ends_at` to the BFF /me response; show countdown in navbar — dramatically improves trial conversion |
| User last-seen timestamp | Low | Medium | Add `last_seen_at` to User entity, updated on each authenticated request via middleware — useful for churn analysis |
| `/health/ready` vs `/health/live` separation | Low | High | Kubernetes-readiness pattern; even on Docker Compose, having separate liveness/readiness probes is correct hygiene |
| Structured log correlation IDs | Low | High | `X-Correlation-Id` is in the gateway spec; ensure it flows through all MassTransit messages as well (header propagation) |
| Robots.txt and security.txt | Very Low | Medium | `security.txt` (RFC 9116) signals security maturity; `robots.txt` prevents search indexing of app pages |
| Rate limiting on auth endpoints specifically | Low | High | The gateway has rate limiting policies; auth endpoints (login, register, forgot-password) should have the strictest policy — explicit callout in config |
| Tenant slug / subdomain field | Low | High | Even if not routing by subdomain in v1, storing a `slug` field on Tenant now prevents a migration later when white-label routing is added |
| Plan display names and feature list in DB | Low | High | The 3 seeded plans (Starter/Growth/Enterprise) need a `features: string[]` column for the plan comparison UI to render without hardcoding |
| `X-Request-Start` timing header | Very Low | Low | Useful for APM but minor; skip if not in existing OTEL scope |
| Swagger authentication pre-fill | Low | Medium | Configure Swagger UI to accept a Bearer token so developers can test authenticated endpoints without copy-pasting headers manually |

---

## Complexity Notes

Features in the spec that are harder than their surface area suggests. These should be flagged for deeper implementation research during their respective phases.

### Keycloak Realm Management at Scale
**Surface area:** Import a realm JSON on startup.
**Hidden complexity:** Realm exports include client secrets in plain text. Rotating secrets, adding new IdP stubs, and managing group-per-tenant (if using Keycloak groups to track tenant membership) all require tooling that doesn't exist in most templates. The `tenant_id` custom claim must be set at registration time via a Keycloak event listener or admin API call — this is a non-trivial Keycloak extension point.

### MassTransit + Outbox Pattern
**Surface area:** Publish events from domain handlers.
**Hidden complexity:** Without the transactional outbox pattern, publishing an event and committing a DB transaction are two separate operations. If the service crashes between them, events are lost or the DB write succeeds without the event firing. MassTransit has an Entity Framework outbox (MassTransit.EntityFrameworkCore) — whether the spec uses it is not clear. For a boilerplate that claims production-readiness, outbox should be explicit.

### Stripe + MassTransit Event Chain
**Surface area:** Stripe webhook → publish domain event → consumer updates DB.
**Hidden complexity:** The webhook endpoint must respond 200 within Stripe's timeout (30s). If the MassTransit publish or downstream processing is slow, Stripe retries the webhook, causing duplicate events. Idempotency keys on all webhook handlers are required. The spec doesn't explicitly mention idempotency handling.

### EF Core TenantDbContext with Multiple DbContexts
**Surface area:** Global query filter on `TenantId`.
**Hidden complexity:** If multiple services share the same `TenantDbContext` base class but have different entities, EF migrations must be scoped per service. Running migrations across multiple services in a deployment pipeline (the deploy workflow does run migrations) requires ordering guarantees and rollback strategies that are rarely spelled out in boilerplates.

### YARP + Downstream Health Checks
**Surface area:** Route requests through YARP to downstream services.
**Hidden complexity:** YARP's passive health detection (marking a cluster unhealthy after failures) combined with active health probes can cause requests to be dropped during service restarts if the health check grace period is not tuned. In a single-VPS rolling deploy, this window is small but real.

### .NET Aspire + Docker Compose Duality
**Surface area:** Use Aspire for dev, Docker Compose for prod.
**Hidden complexity:** Service discovery and connection string injection differ between the two environments. Environment variable naming conventions (Aspire uses its own format; Docker Compose uses explicit env vars) can diverge silently. A developer making a change tested only under Aspire may break the Docker Compose stack. The `.env.example` and service configuration must maintain two mental models simultaneously.

### React + Keycloak PKCE Silent Refresh
**Surface area:** `@react-keycloak/web` handles token refresh automatically.
**Hidden complexity:** Silent refresh (via hidden iframe) requires a `silent-check-sso.html` file served on the same origin. PKCE with refresh tokens (Keycloak's default since v18) behaves differently from the old implicit flow. React 18 Strict Mode double-invocation of `useEffect` causes the Keycloak `init()` call to fire twice, which can produce duplicate initialization errors. The single-flight refresh mutex mentioned in pain points applies here.

---

## Competitor Comparison

MEDIUM confidence — based on training knowledge as of mid-2025, not live feature page scrapes.

### Bullet Train (Ruby on Rails)
**What it includes that this spec doesn't:**
- Team invitations with role assignment at invite time
- Outbound webhooks (tenant-configurable)
- User impersonation from super-admin
- Onboarding wizard / setup checklist framework
- "Super Scaffolding" CLI for code generation — this is its primary differentiator

**What this spec has that Bullet Train doesn't:**
- Full observability stack (OTEL/Prometheus/Grafana/Jaeger)
- Event-driven messaging (MassTransit/RabbitMQ)
- Self-hosted identity (Keycloak vs Devise)
- Native .NET typing and compile-time safety

### Jumpstart Pro (Ruby on Rails)
**What it includes that this spec doesn't:**
- Multiple payment provider support (Stripe + Braintree + Paddle)
- Native iOS/Android notifications (out of scope for this project, correctly)
- Announcement/notification system
- Per-user notification preferences

**What this spec has that Jumpstart Pro doesn't:**
- Same observability, messaging, and identity advantages as above

### SaaS Pegasus (Django + React or HTMX)
**What it includes that this spec doesn't:**
- Per-feature entitlement enforcement tied to plan (not just plan name)
- API key management for tenants
- Celery-based async task infrastructure with monitoring
- Social auth completion flows (not just stubs)
- GDPR data export endpoint

**What this spec has that SaaS Pegasus doesn't:**
- Type-safe API contracts (Refit + typed clients)
- YARP gateway with tenant-header injection
- Aspire-based dev orchestration
- Superior observability stack

### apptension SaaS Boilerplate (Node/React)
**What it includes that this spec doesn't:**
- GraphQL API (out of scope for this project, correctly)
- AWS Cognito integration (cloud-managed, correctly excluded)

**What this spec has that apptension doesn't:**
- .NET type safety and enterprise patterns
- Self-hosted-first philosophy
- Superior observability

### General Pattern: What ALL Competitors Include That This Spec Is Missing
1. **Team invitation flow** — universally present; the gap in this spec is the biggest one
2. **User impersonation** — present in Bullet Train and Jumpstart Pro; critical for support
3. **2FA toggle** — all include it; Keycloak makes it nearly free here
4. **GDPR data export + erasure** — increasingly table stakes for EU market

---

## Sources

All findings based on training knowledge (cutoff August 2025). Web research tools were unavailable during this session.

- Bullet Train (bullettrain.co) — feature set known from training data; MEDIUM confidence
- Jumpstart Pro (jumpstartrails.com) — feature set known from training data; MEDIUM confidence
- SaaS Pegasus (saaspegasus.com) — feature set known from training data; MEDIUM confidence
- apptension SaaS Boilerplate — feature set known from training data; LOW confidence (less coverage in training data)
- Stripe webhook best practices — HIGH confidence (official docs well-represented in training)
- Keycloak PKCE + React patterns — HIGH confidence (well-documented community patterns)
- MassTransit outbox pattern — HIGH confidence (official MassTransit docs)
- EF Core global query filter behavior — HIGH confidence (official EF Core docs)
