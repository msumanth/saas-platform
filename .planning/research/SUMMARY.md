# Research Summary: SaaS.Platform v1.0

**Project:** SaaS.Platform
**Domain:** .NET 10 Multi-Tenant SaaS Boilerplate (microservices + React 18)
**Researched:** 2026-04-02
**Confidence:** HIGH (stack verified against live registries; architecture/pitfalls from HIGH-confidence training data)

---

## Critical Flags

These differ from PROJECT.md assumptions or introduce security constraints that must be acted on before any code is written.

| Severity | Item | Action Required |
|----------|------|-----------------|
| CRITICAL | **Axios supply chain compromise (1.14.1 / 0.30.4)** | Pin `axios` to exactly `1.14.0` in `package.json` AND add `"overrides": { "axios": "1.14.0" }` to block transitive upgrades. Do NOT run `npm update` without audit. |
| HIGH | **FluentAssertions v8 is commercial** | Pin with bracket syntax: `<PackageReference Include="FluentAssertions" Version="[7.0.0]" />`. Upgrade to v8 requires Xceed license ($130/dev/yr). |
| HIGH | **`@react-keycloak/web` is abandoned** | Do not use it. Replace with `keycloak-js` 26.2.3 wrapped in a thin React context (~40 lines). PROJECT.md references `@react-keycloak/web` — this must be corrected everywhere. |
| MEDIUM | **Aspire version is 13, not 9** | PROJECT.md says "Aspire 9" but the current stable is `13.2.1`. All Aspire packages are `13.x`. AppHost SDK: `Aspire.AppHost.Sdk/13.2.1`. No functional regression — just a version label correction. |
| MEDIUM | **`Aspire.Hosting.Keycloak` is preview-only** | Use `13.0.2-preview.*` for local dev orchestration only. Fine for AppHost; never reference in production configs. |
| MEDIUM | **OTel Prometheus exporter is beta** | Do NOT use `OpenTelemetry.Exporter.Prometheus.AspNetCore`. Use `prometheus-net.AspNetCore 8.2.1` (stable) for all `/metrics` endpoints. |
| LOW | **Vite 8, not Vite 6** | Current stable is `8.0.3` (Rolldown bundler, 10-30x faster builds). Use `npm create vite@8`. |
| LOW | **Tailwind v4 config change** | Tailwind v4 uses CSS-native config (`@import "tailwindcss"` in your CSS file). No `tailwind.config.js` needed. Plugin: `@tailwindcss/vite` 4.2.2. |

---

## Stack Additions

Key packages per layer beyond what PROJECT.md explicitly named. See `STACK.md` for full version-pinned tables.

### Shared / All Backend Services
- `prometheus-net.AspNetCore 8.2.1` — stable `/metrics` endpoint (replaces beta OTel exporter)
- `Microsoft.Extensions.Http.Resilience 10.4.0` — Polly v8 resilience pipelines (retry/circuit-breaker/timeout)
- `FluentValidation.DependencyInjectionExtensions 12.1.1` — needed alongside `FluentValidation 12.1.1`

### Auth Service
- `Refit 10.1.6` + `Refit.HttpClientFactory 10.0.1` — typed Keycloak Admin API client
- HaveIBeenPwned check: plain `HttpClient` GET to `api.pwnedpasswords.com` — no NuGet package needed

### User Service
- `Minio 7.0.0` — MinIO S3 client for avatar presigned URLs

### Billing Service
- `Stripe.net 48.3.0` — official SDK; `ConstructEvent()` handles webhook signature verification

### Email Service (Worker)
- `Fluid.Core 2.31.0` — Liquid template engine (fastest .NET Liquid parser)
- `SendGrid 9.29.3` + `SendGrid.Extensions.DependencyInjection 1.0.1`
- `MailKit 4.15.1` — SMTP fallback backend
- `prometheus-net 8.2.1` (not `.AspNetCore` — Worker Service has no ASP.NET Core host)

### Admin Service (BFF)
- `StackExchange.Redis 2.12.4` + `Microsoft.Extensions.Caching.StackExchangeRedis 10.0.5` — Redis cache for aggregated dashboard data

