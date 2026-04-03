# Architecture Research

**Project:** SaaS.Platform (.NET 10 Microservices Boilerplate)
**Researched:** 2026-04-02
**Overall Confidence:** HIGH — all technologies are stable, well-documented, and patterns are established

---

## Service Decomposition Analysis

### Verdict: Appropriately Granular for a Boilerplate

The 6-service decomposition (Gateway, Auth, Tenant, User, Billing, Email + Admin BFF) hits the right level for a boilerplate. Here is the reasoning:

**Why it is NOT over-engineered:**
- Each service owns a distinct bounded context with no meaningful overlap: identity (Keycloak-backed), tenancy (lifecycle/settings), user data (people within a tenant), billing (Stripe lifecycle), notifications (async fire-and-forget), and admin aggregation.
- Services have different scaling profiles: Billing needs Stripe webhook reliability; Email is pure async worker; Admin is read-heavy and BFF-shaped; Auth is high-frequency low-latency.
- The decomposition is a teaching artifact as much as a runtime artifact. A boilerplate that collapses everything into 2-3 services loses its value as an architectural reference.

**Why it is NOT under-engineered:**
- Auth + User are correctly separated (see Component Boundaries section for the full analysis).
- Tenant Service is rightly its own service rather than embedded in Auth — tenant lifecycle management (suspend, plan changes) is orthogonal to authentication and needs its own event-publishing capability.
- Email as a Worker Service (no HTTP surface) is correct and intentional — it is the right .NET primitive for a pure consumer.

**One honest caveat:** For a solo developer or small team that wants to fork and ship, 6 services is a non-trivial operational surface. The boilerplate should clearly document a "start with Aspire, collapse later if needed" narrative. But the decomposition itself is sound.

---

## Component Boundaries

### Auth Service vs User Service: Keep Them Separate

This is the most commonly questioned boundary. The answer here is: keep them separate, and the project spec has it right.

**Auth Service responsibility:** Everything that requires the Keycloak Admin API — creating Keycloak users, assigning realm roles, managing groups, issuing tokens, handling password flows. It is an adapter/anti-corruption layer over Keycloak.

**User Service responsibility:** Everything in your domain model that Keycloak does not own — preferences, avatars, tenant-scoped roles, profile metadata, pagination queries. Keycloak is not a queryable user database; it is an identity provider. You do not want to run `GET /admin/realms/saas/users?briefRepresentation=false&max=50` against Keycloak every time you render a user list page.

**The coupling risk to watch:** Auth Service publishes `UserCreatedEvent` after Keycloak user creation. User Service consumes it and creates the local user record. This means there is a brief window where Keycloak has the user but the User Service does not. This is acceptable in an eventual-consistency model but must be documented. The User Service record is the queryable projection; Keycloak is the authoritative identity store.

**Tenant Service boundary:** Correctly isolated. The `Tenant` aggregate is explicitly NOT tenant-scoped (it owns the definition of tenants, not data within one). This is a clean design. The boundary risk is that Tenant Service and User Service both need to know about tenant existence — solve this via the `TenantProvisionedEvent` flow rather than sync HTTP.

**Admin Service as BFF:** The decision to give Admin no domain database (except audit logs) is correct. A BFF that duplicates data creates sync debt immediately. Polly-wrapped Refit calls with circuit breaking is the right pattern. The Admin Service should be built to degrade gracefully when a downstream service is slow — show stale/partial data rather than fail entirely.

**Billing Service boundary:** Correctly isolated. Stripe webhooks must land in the Billing Service only. Do not route Stripe webhooks through the API Gateway's general authentication flow — the `Stripe-Signature` header verification is Billing Service's responsibility and must happen before any JWT validation logic touches the request. YARP routing should send `/billing/webhooks/stripe` directly to Billing Service bypassing JWT middleware.

### Boundary Matrix

