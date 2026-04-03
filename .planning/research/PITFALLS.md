# Domain Pitfalls: .NET SaaS Boilerplate

**Domain:** Multi-tenant .NET 10 microservices SaaS with Keycloak 24, MassTransit 8, Stripe, YARP, EF Core, .NET Aspire 9, Docker Compose
**Researched:** 2026-04-02
**Note on sources:** WebSearch and WebFetch were unavailable during this research session. All findings are drawn from training data (cutoff August 2025) covering Keycloak 24, .NET 10, MassTransit 8.x, Stripe SDK v5+, YARP 2.x, and .NET Aspire 9 GA. Confidence levels reflect this constraint.

---

## Critical (Will Burn You)

These mistakes cause data leaks, security breaches, or full rewrites. Fix before shipping any code that depends on them.

---

### C1: EF Core Global Query Filter Bypass via `IgnoreQueryFilters()`

**What goes wrong:** Any developer who needs to do a cross-tenant admin query calls `IgnoreQueryFilters()` on the DbSet without realizing the method disables ALL global filters, not just the tenant one. If EF ever adds a soft-delete filter later, that gets bypassed too. Worse, the pattern leaks into production code — an `AdminService` Refit call chains into a repo that has `IgnoreQueryFilters()` scattered in helper methods, and suddenly tenant A can see tenant B's data.

**Why it happens:** `IgnoreQueryFilters()` is the path of least resistance for admin/reporting queries. There is no `IgnoreFilterNamed()` equivalent in EF Core until you implement it manually.

**Consequences:** Tenant data leakage. Depending on the data, this is a GDPR breach event.

**Warning signs:**
- Any usage of `IgnoreQueryFilters()` outside a single, reviewed code path
- Admin query code duplicated across services rather than isolated in AdminService
- `ITenantContext` resolved to a null or zero-value TenantId anywhere in a non-admin path

**Prevention:**
1. Gate every `IgnoreQueryFilters()` call behind the `[AdminBypass]` attribute and a role check (the PROJECT.md already calls this out — enforce it with an architecture test using NetArchTest or a Roslyn analyzer)
2. Create a separate `AdminDbContext` subclass with filters intentionally absent, so the bypass is structural and visible
3. Write integration tests specifically asserting that a request authenticated as `TenantA` cannot retrieve `TenantB` data — the PROJECT.md requires these; do not defer them

**Affected phase/service:** `SaaS.Common` (TenantDbContext), AdminService, all service repos

---

### C2: Keycloak Realm Export Strips All Secrets

**What goes wrong:** The Keycloak realm export JSON (`saas-realm.json`) produced by the Admin UI or `kc.sh export` omits all client secrets, identity provider client secrets (Google/Microsoft OAuth app secrets), SMTP credentials, and user passwords. The export looks complete but is missing everything sensitive. When the file is imported in a fresh Docker container, all confidential clients authenticate with empty secrets — JWT validation silently fails or the client falls back to insecure flows.

**Why it happens:** This is intentional Keycloak behavior — secrets are not exported for security reasons. Most developers discover this the first time they try to bootstrap a second environment from an export.

**Consequences:** The CI environment and the production environment have different client secrets than dev. If the gateway's `ClientSecret` env var isn't explicitly set, it authenticates with a blank secret and Keycloak may accept it depending on the realm's allow-empty-secret setting.

**Warning signs:**
- Keycloak Admin UI shows client secret as `**hidden**` — the export will not contain it
- Docker Compose `keycloak` service starts successfully but the gateway cannot exchange tokens
- `401 Unauthorized` on all gateway → downstream calls with no error in the .NET logs (only in Keycloak event logs)

**Prevention:**
1. Treat the realm JSON as structural config only (roles, scopes, mapper definitions, redirect URIs). Never rely on it for secrets.
2. All client secrets must be set via environment variables or Docker secrets and applied via the Keycloak Admin API at startup (use a one-shot init container or `KC_SPI_*` env vars)
3. Document in the `/infra/keycloak/README.md` exactly which fields are stripped and how to regenerate them — the PROJECT.md requires this README; make it explicit

**Affected phase/service:** Keycloak infra setup (Phase 1), YARP gateway (client credentials flow), all OIDC-protected services

---

### C3: MassTransit Retry Storm on Poison Messages

**What goes wrong:** A consumer throws an exception (e.g., database constraint violation on a bad `UserCreated` event payload). MassTransit's default retry policy retries immediately (or with a short delay). If the retry count is not finite and the dead-letter (fault) queue is not configured, the consumer loops indefinitely at full speed. With RabbitMQ's default prefetch of 250, a single bad message can monopolize all consumer threads and starve healthy messages. The Email Service is particularly vulnerable because a bad `EmailRequestedEvent` will retry across all 3 consumer instances simultaneously.

**Why it happens:** The default `UseMessageRetry` configuration in boilerplate examples typically shows 3 retries with no dead-letter follow-through. Developers add the retry policy and move on, not realizing the fault consumer must also be configured or messages fall off a cliff.