### AppHost
- `CommunityToolkit.Aspire.Hosting.Minio 13.1.1` — community package (no official Microsoft hosting for MinIO)
- `Aspire.Hosting.Seq 9.5.2` — stuck at v9; version mismatch with other Aspire 13 packages is expected
- Unleash: register as `AddContainer("unleash", "unleashorg/unleash")` — no official Aspire hosting package

### Testing
- `xunit.v3 3.2.2` — v3 is current stable; supersedes `xunit` 2.x
- `Testcontainers 4.11.0` + PostgreSQL/RabbitMQ/Redis modules
- `MassTransit.Testing 9.0.1` — in-memory bus harness for unit tests

### Frontend
- `keycloak-js 26.2.3` — replaces abandoned `@react-keycloak/web`
- `@tanstack/react-query 5.96.1` + `@tanstack/react-router 1.168.10`
- `zustand 5.0.12`, `radix-ui 1.4.3`, `class-variance-authority 0.7.x`, `clsx 2.x`
- `@stripe/react-stripe-js 5.6.1` + `@stripe/stripe-js`
- `vitest 3.x` — replaces Jest for Vite-native testing

---

## Feature Table Stakes

All table stakes from FEATURES.md are covered by the spec. Key behaviors to enforce per service:

### Auth / Identity
- PKCE flow via `keycloak-js` direct (NOT proxied through YARP)
- `tenant_id` custom claim must be present on every token — verify with integration test at registration
- HaveIBeenPwned k-anonymity check on password at registration
- Forgot-password and token-refresh endpoints required before any downstream service is testable

### Multi-Tenancy
- EF global query filter on all `TenantEntity`-derived tables — `WHERE TenantId = @currentTenantId`
- Composite indexes: `(TenantId, LookupColumn)` on every tenant-scoped lookup — not just single-column indexes
- Unique constraints must also be tenant-scoped: `HasIndex(x => new { x.TenantId, x.Email }).IsUnique()`
- `[AdminBypass]` guard required on every `IgnoreQueryFilters()` call — enforced via architecture test

### Billing
- Stripe webhook endpoint must bypass YARP JWT middleware (separate route, anonymous auth policy)
- Webhook idempotency table (`stripe_processed_events`) required before any webhook handler is written
- `cancel_at_period_end: true` must be handled separately from immediate cancellation
- Stripe test/live key separation enforced at startup (`sk_test_` prefix guard in production)

### Messaging
- MassTransit transactional outbox with EF Core required for all event publishers — not optional
- Every consumer must be idempotent (`INSERT ... ON CONFLICT DO NOTHING` pattern)
- Retry: `Interval(3, 5s)` + `UseDelayedRedelivery` with increasing intervals — dead-letter exchange required
- `MessageTenantContext` needed for all consumers that touch tenant-scoped data

### Email
- 6 Liquid templates: welcome, invite, reset-password, payment-failed, subscription-cancelled, trial-ending
- Backend switchable via `EMAIL_PROVIDER` env var (SendGrid / SMTP)
- Dead-letter queue on failure; retry 3x with exponential backoff

### Notable Gaps vs. Competitors (defer to v2+ unless easy wins)
- **High-value v1 additions:** 2FA enforcement toggle (Keycloak makes it nearly free), trial days remaining banner, tenant slug field on Tenant entity, plan `features: string[]` column for plan comparison UI
- **v2 scope:** Team invitation flow (biggest gap vs. competitors), user impersonation, GDPR data export/erasure, dunning/grace-period handling, subscription proration

---

## Architecture Notes

### Build Order (enforced by dependency direction)

```
Phase 1: SaaS.Common → SaaS.Contracts → SaaS.ServiceDefaults → SaaS.TestHelpers → Infra stack
Phase 2: Keycloak realm → Auth Service → API Gateway (YARP)
Phase 3: Tenant Service + User Service (parallel) → Gateway routes
Phase 4: Billing Service → Gateway Stripe webhook bypass route
Phase 5: Email Service + Admin Service (parallel)
Phase 6: React Frontend → Monitoring stack (Prometheus/Grafana/Jaeger)
Phase 7: CI/CD → Security hardening → End-to-end tests → Docs
```

Nothing in Phase 2+ can be meaningfully integration-tested without Phase 1. Nothing in Phase 3+ can produce a real token without Phase 2.

### Key Patterns