| Service | Owns | Does NOT Own | Communicates Via |
|---------|------|--------------|-----------------|
| API Gateway | Request routing, JWT validation, rate limiting, header injection | No domain data | Sync: proxied HTTP |
| Auth Service | Keycloak user/group/role lifecycle | User profile data, tenant data | Publishes: `UserCreatedEvent`, `TenantProvisionedEvent` |
| Tenant Service | Tenant aggregate, settings, plan/status | User data, billing data | Consumes: `TenantProvisioned`, `SubscriptionCreated`, `SubscriptionCancelled` |
| User Service | Domain user record, preferences, avatars | Identity credentials | Consumes: `UserCreated`, `UserDeleted` |
| Billing Service | Stripe subscriptions, invoices, plans | User profiles, tenant settings | Publishes: `SubscriptionCreated`, `SubscriptionCancelled`, `PaymentFailed` |
| Email Service | Email delivery, template rendering | No persistent domain data | Consumes: `EmailRequestedEvent` |
| Admin Service | Audit log only | Tenant/User/Billing domain data | Sync: Refit to downstream services |

---

## Data Flow (Key User Journeys)

### Journey 1: User Registration + Tenant Provisioning

```
Browser → YARP (rate limit: strict policy)
  → Auth Service POST /register
    1. FluentValidation + HaveIBeenPwned check
    2. Keycloak Admin API: create user, assign "tenant-admin" realm role
    3. Keycloak Admin API: create group "{tenantId}", add user to group
    4. Publish UserCreatedEvent {userId, email, tenantId}
    5. Publish TenantProvisionedEvent {tenantId, plan: "starter", ...}
    6. Return 201 with userId

  [Async, parallel consumers]:
  User Service ← UserCreatedEvent
    → INSERT User record (tenantId, keycloakId, email)

  Tenant Service ← TenantProvisionedEvent
    → INSERT Tenant record (tenantId, name, status: Active, plan: Starter)
    → INSERT TenantSettings (defaults)

  Email Service ← UserCreatedEvent (Auth Service also publishes EmailRequestedEvent)
    → Render welcome.liquid
    → SendGrid/SMTP delivery
```

**Ordering note:** The Auth Service response (step 6) returns before the async consumers complete. The frontend should be designed to handle the brief window where the user exists in Keycloak but `/users/me` in User Service returns 404. A short retry on the frontend or a compensating 202 response pattern handles this.

### Journey 2: User Login

```
Browser → Keycloak directly (PKCE flow — does NOT go through YARP)
  → Keycloak: validate credentials, issue JWT with tenant_id claim
  → Browser: store access + refresh tokens

Browser → YARP (authenticated request)
  → YARP: validate JWT signature against Keycloak JWKS endpoint
  → YARP: extract tenant_id claim → inject X-Tenant-Id header
  → YARP: inject X-User-Id header
  → YARP: route to downstream service
```

**Critical design point:** Keycloak token endpoint must be reachable directly from the browser — it should NOT be proxied through YARP for the PKCE authorization code exchange. YARP only handles post-authentication API calls. This is a common misconfiguration: developers try to proxy `/auth/*` through YARP, which breaks PKCE because Keycloak needs to set cookies and manage redirect URIs.

### Journey 3: Subscription Creation

```
Browser → YARP → Billing Service POST /subscriptions
  1. Create Stripe Customer (if not exists)
  2. Create Stripe Subscription with plan priceId
  3. INSERT Subscription record (status: incomplete, stripeSubscriptionId)
  4. Return clientSecret for frontend Stripe Elements

[Stripe webhook → Billing Service POST /webhooks/stripe]
  5. Verify Stripe-Signature (MUST bypass YARP JWT auth)
  6. Handle subscription.updated event
  7. UPDATE Subscription.Status = Active
  8. Publish SubscriptionCreatedEvent {tenantId, plan, validUntil}

[Async consumers]:
Tenant Service ← SubscriptionCreatedEvent
  → UPDATE Tenant.PlanType, Tenant.PlanValidUntil
```