**Consequences:** Service appears to be processing but healthy messages are never consumed. RabbitMQ memory grows. Downstream services appear unresponsive.

**Warning signs:**
- RabbitMQ management UI shows a queue with 100% "Unacknowledged" and 0 "Ready"
- Consumer metrics show high throughput but no successful completions
- Dead-letter queue (`_error` suffix by default in MassTransit) is empty (messages aren't reaching it)

**Prevention:**
1. Always configure `UseMessageRetry` with explicit interval: `r.Interval(3, TimeSpan.FromSeconds(5))`
2. Always configure `UseDelayedRedelivery` as the outer policy for longer backoff: `r.Intervals(TimeSpan.FromMinutes(1), TimeSpan.FromMinutes(5), TimeSpan.FromMinutes(15))`
3. RabbitMQ transport must have `ConfigureDeadLetterExchange` enabled or messages that exhaust retries will be discarded (not sent to `_error` queue)
4. Set `PrefetchCount` appropriate to consumer processing time — not the default of 16 or 250 for slow I/O-bound consumers

```csharp
// Correct pattern for Email consumer
x.UsingRabbitMq((ctx, cfg) =>
{
    cfg.UseMessageRetry(r => r.Interval(3, TimeSpan.FromSeconds(5)));
    cfg.UseDelayedRedelivery(r =>
        r.Intervals(TimeSpan.FromMinutes(1), TimeSpan.FromMinutes(5), TimeSpan.FromMinutes(15)));
    cfg.ConfigureEndpoints(ctx);
});
```

**Affected phase/service:** Email Service (Worker), all MassTransit consumers (TenantService, UserService, BillingService)

---

### C4: Stripe Webhook Idempotency Failure — Duplicate Event Processing

**What goes wrong:** Stripe delivers webhooks at-least-once. A slow response (>30 seconds) or a 5xx from the webhook endpoint causes Stripe to retry the event. If the handler creates a Subscription record, charges a customer, or sends an email on each invocation without checking if the event was already processed, the customer gets double-charged or receives duplicate confirmation emails. This is most likely in the `customer.subscription.created` handler.

**Why it happens:** Developers focus on happy-path processing and add idempotency as an afterthought. The Stripe `event.id` is the idempotency key but is only useful if it's persisted before processing.

**Consequences:** Customer billing errors, duplicate email sends, support escalations, potential Stripe account flags for suspicious activity.

**Warning signs:**
- No `ProcessedStripeEvent` table or equivalent idempotency log in the BillingService database
- Webhook handler does not check `event.id` before processing
- Integration tests do not send the same event twice and assert single-execution

**Prevention:**
1. Write the `event.id` to a `stripe_processed_events` table in the same database transaction as the state change. If the insert fails with a unique constraint violation, the event is a duplicate — return `200 OK` immediately.
2. Structure the handler as: check idempotency → begin transaction → apply state → write event id → commit → publish domain event
3. Keep webhook endpoint response time under 5 seconds — do all heavy work via MassTransit publish after the 200 response
4. Use Stripe's `idempotency_key` header on all API calls that originate from webhook processing (e.g., creating a Stripe Customer)

**Affected phase/service:** BillingService webhook handler, downstream `SubscriptionCreated`/`SubscriptionCancelled` MassTransit events

---

### C5: EF Core Multi-Tenancy — Missing `TenantId` Composite Indexes

**What goes wrong:** Developers add `TenantId` as a discriminator column to every `TenantEntity` but forget to include it in indexes. A `User` table with 100K rows spread across 1000 tenants has an index on `Email` but not `(TenantId, Email)`. Every query EF Core generates includes `WHERE TenantId = @p0 AND ...` — without the composite index, Postgres scans the Email index, loads all matching rows, then filters by TenantId. At small scale this is invisible. At 10K+ users per tenant it becomes a full scan.

**Why it happens:** EF Core conventions do not automatically add TenantId to existing indexes. The global query filter adds the WHERE clause at query time, but the index structure must be defined explicitly.

**Consequences:** Queries that feel fast in dev (10 rows) become multi-second at production scale. The boilerplate is supposed to be production-ready — this is a structural defect that requires a migration to fix later.

**Warning signs:**
- EF Core migrations show single-column indexes on tenant-scoped entities
- `EXPLAIN ANALYZE` on a tenant-scoped query shows `Seq Scan` or an index scan with high `rows=` estimates
- No composite index `(TenantId, [lookup_column])` in any migration

**Prevention:**
1. Every `TenantEntity` that has a lookup column (Email, Slug, ExternalId, etc.) must have a `HasIndex(x => new { x.TenantId, x.LookupColumn })` in `OnModelCreating`
2. Add a unique constraint as `HasIndex(x => new { x.TenantId, x.Email }).IsUnique()` rather than just `HasIndex(x => x.Email).IsUnique()` — otherwise the unique constraint is global, not per-tenant
3. Write an architecture test that asserts all `TenantEntity` subclasses have at least one composite index starting with `TenantId`

**Affected phase/service:** `SaaS.Common` (TenantDbContext base), UserService, TenantService EF models

---

### C6: YARP JWT Validation Caching — Stale JWKS After Keycloak Key Rotation

**What goes wrong:** YARP validates JWTs against Keycloak's JWKS endpoint (`/realms/saas/protocol/openid-connect/certs`). The .NET `AddJwtBearer` middleware caches the JWKS keys for 24 hours by default (`AutomaticRefreshInterval = 24h`, `RefreshInterval = 30s`). When Keycloak rotates signing keys (manually, or after importing a realm), tokens signed with the new key return 401 for up to 24 hours from cached consumers.

**Why it happens:** This is a known .NET security stack behavior. `Microsoft.IdentityModel.Protocols.OpenIdConnect` caches the configuration document aggressively.

**Consequences:** All authenticated API calls fail after a key rotation until the cache expires or the pod restarts. In Docker Compose (no rolling restart), this means a full `docker compose restart gateway`.

**Warning signs:**
- Key rotation works in Keycloak but all JWT validation immediately fails with `IDX10501: Signature validation failed`
- The error message includes a `kid` (key ID) that no longer matches any JWKS entry
- Restarting the gateway service fixes the issue

**Prevention:**
1. Set `RefreshInterval` and `AutomaticRefreshInterval` to a shorter value in the JWT bearer options:
```csharp
options.ConfigurationManager = new ConfigurationManager<OpenIdConnectConfiguration>(
    metadataAddress,
    new OpenIdConnectConfigurationRetriever(),
    new HttpDocumentRetriever())
{
    AutomaticRefreshInterval = TimeSpan.FromMinutes(5),
    RefreshInterval = TimeSpan.FromMinutes(1)
};
```
2. Or use `TokenValidationParameters.IssuerSigningKeyResolver` to always fetch from JWKS (adds latency — cache locally with a short TTL)
3. Document the restart procedure in the ops runbook

**Affected phase/service:** YARP API Gateway, all authenticated service clients

---

## Significant (Common and Painful)

These issues don't cause immediate disasters but consistently slow teams down, cause subtle bugs, or require significant rework.

---

### S1: Keycloak Custom Claim (`tenant_id`) Not Present on First Token

**What goes wrong:** The Keycloak realm is configured with a custom protocol mapper that adds `tenant_id` to the access token. However, the mapper reads from a user attribute or group attribute that is set during the registration flow — after the user record is created in Keycloak. If the registration endpoint creates the Keycloak user and immediately returns a token (via the Admin API), the `tenant_id` attribute may not be flushed/present in the token on the first issuance. The gateway extracts `X-Tenant-Id` from the `tenant_id` claim, which is empty, and downstream services receive an empty TenantId, triggering query filter issues.

**Why it happens:** Keycloak attribute updates via the Admin API are synchronous, but token generation can race with the attribute write in some configurations. More commonly: the mapper is added to the realm but the user attribute name in the mapper doesn't exactly match the attribute name set by the Admin API (case-sensitive mismatch).

**Warning signs:**
- First login after registration returns a JWT with no `tenant_id` claim
- Subsequent logins (token refresh or re-auth) include the claim correctly
- Mapper is present in realm export but `userAttribute` field has a capitalization difference (`TenantId` vs `tenant_id`)

**Prevention:**
1. Mapper attribute name must exactly match the User Attribute key used by the Admin API — test this in isolation with `curl` and `jwt.io` before wiring up the full flow
2. After the Admin API user creation call, add a 100ms delay or verify the attribute is set before returning the initial token to the client — or redirect the client to re-authenticate rather than issuing the token programmatically
3. Add an integration test in AuthService that verifies the `tenant_id` claim is present in the access token returned from `/register`

**Affected phase/service:** AuthService (registration), YARP (X-Tenant-Id injection), all downstream services

---

### S2: Docker Compose `depends_on` Does Not Wait for Application Readiness

**What goes wrong:** `depends_on: keycloak: condition: service_healthy` waits for the Keycloak container's health check to pass (typically `curl /health/ready`). But Keycloak's `/health/ready` returns 200 before the realm import has completed if you're using `KC_IMPORT_REALM` or a volume-mounted import. The gateway and AuthService start up, make their first call to the OIDC metadata endpoint, fail to find the `saas` realm, and crash. Docker Compose does not restart them (unless `restart: always`), and the stack silently dies.

**Why it happens:** The Keycloak health endpoint is independent of realm import completion. This is especially problematic with `kc.sh import --dir` run as an entrypoint command — the container is healthy before the import finishes.

**Warning signs:**
- `make up` succeeds but `docker compose ps` shows gateway/authservice as "Exited (1)"
- Logs show `HttpRequestException: Connection refused` or `Realm 'saas' not found` on first startup
- Second `make up` (containers already warmed) works fine

**Prevention:**
1. Add a dedicated health check to the Keycloak container that actually validates the realm exists:
```bash
healthcheck:
  test: ["CMD-SHELL", "curl -sf http://localhost:8080/realms/saas/.well-known/openid-configuration || exit 1"]
  interval: 10s
  timeout: 5s
  retries: 15
  start_period: 60s
```
2. Add `restart: on-failure` (with a retry limit) to services that depend on Keycloak, so they recover after the realm becomes available
3. `start_period: 60s` on all dependent services allows Keycloak's realm import to complete before health checks begin counting failures

**Affected phase/service:** Docker Compose infra setup, all services that connect to Keycloak on startup

---

### S3: MassTransit Consumer Registration — Missing `AddConsumer` Causes Silent Drop

**What goes wrong:** A new event type is added (`InvoicePaymentFailed`). The developer creates the consumer class and adds the `IConsumer<InvoicePaymentFailed>` interface. They forget to call `AddConsumer<InvoicePaymentFailedConsumer>()` in the DI registration. MassTransit does not throw at startup — it simply never creates the queue binding. Messages published to the exchange are routed nowhere (fanout with no binding) and silently dropped by RabbitMQ.

**Why it happens:** MassTransit's auto-registration (`AddConsumers(Assembly.GetExecutingAssembly())`) would catch this, but boilerplate code often shows explicit registration for clarity, making it easy to miss new consumers.

**Consequences:** Events are published, no error is raised, but the consumer never runs. Email never sends, tenant is never provisioned. This is the most silent failure in the entire stack.

**Warning signs:**
- RabbitMQ management UI shows an exchange with no bindings
- The consumer's input queue does not appear in the queue list
- Published message count grows but consumer count stays at 0

**Prevention:**
1. Use `cfg.AddConsumers(typeof(Program).Assembly)` for assembly-wide scanning, not explicit per-consumer registration
2. Write an integration test that publishes each event type and asserts the consumer ran (MassTransit's in-memory harness makes this trivial)
3. Write a startup check (or architecture test) that enumerates all `IConsumer<T>` implementations and verifies each is registered in the DI container

**Affected phase/service:** All MassTransit consumer services (TenantService, UserService, BillingService, EmailService)

---

### S4: Stripe Webhook Signature Validation Fails Behind YARP

**What goes wrong:** Stripe signs webhooks using the raw request body. YARP (or any reverse proxy) may re-encode or modify the body before it reaches the BillingService. If YARP reads the body for logging, correlation ID extraction, or rate limiting (which can buffer the body), the raw bytes Stripe signed are no longer available to the `StripeClient.ConstructEvent()` call. The signature check throws `StripeException: No signatures found matching the expected signature`.

**Why it happens:** Stripe's signature validation computes an HMAC over the exact bytes received. Any middleware that reads and re-encodes the body (even re-serializing identical JSON) changes the byte sequence and invalidates the HMAC.

**Warning signs:**
- `StripeException: No signatures found` in BillingService logs
- Webhook works when hit directly (bypassing YARP) but fails through the gateway
- YARP logs show a 200 response, BillingService logs show exception

**Prevention:**
1. Route Stripe webhooks to BillingService directly (not through YARP) using a separate port or an `expose` mapping in Docker Compose — webhooks do not need gateway auth since they're verified by signature
2. If routing through YARP is required, ensure no middleware calls `Request.EnableBuffering()` or reads the body before the BillingService does, and use `[FromBody]` only after `Request.Body` is properly seekable
3. In BillingService, use `Request.Body` directly with `ReadToEnd()` and pass the raw bytes to `ConstructEvent()`, not a deserialized object

**Affected phase/service:** BillingService webhook endpoint, YARP routing configuration

---

### S5: .NET Aspire AppHost — Dev/Prod Config Divergence

**What goes wrong:** .NET Aspire's AppHost injects connection strings and service URLs using `builder.AddProject<>().WithReference()`. In dev, `SaaS.BillingService` gets its `ConnectionStrings__BillingDb` from Aspire automatically. In production (Docker Compose), the same variable must be set explicitly in `docker-compose.yml` environment section. The two configs drift: a developer adds a new service reference in `AppHost` but forgets to add the corresponding env var in `docker-compose.yml`. The service works in dev and fails silently in staging.

**Why it happens:** Aspire is a dev-only tool. It has no production deployment manifest that Docker Compose consumes. The mapping is manual and must be maintained in parallel.

**Consequences:** Staging/prod deployments fail on first run after adding a new service dependency. The error may be a null reference exception (missing connection string) rather than a helpful startup error.

**Warning signs:**
- Service works under `dotnet run --project aspire/SaaS.AppHost` but crashes under `docker compose up`
- Environment variable names in Aspire (`ConnectionStrings__BillingDb`) don't match the names in `appsettings.json` or `docker-compose.yml`
- New service added to AppHost without corresponding Docker Compose update

**Prevention:**
1. Maintain a mapping table in the project docs (or a comment block in `docker-compose.yml`) explicitly showing which Aspire `WithReference` calls correspond to which Docker Compose env vars
2. Use `IConfiguration` consistently — all services read from `IConfiguration["ConnectionStrings:X"]`, which works identically whether set by Aspire or by Docker env vars
3. Add a smoke-test job to CI that does `docker compose up -d && sleep 30 && docker compose ps --format json | jq '[.[] | select(.State != "running")]'` and fails if any service is not running

**Affected phase/service:** All services, `aspire/SaaS.AppHost`, `docker-compose.yml`

---

### S6: Keycloak Token Clock Skew Between Services

**What goes wrong:** JWT validation rejects a token with `IDX10223: Lifetime validation failed. The token is not yet valid` or `token is expired`. The token was issued 5 seconds ago. The cause is clock drift between the Keycloak container and the validating service container. Docker on Linux uses the host clock, but under Docker Desktop (Mac/Windows) the VM's clock drifts, sometimes by 30-120 seconds after sleep/wake cycles.

**Why it happens:** Docker Desktop does not resync the VM clock after host sleep. This is a known issue. During development, this causes intermittent JWT failures that disappear and reappear.

**Consequences:** In dev: intermittent 401 errors that are impossible to reproduce consistently. In production (VPS Linux): rare but possible if NTP drifts.

**Warning signs:**
- JWT validation errors with "not yet valid" or "expired" on freshly issued tokens
- The problem appears after the developer's laptop wakes from sleep
- `docker run --rm busybox date` shows a time different from `date` on the host

**Prevention:**
1. Set `ClockSkew` in JWT bearer options to 5 minutes (the OIDC spec allows this):
```csharp
options.TokenValidationParameters.ClockSkew = TimeSpan.FromMinutes(5);
```
2. For Docker Desktop dev: add `docker run --privileged --rm alpine hwclock -s` to the `make up` target or document the workaround
3. For production VPS: ensure `chrony` or `systemd-timesyncd` is active and syncing

**Affected phase/service:** YARP gateway JWT validation, all services validating JWTs, Keycloak container

---

### S7: `ITenantContext` Resolved as `null` in Background Jobs and MassTransit Consumers

**What goes wrong:** `HttpTenantContext` extracts `TenantId` from the HTTP request's `X-Tenant-Id` header. In MassTransit consumers, there is no HTTP context — so `IHttpContextAccessor.HttpContext` is null. If `TenantDbContext` depends on `ITenantContext` and calls `_tenantContext.TenantId` inside a consumer, it gets null/empty, and EF's global query filter evaluates `WHERE TenantId = ''` or `WHERE TenantId = NULL`, returning zero rows.

**Why it happens:** The standard pattern for `HttpTenantContext` is HTTP-only. Consumers processing tenant-specific events (e.g., `UserCreated` which contains a `TenantId` in the message payload) must propagate TenantId differently.

**Consequences:** Consumers silently process events against the wrong or empty tenant context. Tenant isolation in event-driven flows is broken.

**Warning signs:**
- Consumer correctly receives a `UserCreated` message with `TenantId = "abc"` but database queries in the consumer return 0 results
- Logs show queries with `WHERE tenant_id = ''`
- Unit tests for the consumer pass (TenantContext is mocked) but integration tests fail

**Prevention:**
1. Define a `MessageTenantContext` that implements `ITenantContext` and is populated from the MassTransit message headers or from a property on the message payload:
```csharp
public class MessageTenantContext : ITenantContext
{
    public Guid TenantId { get; set; }
}
```
2. In the consumer, explicitly set the context before any DB call:
```csharp
_tenantContext.TenantId = context.Message.TenantId;
```
3. Register `ITenantContext` as scoped — each consumer invocation gets a fresh instance
4. For consumers that process global (non-tenant-scoped) events, explicitly use `IgnoreQueryFilters()` with the `[AdminBypass]` guard

**Affected phase/service:** All MassTransit consumers in TenantService, UserService, BillingService, EmailService

---

### S8: Stripe Test vs Live Mode Key Confusion

**What goes wrong:** The `.env` file has `STRIPE_SECRET_KEY` set to the test key (`sk_test_...`) and `STRIPE_WEBHOOK_SECRET` set to the live webhook secret (`whsec_live_...`). All API calls succeed (they're in test mode), but webhook signature validation always fails because the signing secret belongs to a different endpoint registration. Conversely, in production, if `STRIPE_SECRET_KEY` is accidentally the test key, real subscription flows seem to work but no actual charges occur.

**Why it happens:** Stripe has two completely parallel sets of keys. Developers copy keys from the Stripe dashboard without noticing the test/live indicator, especially when the dashboard defaults to live mode.

**Warning signs:**
- Webhook signature validation fails with correct-looking keys
- Customer subscriptions created in "production" are visible in Stripe's test mode dashboard
- Invoices are generated but no payment method is charged

**Prevention:**
1. Enforce naming convention: `STRIPE_SECRET_KEY_TEST`, `STRIPE_SECRET_KEY_LIVE` in `.env.example`, and a startup check that validates the key prefix matches the configured environment
2. Add a startup guard:
```csharp
if (env.IsProduction() && stripeKey.StartsWith("sk_test_"))
    throw new InvalidOperationException("Stripe test key used in production");
```
3. Stripe webhook endpoints in the dashboard are separate for test and live — maintain two entries and document which `whsec_` belongs to which environment in `SECRETS.md`

**Affected phase/service:** BillingService, `.env.example`, `SECRETS.md`

---

### S9: React Keycloak.js Token Refresh Race Condition

**What goes wrong:** Multiple concurrent React components each detect a nearly-expired token and each independently call `keycloak.updateToken(30)`. Keycloak.js dispatches multiple refresh token grant requests to Keycloak simultaneously. Keycloak (configured with single-use refresh tokens — the default in Keycloak 24) invalidates the refresh token after the first use. The second concurrent refresh call fails with `invalid_grant: Refresh token expired`. The user is logged out unexpectedly.

**Why it happens:** `useKeycloak()` from `@react-keycloak/web` does not serialize token refresh calls. Multiple components mounting simultaneously each trigger their own refresh check.

**Warning signs:**
- Intermittent session termination mid-use, especially on page navigation
- Keycloak logs show `Refresh token already used` errors
- The bug only occurs when multiple API calls are made simultaneously (e.g., dashboard page load with 4+ parallel queries)

**Prevention:**
1. Implement a singleton token refresh promise — the Axios interceptor should store the in-flight refresh promise and return it to all concurrent callers:
```typescript
let refreshPromise: Promise<string> | null = null;
// In 401 interceptor:
if (!refreshPromise) {
  refreshPromise = keycloak.updateToken(30)
    .then(() => keycloak.token!)
    .finally(() => { refreshPromise = null; });
}
return refreshPromise.then(token => { /* retry */ });
```
2. Do not use `minValidity` in individual component hooks — centralize token refresh in the Axios interceptor only
3. Disable single-use refresh tokens in Keycloak if the application cannot guarantee serialized refresh calls (at the cost of some security)

**Affected phase/service:** React frontend (`src/lib/axios.ts`, Keycloak integration)

---

### S10: YARP Rate Limiter Applied to Stripe Webhook Route

**What goes wrong:** YARP's rate limiting policies are applied globally to all routes by default if the middleware is registered without route-specific metadata. The Stripe webhook endpoint is behind the same YARP instance and gets rate-limited during burst delivery (Stripe can deliver 10-20 webhook events in rapid succession for a single subscription lifecycle change). The `429 Too Many Requests` response causes Stripe to retry, creating a webhook delivery backlog.

**Why it happens:** Stripe webhooks look like any other POST request to the rate limiter. Developers apply rate limiting at the middleware level without exempting internal/verified routes.

**Warning signs:**
- Stripe Dashboard webhook delivery page shows 429 responses with subsequent retries
- Subscription lifecycle state is delayed by minutes because webhooks are backed up
- The BillingService receives events in the wrong order (Stripe does not guarantee order on retries)

**Prevention:**
1. Route Stripe webhooks directly to BillingService, bypassing YARP (preferred — see S4)
2. If routing through YARP, mark the webhook route with a policy that allows high rates or is exempt:
```json
{
  "RouteId": "stripe-webhook",
  "RateLimiterPolicy": "Disable"
}
```
3. Apply rate limiter policies at the route level, not globally, using YARP's `RateLimiterPolicy` route metadata

**Affected phase/service:** YARP gateway routing config, BillingService

---

## Minor (Worth Knowing)

Friction-causers that slow development but do not cause data loss or security issues.

---

### M1: Keycloak PKCE `state` Parameter Mismatch on Silent Refresh

**What goes wrong:** Keycloak.js uses a hidden iframe for silent token refresh (when `silentCheckSsoRedirectUri` is configured). The iframe navigates to Keycloak, completes the PKCE flow, and posts a message back. If the browser blocks third-party cookies or the iframe is blocked by CSP, the silent refresh fails. The library falls back to an interactive redirect, which interrupts the user's session.

**Prevention:**
- Set CSP to allow `frame-src` for the Keycloak origin
- Use `checkLoginIframe: false` in Keycloak.js init options if silent refresh is unreliable in the target environment (trade-off: slightly slower session checks)
- Document that Safari's ITP will block silent refresh in cross-origin iframe contexts

**Affected phase/service:** React frontend, Keycloak realm CORS config

---

### M2: EF Core Migration Hell — Tenant-Scoped Seed Data

**What goes wrong:** Seeding data (e.g., 3 Stripe `Plan` entities) in `OnModelCreating` via `HasData()` uses hardcoded GUIDs. Plans are NOT tenant-scoped (they're global), but if a developer accidentally inherits `TenantEntity` for `Plan`, EF's global filter requires a `TenantId` for seed data. The migration generates a `TenantId = null` row, which fails the filter on read. The plans never appear.

**Prevention:**
- `Plan` entities must inherit from `BaseEntity`, not `TenantEntity`
- Write a startup assertion: global entities (Plan, etc.) must not have a `TenantId` column

**Affected phase/service:** BillingService EF Core models and migrations

---

### M3: MassTransit Saga State Machine — Correlation ID Collisions

**What goes wrong:** If saga state machines are used (not explicitly in the PROJECT.md but a common extension), two sagas of different types sharing the same `CorrelationId` value (e.g., both keyed on `UserId`) can look up each other's state incorrectly if stored in the same repository table.

**Prevention:**
- Each saga type uses its own table (MassTransit's Entity Framework saga repository creates a table per state machine by default — do not override this)
- Use `Guid.NewGuid()` for saga correlation IDs, not semantic IDs (TenantId, UserId)

**Affected phase/service:** Any future saga state machines

---

### M4: Docker Compose Volume Permissions for PostgreSQL and MinIO

**What goes wrong:** Named volumes for PostgreSQL data directory work fine on first run. If `make reset` deletes volumes and recreates them, or if the container is run as a different UID, Postgres logs `FATAL: data directory "/var/lib/postgresql/data" has wrong ownership`. MinIO similarly fails to write objects if the volume directory is owned by root but the container runs as UID 1000.

**Prevention:**
- In `docker-compose.yml`, set `user: "1000:1000"` for MinIO, and ensure the volume is initialized correctly
- For Postgres, use the official image's built-in volume handling — do not pre-create the data directory on the host with `mkdir`
- `make reset` target should `docker compose down -v` (remove volumes) rather than manually deleting directories

**Affected phase/service:** Docker Compose infra, `Makefile`

---

### M5: `X-Correlation-Id` Lost in MassTransit Publish

**What goes wrong:** YARP propagates `X-Correlation-Id` from the incoming request to downstream services. A service receives a request, does some work, then publishes a MassTransit message. The correlation ID is not automatically added to the MassTransit message headers — it must be explicitly added. When the consumer runs and logs, the correlation chain is broken.

**Prevention:**
- Implement a `ConsumeFilter<T>` and `PublishFilter<T>` in MassTransit that reads/writes the correlation ID from/to `ConsumeContext.Headers`
- Map the HTTP `X-Correlation-Id` header into `IPublishEndpoint` headers via a middleware that reads from `IHttpContextAccessor`
- This is a single piece of infrastructure code in `SaaS.ServiceDefaults` or `SaaS.Common`

**Affected phase/service:** `SaaS.ServiceDefaults`, all services that publish events from HTTP handlers

---

### M6: .NET Aspire AppHost — Port Conflicts with Docker Compose

**What goes wrong:** The Aspire AppHost runs services on dynamically assigned ports and also starts companion resources (Postgres, Redis, RabbitMQ) via container resources. If Docker Compose is also running (from a previous `make up` that wasn't stopped), Aspire's containers conflict on the same ports (5432, 5672, 6379). Aspire startup silently uses a different port for its container and the service connects to the Docker Compose instance instead, creating a confusing split-brain state.

**Prevention:**
- Document clearly that Aspire dev mode and Docker Compose are mutually exclusive — one or the other, not both
- Add a `make check-ports` target that verifies key ports are free before `make up`
- In Aspire's `AppHost`, use `ContainerResource` with explicit ports only if you intend to own those ports

**Affected phase/service:** `aspire/SaaS.AppHost`, developer experience

---

### M7: Admin Service — Refit Client Timeout Cascades

**What goes wrong:** The AdminService aggregates data from Tenant, User, and Billing services via Refit typed clients. If BillingService is slow (Stripe API latency, cold start), the Refit call times out after the default HttpClient timeout (100 seconds). The AdminService controller action is blocked for 100 seconds, holding a thread and a connection pool slot. Concurrent admin requests pile up behind it.

**Prevention:**
- Set per-client timeouts explicitly (5-10 seconds for internal service calls)
- Use Polly `TimeoutPolicy` wrapping the Refit client, not just HttpClient.Timeout
- Use `Task.WhenAll` with per-task cancellation tokens to parallelize the three client calls — if one times out, cancel the others and return a partial result

**Affected phase/service:** AdminService, `SaaS.ServiceDefaults` (Refit + Polly configuration)

---

### M8: Stripe Subscription Status Sync Lag

**What goes wrong:** A subscription is cancelled via the Stripe Customer Portal. Stripe fires `customer.subscription.updated` with `status: canceled`. The BillingService webhook processes this and publishes `SubscriptionCancelledEvent`. The TenantService consumer receives it and updates the tenant status. However, if there is a processing lag (RabbitMQ retry backoff, slow consumer), the tenant may remain in `Active` status for several minutes after cancellation. During that window, the tenant can still access the product.

**Prevention:**
- Design access control to check `SubscriptionStatus` from the TenantService database (which is quickly updated) rather than re-checking Stripe on every request
- Set the MassTransit retry backoff appropriately short for billing-critical events (first retry should be seconds, not minutes)
- Accept the small window as a business decision — document it as "eventual consistency with ~1 minute SLA" in `SECURITY.md`

**Affected phase/service:** BillingService, TenantService, YARP (tenant status gate if added)

---

## Phase-Specific Risks

| Phase / Service | Likely Pitfall | Mitigation |
|---|---|---|
| Phase 1: Infrastructure setup | Keycloak realm import not complete when dependent services start | Use realm-specific health check (C2) |
| Phase 1: Infrastructure setup | Docker Compose volume ownership for Postgres/MinIO | Use official images, do not pre-create host dirs (M4) |
| Phase 2: Shared Kernel | `ITenantContext` not propagated in consumers | Implement `MessageTenantContext` before any consumer is written (S7) |
| Phase 2: Shared Kernel | Missing composite TenantId indexes | Enforce in `TenantDbContext.OnModelCreating` baseline (C5) |
| Phase 3: API Gateway | JWT JWKS cache too long | Set `AutomaticRefreshInterval` to 5 minutes (C6) |
| Phase 3: API Gateway | Rate limiter hitting Stripe webhook route | Route webhooks outside YARP or exempt the route (S10) |
| Phase 4: AuthService | `tenant_id` claim missing on first token | Test claim round-trip in isolation before wiring auth flow (S1) |
| Phase 4: AuthService | Keycloak client secret stripped from realm export | Treat export as structural only; set secrets via env vars (C2) |
| Phase 5: TenantService | MassTransit consumer not registered | Use assembly scanning, not explicit registration (S3) |
| Phase 5: TenantService | `IgnoreQueryFilters()` used for provisioning | Use `AdminBypass` guard, not ad-hoc filter bypass (C1) |
| Phase 6: UserService | Unique email constraint wrong scope | Use composite `(TenantId, Email)` unique index (C5) |
| Phase 6: UserService | `UserCreated` consumer gets null TenantId | Propagate TenantId from message payload, not HTTP context (S7) |
| Phase 7: BillingService | Stripe webhook duplicate processing | Implement idempotency table before handler logic (C4) |
| Phase 7: BillingService | Webhook signature fails through YARP | Route `/webhooks/stripe` directly to BillingService (S4) |
| Phase 7: BillingService | Test key used in production | Startup guard for key prefix vs environment (S8) |
| Phase 7: BillingService | Plan entity accidentally tenant-scoped | Inherit from `BaseEntity`, not `TenantEntity` (M2) |
| Phase 8: EmailService | Retry storm on bad email template | Configure `UseDelayedRedelivery` + dead-letter queue (C3) |
| Phase 8: EmailService | Consumer not registered for new event types | Assembly scanning (S3) |
| Phase 9: AdminService | Refit timeout cascade on slow downstream | Per-client timeout + Task.WhenAll (M7) |
| Phase 9: AdminService | `IgnoreQueryFilters()` in cross-tenant queries | Structural `AdminDbContext`, audit every bypass (C1) |
| Phase 10: React Frontend | Token refresh race on parallel API calls | Singleton refresh promise in Axios interceptor (S9) |
| Phase 10: React Frontend | Silent refresh blocked by browser (PKCE iframe) | `checkLoginIframe: false` + CSP config (M1) |
| Phase 11: Observability | Correlation ID lost in MassTransit publish | MassTransit publish/consume filters in `ServiceDefaults` (M5) |
| Phase 11: CI/CD | Aspire dev config diverges from Docker Compose | Mapping table + smoke test in CI (S5) |

---

## Sources

All findings are drawn from training data (knowledge cutoff August 2025) covering:

- Keycloak 24 Server Administration Guide (export/import behavior, mapper configuration, PKCE flows)
- Microsoft .NET Identity Model documentation (JWKS caching, `ClockSkew`, `AutomaticRefreshInterval`)
- MassTransit 8.x documentation (retry policies, dead-letter configuration, consumer registration, saga storage)
- Stripe Developer Documentation (webhook best practices, signature validation, idempotency)
- YARP 2.x documentation (rate limiting, JWT validation middleware order)
- .NET Aspire 9 documentation (AppHost resource model, connection string injection)
- EF Core 8/9 documentation (global query filters, `IgnoreQueryFilters`, index conventions)
- Known Docker Compose issues: `depends_on` health check timing, volume permissions
- `@react-keycloak/web` and Keycloak.js known issues (token refresh concurrency, iframe restrictions)

**Confidence:**
- EF Core pitfalls (C1, C5, S7): HIGH — well-documented behavior, stable across versions
- Keycloak export behavior (C2): HIGH — this is documented Keycloak behavior, version-stable
- MassTransit retry storm (C3, S3): HIGH — core MassTransit design
- Stripe idempotency (C4): HIGH — Stripe documentation explicitly warns about this
- YARP JWKS caching (C6): MEDIUM — specific `AutomaticRefreshInterval` default may vary by `Microsoft.IdentityModel` version; verify against current NuGet package
- .NET Aspire dev/prod divergence (S5): MEDIUM — Aspire 9 was GA at knowledge cutoff; verify any manifest tooling added post-August 2025
- Keycloak.js token refresh race (S9): MEDIUM — behavior depends on Keycloak.js version and whether `@react-keycloak/web` serializes refresh internally in newer versions