**YARP gateway:** Extracts `tenant_id` claim → injects `X-Tenant-Id` header. All downstream services read tenant context from this header only (never from request body). Keycloak token endpoint must be reachable directly from browser — do NOT proxy PKCE flows through YARP.

**Stripe webhook routing:** Route `/billing/webhooks/stripe` directly to BillingService with `AuthorizationPolicy: Anonymous` in YARP. No middleware must buffer the request body before it reaches `StripeClient.ConstructEvent()` — HMAC is computed over raw bytes.

**MassTransit outbox:** All services that publish domain events must use `AddEntityFrameworkOutbox<AppDbContext>` with `UsePostgres()` + `UseBusOutbox()`. Event publishing and DB write must be atomic.

**Admin BFF:** Refit clients to Tenant + User + Billing with Polly: 2 retries, circuit breaker (3 failures → 30s reset), 5s timeout per call, bulkhead 10 concurrent. Admin dashboard returns partial data on downstream failure — never throws.

**Multi-tenancy isolation:** Shared-DB with `TenantId UUID NOT NULL` discriminator. EF global query filter in `TenantDbContext`. Composite indexes on all tenant-scoped lookup columns. Tenant isolation integration tests are mandatory — not optional.

**Service-to-service auth:** HS256 JWT injected as env var for Admin BFF → downstream calls. Admin Service never forwards the end-user's JWT downstream.

### Dev/Prod Duality
Aspire AppHost injects connection strings in dev; Docker Compose sets them explicitly in prod. Maintain a mapping comment in `docker-compose.yml` showing which Aspire `WithReference` call corresponds to which env var. CI smoke-test must validate Docker Compose stack independently of Aspire.

---

## Top Pitfalls

CRITICAL items first, then HIGH severity. Full detail in `PITFALLS.md`.

### CRITICAL

**C1: EF query filter bypass via `IgnoreQueryFilters()`**
Any use outside the single `[AdminBypass]`-guarded code path is a tenant data leak. Create a separate `AdminDbContext` subclass with filters absent. Enforce with NetArchTest architecture test. Write tenant isolation integration tests before Phase 3 ships.

**C2: Keycloak realm export strips all secrets**
Client secrets, IdP credentials, and SMTP passwords are omitted from `kc.sh export` output — this is intentional Keycloak behavior. Treat the realm JSON as structural config only. All secrets must be injected via env vars and applied via Admin API at startup. Document explicitly in `/infra/keycloak/README.md`.

**C3: MassTransit retry storm on poison messages**
Without `UseDelayedRedelivery` + dead-letter exchange configuration, a single bad message monopolizes all consumer threads. Configure: `Interval(3, 5s)` inner retry + `Intervals(1m, 5m, 15m)` outer redelivery + `ConfigureDeadLetterExchange`. Set `PrefetchCount` appropriate to I/O-bound consumers.

**C4: Stripe webhook duplicate event processing**
Stripe delivers at-least-once. Without a `stripe_processed_events` idempotency table, slow responses cause retries that double-charge customers. Write the `event.id` in the same transaction as the state change; return 200 on duplicate key conflict.

**C5: Missing composite indexes on tenant-scoped tables**
EF global query filter adds `WHERE TenantId = @p0` at query time but does not add TenantId to existing indexes. Single-column indexes on Email, Slug, etc. cause full table scans at scale. Every `TenantEntity` lookup column needs `HasIndex(x => new { x.TenantId, x.Column })`.

**C6: YARP JWKS cache — stale keys after Keycloak key rotation**
Default `AutomaticRefreshInterval` is 24 hours. After realm import or key rotation, all JWT validation fails for up to 24 hours. Set `AutomaticRefreshInterval = 5 minutes` and `RefreshInterval = 1 minute` in JWT bearer options.

### HIGH (Significant but Recoverable)

**S1: `tenant_id` claim missing on first token after registration**
Attribute name case mismatch between Keycloak mapper (`TenantId`) and Admin API attribute key (`tenant_id`) is the most common cause. Test with `curl` + `jwt.io` before wiring the full flow. Add integration test asserting claim presence on `/register` response.

**S4: Stripe webhook body corrupted by YARP middleware**
Any middleware calling `Request.EnableBuffering()` invalidates the Stripe HMAC. Route the Stripe webhook directly with no body-reading middleware. Read `Request.Body` raw bytes in BillingService before any deserialization.