**Anti-pattern warning:** Never trust Stripe webhook data without verifying the signature. Never update subscription status based solely on the frontend callback — always wait for the webhook. The Stripe webhook is the single source of truth for subscription state.

### Journey 4: User Invite

```
Tenant Admin Browser → YARP → User Service POST /users/invite
  (requires tenant-admin role, enforced at gateway + service level)
  1. Validate invite request
  2. INSERT InviteToken record (email, tenantId, expiresAt, token)
  3. Publish EmailRequestedEvent {template: "invite", to: email, data: {inviteUrl, tenantName}}
  4. Return 202

Email Service ← EmailRequestedEvent
  → Render invite.liquid
  → Deliver email

Invitee clicks link → Browser → Auth Service POST /register/invite
  1. Validate invite token (check User Service or shared token store)
  2. Keycloak: create user, assign to tenant group
  3. Publish UserCreatedEvent {userId, email, tenantId, invitedBy}
  4. Invalidate invite token
```

**Boundary question:** Who stores invite tokens? Options: (a) User Service owns them (correct — invites are about user provisioning within a tenant), or (b) Auth Service owns them (wrong — Auth Service should stay thin around Keycloak). User Service is the right home.

---

## Recommended Build Order

Build order is determined by dependency direction: foundational shared libraries → infrastructure adapters → domain services → aggregators → frontend.

### Phase 1: Foundation (nothing can be tested without these)
1. `SaaS.Common` — BaseEntity, TenantEntity, TenantDbContext, ITenantContext, exceptions
2. `SaaS.Contracts` — All event schemas and DTOs (defines the contract for everything)
3. `SaaS.ServiceDefaults` — Aspire defaults, OTEL, health checks
4. `SaaS.TestHelpers` — TestWebApplicationFactory, DatabaseFixture, TestConstants
5. Infrastructure stack — Docker Compose with PostgreSQL, RabbitMQ, Redis, Keycloak, MinIO (health-checked)

**Why first:** Every service imports these. Building them first means every subsequent service can be built and tested independently. TestHelpers must be built alongside Common/Contracts — not as an afterthought.

### Phase 2: Identity + Gateway (auth must exist before any service can be tested end-to-end)
6. Keycloak realm configuration (export JSON, realm setup)
7. Auth Service — Keycloak adapter, register/token/refresh endpoints, publishes `UserCreatedEvent`
8. API Gateway (YARP) — JWT validation, routing to Auth Service, rate limiting

**Why second:** All other services require a valid JWT to be exercised through the gateway. The Keycloak realm and Auth Service must exist before any integration test that involves a real token. The Gateway can be partially configured (routes for services not yet built are just disabled).

### Phase 3: Core Domain Services (independent of each other, can be built in parallel)
9. Tenant Service — Tenant CRUD, event consumers, migrations
10. User Service — User CRUD, avatar upload, event consumers, migrations
11. Add Gateway routes for Tenant + User

**Why third:** These are the primary domain services that everything else depends on. They are independent of each other (communicate only via events). Build order within Phase 3 can be parallelized.

### Phase 4: Billing
12. Billing Service — Stripe integration, subscription lifecycle, webhook handler, event publishing
13. Add Gateway route for Billing (with Stripe webhook bypass)

**Why fourth:** Billing consumers events from Auth (UserCreated) and publishes to Tenant. It requires Tenant Service to exist for the `SubscriptionCreatedEvent` consumer to have something to update. The Stripe webhook bypass configuration in YARP requires the gateway to be revisited.

### Phase 5: Async Workers + Aggregators
14. Email Service — Worker, Liquid templates, SendGrid/SMTP backends
15. Admin Service — BFF aggregation, audit log, Refit clients to Tenant + User + Billing

**Why fifth:** Email Service can consume events from any producer once RabbitMQ is wired; it is stateless otherwise. Admin Service requires all three downstream services (Tenant, User, Billing) to exist before its Refit clients can be meaningfully exercised.