**S7: `ITenantContext` is null in MassTransit consumers**
`HttpTenantContext` reads from the HTTP request — which doesn't exist in a consumer. Implement `MessageTenantContext` that accepts `TenantId` from the message payload. Set it before any DB call in the consumer. Register `ITenantContext` as scoped.

**S9: React token refresh race condition**
Multiple concurrent components calling `keycloak.updateToken()` simultaneously exhaust single-use refresh tokens in Keycloak 24 (default config). Implement a singleton refresh promise in the Axios interceptor. Centralize all token refresh there — no per-component refresh calls.

**S2: Docker Compose `depends_on` does not wait for realm import**
Keycloak's `/health/ready` returns 200 before realm import completes. Use a custom healthcheck: `curl -sf http://localhost:8080/realms/saas/.well-known/openid-configuration`. Add `restart: on-failure` + `start_period: 60s` to dependent services.

---

## Roadmap Implications

The 7-phase build order from ARCHITECTURE.md maps cleanly to roadmap phases. Key recommendations for the roadmapper:

### Phase 1: Foundation (SaaS.Common, Contracts, ServiceDefaults, TestHelpers, Infra)
**Rationale:** Dependency bedrock — every subsequent service imports these. Build once, build right.
**Must include:** Composite `TenantId` indexes pattern established in `TenantDbContext`; `MessageTenantContext` implementation; MassTransit outbox configuration template; `FluentAssertions` pinned to `[7.0.0]`; Axios pinned to `1.14.0` in frontend bootstrap.
**Research flag:** Standard patterns — skip research-phase. EF Core global filters and Aspire ServiceDefaults are well-documented.