### Phase 6: Frontend + Observability
16. React Frontend — auth flow, dashboard, user management, billing UI
17. Monitoring stack — Prometheus, Grafana, Jaeger, OTEL Collector

**Why last:** Frontend requires all backend services to be functional. Observability configuration (scrape targets, dashboards) requires services to be exposing `/metrics`.

### Phase 7: Hardening
18. CI/CD pipelines
19. Security hardening review
20. End-to-end integration tests, tenant isolation tests
21. Documentation finalization

### Build Order Summary

```
Phase 1: SaaS.Common → SaaS.Contracts → SaaS.ServiceDefaults → SaaS.TestHelpers → Infra
Phase 2: Keycloak realm → Auth Service → API Gateway
Phase 3: Tenant Service + User Service (parallel) → Gateway routes
Phase 4: Billing Service → Gateway Stripe bypass
Phase 5: Email Service + Admin Service (parallel)
Phase 6: React Frontend → Monitoring stack
Phase 7: CI/CD → Security → Tests → Docs
```

---

## Anti-Patterns to Avoid

### Anti-Pattern 1: Synchronous HTTP Between Backend Services

**What goes wrong:** Service A calls Service B synchronously via HTTP for non-query operations. If B is slow or down, A fails. Cascading failures across all services.

**In this architecture specifically:** The Admin Service using Refit for read aggregation is acceptable because it is a BFF and its entire purpose is aggregation — degrade with partial data and circuit breaking rather than fail completely. What is NOT acceptable is Auth Service making a sync HTTP call to Tenant Service during registration to create the tenant. That must be async via `TenantProvisionedEvent`.

**Prevention:** Default to events for state changes. Use sync HTTP only for read queries where the caller needs the response to continue (e.g., Admin BFF fetching user list for display).

### Anti-Pattern 2: Routing Stripe Webhooks Through JWT Middleware

**What goes wrong:** Stripe webhook POST to `/billing/webhooks/stripe` goes through YARP's JWT validation middleware. Stripe does not send a JWT; it sends a `Stripe-Signature` HMAC header. The gateway rejects the webhook with 401.

**Prevention:** Configure a dedicated YARP route for `/billing/webhooks/stripe` with `AuthorizationPolicy: Anonymous` (or no auth policy). The Billing Service itself validates the `Stripe-Signature`. This is a named pitfall in the Stripe integration documentation.

### Anti-Pattern 3: Keycloak Admin API Called on Every Request

**What goes wrong:** Auth Service or User Service calls `GET /admin/realms/saas/users/{id}` on every authenticated API request to hydrate user details. Keycloak is an IdP, not a user profile store. At scale, this creates a Keycloak performance bottleneck and couples request latency to Keycloak availability.

**Prevention:** The User Service database is the queryable user projection. The JWT claims (injected as headers by YARP) provide the userId and tenantId. No per-request Keycloak call is needed. Keycloak Admin API calls should be limited to: registration, password changes, role assignments, and group management.

### Anti-Pattern 4: EF Global Query Filters Silently Bypassed

**What goes wrong:** A developer adds `IgnoreQueryFilters()` to a LINQ query without the `[AdminBypass]` guard. The query becomes cross-tenant. In a shared-DB model, this is a data leak, not a performance optimization.

**Prevention:** The `[AdminBypass]` guard described in the spec is the right pattern. Additionally, integration tests should explicitly test tenant isolation: create two tenants, insert records for each, query as tenant A and assert tenant B's records are not returned.

### Anti-Pattern 5: Publishing Events Inside a Database Transaction Without Outbox

**What goes wrong:** Auth Service calls `dbContext.SaveChanges()` and then calls `massTransit.Publish(UserCreatedEvent)`. If the process crashes between the two calls, the event is never published but the DB record exists. The User Service never creates the local user record.

**Prevention:** Use MassTransit's Transactional Outbox with EF Core. MassTransit 8+ supports this natively: events are written to an outbox table in the same transaction as the domain data, then a background relay publishes them to RabbitMQ. This is not optional in a production system — it is the difference between eventually consistent and occasionally inconsistent.

Configure in each service that publishes events:
```csharp
services.AddMassTransit(x => {
    x.AddEntityFrameworkOutbox<AppDbContext>(o => {
        o.UsePostgres();
        o.UseBusOutbox();
    });
});
```

### Anti-Pattern 6: Admin Service Storing Copies of Domain Data

**What goes wrong:** To avoid Refit latency, the Admin Service starts caching copies of tenant/user/billing data locally. Now Admin Service has stale data and needs a sync mechanism. This creates the distributed data synchronization problem the BFF pattern was designed to avoid.

**Prevention:** Admin Service stores only audit logs (append-only, owned by Admin). All other data is fetched on-demand via Refit with Polly circuit breaking. Accept that the Admin dashboard is slightly slower than a denormalized data store — for an admin panel this is an acceptable tradeoff.

### Anti-Pattern 7: Single RabbitMQ Exchange for All Events

**What goes wrong:** All services publish to a single exchange and consume from shared queues. A bug in one consumer causes requeue storms that starve other consumers. DLQ (dead letter) messages from one domain pollute the shared DLQ.

**Prevention:** MassTransit's default topology creates per-message-type exchanges with per-consumer queues. Do not override this with a custom topology unless you have a specific reason. Let MassTransit manage exchange/queue naming. Each consumer gets its own queue; message routing is exchange-to-queue binding managed by MassTransit automatically.

### Anti-Pattern 8: Tenant Context From Request Body Instead of Headers

**What goes wrong:** Services read `tenantId` from the request body or query string. This allows a user to spoof a different tenant's ID. Alternatively, services trust a `X-Tenant-Id` header without verifying it was injected by the gateway.

**Prevention:** YARP injects `X-Tenant-Id` from the validated JWT claim. Services should read tenant context only from this header (via `HttpTenantContext`) and trust it because it originates from the verified JWT at the gateway. Services should reject requests where `X-Tenant-Id` is absent or does not match the `sub` claim's associated tenant. In service-to-service calls (Admin BFF → downstream), the calling service passes its own JWT; the gateway's JWT validation provides the chain of trust.

---

## Multi-Tenancy Strategy Analysis

### Chosen Strategy: Shared Database, Discriminator Column

**Approach:** All tenant data lives in shared PostgreSQL databases. Every tenant-owned table has a `TenantId UUID NOT NULL` column. EF Core global query filters automatically append `WHERE TenantId = @currentTenantId` to all queries against `TenantEntity`-derived entities. The `ITenantContext` / `HttpTenantContext` implementation reads the tenant ID from `X-Tenant-Id` header and provides it to the EF `DbContext`.

**Why this is correct for a boilerplate:**
- Operational simplicity: one database per service (not one per tenant per service). A 100-tenant SaaS on this boilerplate has the same database count as a 1-tenant SaaS.
- Migration simplicity: `dotnet ef database update` runs once per service, not once per tenant per service.
- Query performance: PostgreSQL partial indexes on `TenantId` bring query performance close to per-tenant DB for most workloads up to tens of thousands of tenants.
- EF Core global query filters are set-and-forget once implemented correctly in `TenantDbContext`.

**The hard requirement this creates:** Every mutable operation must set `TenantId` on the entity. Every `DbContext` instance must have `ITenantContext` resolved at request time. Integration tests must verify that the EF filter is applied — this is why the spec calls for explicit tenant isolation integration tests.

**When this strategy breaks down:**
- Tenant-specific compliance requirements (GDPR right to erasure per tenant requires deleting rows, which is fine; isolation for regulatory purposes like HIPAA may require separate databases).
- Extreme data volume skew (one mega-tenant with 10M rows degrades queries for other tenants sharing the same table if indexes are not carefully managed).
- Tenant-specific schema customization (impossible in shared-schema).

None of these apply to a boilerplate targeting the typical SaaS use case. The spec's decision is sound.