### Phase 2: Identity + Gateway (Keycloak realm, Auth Service, YARP)
**Rationale:** Every other service requires a valid JWT. Nothing can be integration-tested end-to-end until this phase is complete.
**Must include:** Realm export secrets strategy (no secrets in JSON); JWKS cache interval set to 5 minutes; Stripe webhook bypass route (even if Billing doesn't exist yet — stub the route); `tenant_id` claim integration test at registration.
**Research flag:** Needs careful implementation — YARP anonymous route config key changed between minor versions; verify `AuthorizationPolicy: Anonymous` syntax against YARP 2.3 docs.

### Phase 3: Core Domain Services (Tenant Service + User Service, parallel)
**Rationale:** Independent bounded contexts, no sync dependencies between them. Can be built in parallel.
**Must include:** Tenant isolation integration tests before phase closes; `ITenantContext` via header; `MessageTenantContext` wired to consumers.
**Research flag:** Standard patterns — skip research-phase.

### Phase 4: Billing (Billing Service + Gateway Stripe route)
**Rationale:** Depends on Tenant Service existing (SubscriptionCreated updates Tenant). Must revisit Gateway to add Stripe webhook bypass.
**Must include:** Idempotency table before any handler code; test/live key guard at startup; `cancel_at_period_end` vs immediate cancellation handling.
**Research flag:** Stripe test clock usage for integration tests — verify `Stripe.net 48.3.0` API for test clock attachment.

### Phase 5: Async Workers + Admin BFF (Email Service + Admin Service, parallel)
**Rationale:** Email is stateless and can consume events from any producer once RabbitMQ is wired. Admin Service requires all three domain services to exist.
**Must include:** Retry + delayed redelivery + dead-letter exchange on Email consumer; Admin BFF partial-data degradation pattern; Redis cache with short TTL on aggregated dashboard data.
**Research flag:** Standard patterns — skip research-phase.

### Phase 6: Frontend + Observability
**Rationale:** Frontend requires all backend services functional. Monitoring config requires services exposing `/metrics`.
**Must include:** Singleton token refresh promise in Axios interceptor; `keycloak-js` direct (not `@react-keycloak/web`); Tailwind v4 CSS-native config (no `tailwind.config.js`).
**Research flag:** Keycloak.js + React 18 Strict Mode initialization — verify double-invocation behavior with `keycloak.init()` before writing the context wrapper.

### Phase 7: Hardening (CI/CD, Security, Tests, Docs)
**Rationale:** CI/CD and observability config require stable service contracts. Security hardening review is a final gate.
**Must include:** Docker Compose smoke-test in CI (independent of Aspire); Aspire/Docker Compose mapping table in `docker-compose.yml`; `SECRETS.md` with test vs. live Stripe key documentation; tenant isolation tests explicitly asserting cross-tenant data isolation.
**Research flag:** Zero-downtime rolling deploy with Docker Compose — research exact `--no-deps` + health-check sequencing for the deploy workflow.

### Phase Ordering Rationale

- Phase 1 before everything: shared libraries are imported by all services; defects here ripple everywhere
- Phase 2 before Phase 3+: no integration test can produce a real JWT without Keycloak + Auth + Gateway
- Phase 3 before Phase 4: Billing's `SubscriptionCreatedEvent` consumer updates Tenant entity — Tenant Service must exist
- Phase 5 after Phase 3+4: Admin BFF's Refit clients need all three domain services; Email consumers need event producers
- Phase 6 last among features: Frontend is a consumer of everything — building it last maximizes stable API surface
- Phase 7 always last: CI/CD and hardening require stable, tested code to validate against

### Research Flags Summary

| Phase | Research Needed | Reason |
|-------|----------------|--------|
| Phase 2 | YES — YARP anonymous route config | Minor version config key changes |
| Phase 4 | YES — Stripe test clock in `Stripe.net 48.3.0` | API surface not verified |
| Phase 6 | YES — Keycloak.js + React 18 Strict Mode | Double-init behavior needs confirmation |
| Phase 7 | YES — Docker Compose rolling deploy sequencing | Non-trivial ops pattern |
| All others | No — standard, well-documented patterns | Skip research-phase |

---

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | All versions verified against live NuGet/npm registries on 2026-04-02 |
| Features | MEDIUM | Competitor comparisons from training data (August 2025 cutoff); web search unavailable |
| Architecture | HIGH | Stable APIs, well-documented patterns; no web search needed for established .NET/EF/MassTransit patterns |
| Pitfalls | HIGH | Training data covers all these failure modes extensively; most are structural/documented issues not version-specific |

**Overall confidence:** HIGH

### Gaps to Address During Planning

- **Team invitation flow** — largest gap vs. competitors; not in v1 spec but should be acknowledged as v2 priority in docs
- **Dunning / grace-period handling** — spec covers `payment_failed` webhook but not the retry window → suspension flow; clarify during Phase 4 planning
- **YARP anonymous route config key** — verify exact YAML/JSON syntax against YARP 2.3 release notes before Phase 2
- **Aspire/Docker Compose config parity** — no tooling enforces it; must be a manual process with CI smoke-test as backstop
- **Audit log retention strategy** — fire-and-forget audit middleware generates unbounded volume; PostgreSQL partitioning or Elasticsearch shipping strategy not specified; address in Phase 5

---

## Sources

### Primary (HIGH confidence — verified against live registries or official docs)
- [NuGet Registry](https://www.nuget.org) — all .NET package versions verified 2026-04-02
- [npm Registry](https://www.npmjs.com) — all frontend package versions verified 2026-04-02
- [Axios Supply Chain Compromise](https://www.microsoft.com/en-us/security/blog/2026/04/01/mitigating-the-axios-npm-supply-chain-compromise/) — Microsoft Security Blog
- [Axios Attribution](https://cloud.google.com/blog/topics/threat-intelligence/north-korea-threat-actor-targets-axios-npm-package) — Google Cloud Threat Intelligence
- [FluentAssertions v8 License Change](https://www.infoq.com/news/2025/01/fluent-assertions-v8-license/) — InfoQ
- [Vite 8.0 Release Blog](https://vite.dev/blog/announcing-vite8)

### Secondary (HIGH confidence — training data, stable documented behaviors)
- MassTransit transactional outbox with EF Core — official MassTransit docs
- EF Core global query filter behavior — official EF Core docs (unchanged since 3.x)
- Stripe webhook best practices — official Stripe docs (stable for years)
- Keycloak PKCE + React patterns — well-documented community patterns
- YARP routing and rate limiting — official YARP docs

### Tertiary (MEDIUM confidence — competitor comparisons from training data, pre-August 2025)
- Bullet Train, Jumpstart Pro, SaaS Pegasus, apptension SaaS Boilerplate feature sets

---

*Research completed: 2026-04-02*
*Ready for roadmap: yes*