**Row-Level Security as an alternative:** PostgreSQL RLS can enforce tenant isolation at the database driver level, making bypasses impossible even via raw SQL. The tradeoff is higher complexity in EF Core integration (requires setting the tenant context as a Postgres session variable on connection open). This is a reasonable enhancement for a fork that needs stronger compliance guarantees, but adds complexity to the boilerplate itself. Not recommended for v1.

**Per-Tenant Database as an alternative:** Completely different operational profile — one connection pool, one migration run, one backup/restore surface per tenant. Appropriate when tenants are large enterprises paying for isolation guarantees. Out of scope for this boilerplate per the spec, and the right call.

---

## Integration Patterns

### YARP Configuration Patterns

**Route design principle:** Routes should be prefix-stripped before forwarding. A request to `/users/api/profile` at the gateway should arrive at User Service as `/api/profile`. This keeps each service's internal URL structure clean and prevents the service from knowing it is behind a gateway.

**Cluster health checks:** Configure `HealthCheck: true` per cluster in YARP. YARP will mark a cluster destination as unhealthy if its health check endpoint fails, and will stop routing to it. This is the first line of defense against routing to a crashed service.

**Rate limiting strategy:** Three policies are specified (fixed/sliding/strict). Map them as:
- Fixed window: general API calls (most endpoints)
- Sliding window: auth endpoints (login, register) — sliding window is more accurate for burst prevention
- Strict (token bucket or concurrency limiter): sensitive endpoints (password reset, Stripe webhook bypass — though Stripe endpoints should be rate-limited by volume not frequency)

**Correlation ID propagation:** YARP should generate a `X-Correlation-Id` UUID if none is present in the incoming request, and propagate it to all downstream requests. All services should log this as a structured field. This is what makes distributed traces joinable without Jaeger.

### MassTransit + RabbitMQ Patterns

**Consumer configuration:** Each consumer should be in its own consumer class, registered explicitly. Do not use `AddConsumersFromNamespaceContaining` in production code — it can inadvertently register test consumers or internal helpers.

**Retry configuration:** Configure retry at the consumer level, not at the transport level:
```csharp
cfg.UseMessageRetry(r => r.Exponential(3, TimeSpan.FromSeconds(1), TimeSpan.FromSeconds(10), TimeSpan.FromSeconds(2)));
```
Three retries with exponential backoff covers transient failures (database momentarily unavailable, downstream HTTP call timeout).

**Dead letter queue:** After retry exhaustion, messages should go to a dead letter exchange. MassTransit handles this automatically with the `UseDelayedMessageScheduler` or `_error` queue suffix. Ensure the DLQ is monitored via RabbitMQ management UI or a Prometheus exporter.

**Idempotent consumers:** Every consumer must be idempotent. `UserCreatedEvent` may be delivered more than once (RabbitMQ at-least-once delivery + retry logic). User Service's `UserCreated` consumer should use `INSERT ... ON CONFLICT DO NOTHING` or check existence before inserting.

### Service-to-Service Authentication (Admin BFF → Downstream)

The spec mentions HS256 JWT for internal calls. A few notes:

**HS256 for internal JWTs is acceptable** when all services are in a single trust boundary (same Docker Compose network, same VPS). The shared secret must be injected via environment variable, not baked into configuration files.

**Alternative worth considering:** Use Keycloak client credentials (machine-to-machine OAuth2) instead of a hand-rolled HS256 token. This gives you token expiry, rotation, and Keycloak-audited service accounts. The tradeoff is dependency on Keycloak for internal service calls. For a boilerplate, the HS256 approach is simpler to document and set up.

**What must NOT happen:** Admin Service should never forward the user's JWT to downstream services for its aggregation calls. Admin actions are performed under Admin Service's own identity, not the end user's. The downstream services' role-based authorization must accept the Admin Service's service account identity.

### Refit + Polly Resilience for Admin BFF

Configure per-client Polly policies:
```
Retry: 2 retries, exponential backoff, on 5xx and timeout
Circuit Breaker: open after 3 consecutive failures, 30s reset window
Timeout: 5s per individual request
Bulkhead: max 10 concurrent calls per downstream service
```

The Admin dashboard should show partial data with an error indicator rather than a full-page error when one of the three downstream services is unavailable. This is a UX decision that must be designed into the Admin Service response model from the start — returning `null` for unavailable sections rather than throwing.

---

## Scalability Considerations

### At the Boilerplate's Target Scale (1 VPS, Docker Compose)

This architecture runs comfortably on a single VPS with 4-8 vCPUs and 8-16GB RAM. Each service is a small .NET 10 process with AOT compilation option available. .NET 10 startup time and memory footprint improvements make running 7+ services on a single host practical.

**Memory budget estimate:** Each service, under load: ~80-150MB. Total for all 7 services + infra (Postgres, RabbitMQ, Redis, Keycloak, MinIO, Seq): ~4-6GB total. A 16GB VPS handles this comfortably.

**RabbitMQ single node:** Acceptable for the Docker Compose deployment target. RabbitMQ clustering is out of scope per the spec. Message durability (persistent queues + persistent messages, enabled by MassTransit defaults) ensures messages survive RabbitMQ restarts.

### Horizontal Scaling Path (when a fork needs it)

The architecture is designed to scale horizontally with minimal changes:

| Service | Scale-out concern | Solution |
|---------|------------------|---------|
| API Gateway | Stateless — scale freely | Multiple YARP instances behind a load balancer |
| Auth Service | Near-stateless (Keycloak calls) | Scale freely; Keycloak has its own horizontal scaling story |
| Tenant Service | DB-bound reads | Read replicas; the EF global filter is read-replica safe |
| User Service | MinIO calls for avatar | MinIO is already externalized; User Service scales freely |
| Billing Service | Stripe webhook ordering | Stripe webhooks must land on the same Billing Service for a given subscription — use consistent hashing on `customerId` or process webhooks serially via a queue |
| Email Service | Worker — scale consumers | Increase consumer count; MassTransit handles competing consumer pattern natively |
| Admin Service | Aggregation latency | Cache aggregated results with short TTL (Redis); add cache invalidation on domain events |

### Database Partitioning Path

When the shared-DB model reaches its limits (typically 1M+ rows per tenant-owned table), the migration path is:
1. Add `TenantId` as the first component of composite primary keys (already done if `TenantEntity.TenantId` is always set)
2. Enable PostgreSQL table partitioning by `TenantId` range/hash
3. This is a non-breaking change for EF Core queries — the global filter still works; Postgres routes to the right partition

This is a future concern documented here so the schema design in Phase 1 accounts for it (always use `TenantId UUID NOT NULL` with an index, never rely on application-level filtering alone).

---

## Sources and Confidence Notes

All findings are based on:
- .NET 10, YARP 2.x, MassTransit 8.x, .NET Aspire 9 documentation (HIGH confidence — these are stable, well-documented APIs)
- EF Core 10 global query filter behavior (HIGH confidence — unchanged since EF Core 3.x introduction)
- Stripe webhook integration patterns (HIGH confidence — official Stripe docs, stable for years)
- MassTransit transactional outbox with EF Core (HIGH confidence — supported since MassTransit 8.0)
- RabbitMQ at-least-once delivery semantics (HIGH confidence — fundamental RabbitMQ characteristic)
- Keycloak PKCE flow requirements (HIGH confidence — PKCE is part of OAuth2 RFC 7636)

Web search was not available for this session. Findings rely on training knowledge through August 2025, which covers all technologies in this stack. No confidence degradation is expected for these stable, major-version APIs.

**One area to verify before Phase 2:** Confirm the exact YARP authorization policy attribute name for anonymous routes (`AuthorizationPolicy: Anonymous` vs `RequiresAuthentication: false`) against current YARP 2.x documentation — the exact YAML/JSON config key has changed between minor versions.
