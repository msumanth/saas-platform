# Requirements: SaaS.Platform

**Defined:** 2026-04-03
**Core Value:** A developer should be able to clone this repo, run `make up`, and have a fully working multi-tenant SaaS backend with auth, billing, and a React frontend running locally within minutes.

## v1 Requirements

### Infrastructure & Dev Orchestration

- [ ] **INFRA-01**: Developer can run `make up` and have Docker Compose stack (PostgreSQL, Redis, RabbitMQ, Keycloak, MinIO, Elasticsearch, Seq, Unleash) running with health checks within minutes
- [ ] **INFRA-02**: Developer can run `dotnet run --project aspire/SaaS.AppHost` and have .NET Aspire dev orchestration active with service discovery, OTEL dashboard, and injected connection strings
- [ ] **INFRA-03**: Developer can run `make up-monitoring` and have Prometheus, Grafana, Jaeger, and OTEL Collector running alongside the app stack
- [ ] **INFRA-04**: Developer can use `make down`, `make reset`, and `make logs` targets to manage the local stack
- [ ] **INFRA-05**: Developer has a `.env.example` covering all secrets across all services with documentation for each value

### Shared Kernel

- [ ] **KERN-01**: All services can register standard OTEL, health checks, resilience, and service discovery by adding `SaaS.ServiceDefaults` (Aspire-standard)
- [ ] **KERN-02**: All domain services can inherit from `BaseEntity` and `TenantEntity` in `SaaS.Common` with automatic tenant isolation via EF Core global query filters
- [ ] **KERN-03**: All services share a `TenantDbContext` with global query filters for `TenantEntity` types, `ITenantContext`, and `HttpTenantContext` for resolving current tenant
- [ ] **KERN-04**: All services return structured error responses (RFC 7807 ProblemDetails) via shared `GlobalExceptionHandler` and domain exception base classes
- [ ] **KERN-05**: All services have access to `PagedResult<T>`, security headers middleware, and input sanitization middleware from `SaaS.Common`
- [ ] **KERN-06**: All inter-service communication uses typed DTOs and event schemas from `SaaS.Contracts` (no dependencies on other service projects)

### Keycloak Identity

- [ ] **KCLO-01**: Developer can import the `saas` realm export JSON into Keycloak and get a working identity provider with PKCE frontend client, confidential gateway client, and 4 realm roles
- [ ] **KCLO-02**: Keycloak realm issues tokens with a `tenant_id` custom claim populated from user group membership
- [ ] **KCLO-03**: Keycloak realm has Google and Microsoft IdP stubs configured (disabled by default, ready to enable with credentials)
- [ ] **KCLO-04**: Keycloak realm has a password policy configured (length, complexity, breach-check compatible)
- [ ] **KCLO-05**: Developer can follow the realm README to export realm changes, manage tenant groups, and rotate secrets

### API Gateway (YARP)

- [ ] **GTWY-01**: All client requests route through the YARP gateway which validates JWT bearer tokens against Keycloak
- [ ] **GTWY-02**: Gateway enforces rate limiting with fixed, sliding, and strict policies per route
- [ ] **GTWY-03**: Gateway injects `X-Tenant-Id` header from the JWT `tenant_id` claim on all downstream requests
- [ ] **GTWY-04**: Gateway propagates `X-Correlation-Id` and injects `X-User-Id` from token on all downstream requests
- [ ] **GTWY-05**: Gateway routes to all 6 downstream services with per-cluster health check probes
- [ ] **GTWY-06**: Gateway runs as a non-root multi-stage Docker image with a health check endpoint

### Auth Service

- [ ] **AUTH-01**: Developer can register a new user via `POST /auth/register` which creates the user in Keycloak and publishes a `UserCreatedEvent`
- [ ] **AUTH-02**: Registered user can obtain a JWT via `POST /auth/token` (Keycloak token exchange)
- [ ] **AUTH-03**: Authenticated user can refresh their token via `POST /auth/refresh`
- [ ] **AUTH-04**: Authenticated user can log out via `POST /auth/logout`
- [ ] **AUTH-05**: User can initiate password reset via `POST /auth/forgot-password` (triggers Keycloak reset email)
- [ ] **AUTH-06**: Authenticated user can retrieve their profile via `GET /auth/me`
- [ ] **AUTH-07**: Registration validates passwords against HaveIBeenPwned k-anonymity API and rejects breached passwords
- [ ] **AUTH-08**: New tenant registration optionally publishes a `TenantProvisionedEvent` via MassTransit

### Tenant Service

- [ ] **TNNT-01**: Admin can create, read, update, and delete tenants via CRUD endpoints with role-based authorization
- [ ] **TNNT-02**: Admin can suspend and reactivate a tenant, changing its `TenantStatus` and triggering downstream effects
- [ ] **TNNT-03**: Tenant Service processes `TenantProvisioned`, `SubscriptionCreated`, and `SubscriptionCancelled` events from MassTransit to keep tenant state consistent
- [ ] **TNNT-04**: Tenant aggregate has an owned `TenantSettings` entity for per-tenant configuration
- [ ] **TNNT-05**: Tenant Service has an EF Core initial migration applied on startup

### User Service

- [ ] **USER-01**: Authenticated user can retrieve, update, and delete their own profile within their tenant (tenant-scoped CRUD)
- [ ] **USER-02**: Tenant admin can list users with both cursor-based and page-based pagination
- [ ] **USER-03**: Authenticated user can upload a profile avatar to MinIO via presigned URL (5MB limit, jpg/png/webp only)
- [ ] **USER-04**: Tenant admin can assign and revoke roles for users within their tenant
- [ ] **USER-05**: User Service processes `UserCreated` and `UserDeleted` events from MassTransit

### Billing Service (Stripe)

- [ ] **BILL-01**: User can view available subscription plans (Starter, Growth, Enterprise) with pricing
- [ ] **BILL-02**: User can subscribe to a plan, creating a Stripe Customer and Subscription
- [ ] **BILL-03**: User can access the Stripe Customer Portal to manage their subscription (upgrade, downgrade, cancel)
- [ ] **BILL-04**: Billing Service handles Stripe webhook events with signature verification (`Stripe-Signature`) for subscription and invoice lifecycle events
- [ ] **BILL-05**: Billing Service publishes domain events (`SubscriptionCreated`, `SubscriptionCancelled`, `InvoicePaid`, `InvoicePaymentFailed`) via MassTransit when Stripe webhook events are received
- [ ] **BILL-06**: Admin can view subscription and invoice status for any tenant via role-gated endpoints

### Email Service

- [ ] **MAIL-01**: Email Service sends transactional emails by consuming `EmailRequestedEvent` from MassTransit (not via direct HTTP calls)
- [ ] **MAIL-02**: Email Service sends welcome, invite, reset-password, payment-failed, subscription-cancelled, and trial-ending emails using Liquid templates
- [ ] **MAIL-03**: Developer can switch between SendGrid and SMTP (MailKit) backends via `EMAIL_PROVIDER` environment variable without code changes
- [ ] **MAIL-04**: Failed email sends are retried 3 times with exponential backoff; undeliverable messages go to a dead-letter queue

### Admin Service (BFF)

- [ ] **ADMN-01**: Admin can view a dashboard with MRR, active tenant count, and user count aggregated from Tenant, User, and Billing services
- [ ] **ADMN-02**: Admin can suspend or activate any tenant via the Admin Service (delegating to Tenant Service)
- [ ] **ADMN-03**: Admin can search for users across tenants
- [ ] **ADMN-04**: All mutating requests to the Admin Service are recorded in an audit log (fire-and-forget, non-blocking)
- [ ] **ADMN-05**: Admin Service calls downstream services using service-to-service HS256 JWT (not user JWT)

### React Frontend

- [ ] **FRNT-01**: User can log in and log out via Keycloak PKCE flow (using `keycloak-js` directly with custom React context — not `@react-keycloak/web`)
- [ ] **FRNT-02**: Authenticated user can view a dashboard with their tenant's key metrics
- [ ] **FRNT-03**: Tenant admin can view, invite, and manage users on the Users page
- [ ] **FRNT-04**: Tenant admin can view and manage tenant settings on the Tenant Settings page
- [ ] **FRNT-05**: User can view available plans, subscribe via Stripe Elements, and access the Stripe Customer Portal from the Billing page
- [ ] **FRNT-06**: Super admin can access the Admin section with cross-tenant visibility
- [ ] **FRNT-07**: All API calls use an Axios client (pinned to `1.14.0`) with automatic token injection, 401 retry, and correlation ID capture
- [ ] **FRNT-08**: Frontend ships as a production-ready Nginx-served Docker image

### Observability

- [ ] **OBS-01**: All .NET services export metrics at `/metrics` in Prometheus format via OTEL Prometheus exporter
- [ ] **OBS-02**: Prometheus scrapes all services and exporters; Grafana has a SaaS overview dashboard with 5 alerting rules pre-configured
- [ ] **OBS-03**: OTEL Collector routes traces to Jaeger, metrics to Prometheus, and logs to Seq
- [ ] **OBS-04**: All services set OTEL resource attributes: `service.name`, `service.version`, `deployment.environment`, `host.name`

### CI/CD (GitHub Actions)

- [ ] **CICD-01**: Pull requests trigger `pr-check.yml` running lint, backend test matrix (5 services), frontend tests, and Docker build validation
- [ ] **CICD-02**: Merges to main trigger `deploy-staging.yml`: build → GHCR push → SSH deploy → migrations → health check → Slack notify
- [ ] **CICD-03**: Production deploys use `deploy-production.yml` with an environment gate and zero-downtime rolling deploy
- [ ] **CICD-04**: A reusable `_build-push.yml` workflow is shared across staging and production pipelines
- [ ] **CICD-05**: Dependabot is configured for NuGet, npm, Docker, and Actions dependency updates

### Security Hardening

- [ ] **SECU-01**: All HTTP responses include security headers (HSTS, CSP, X-Frame-Options, X-Content-Type-Options) and remove the `Server` header
- [ ] **SECU-02**: CORS policy allows only origins listed in the `ALLOWED_ORIGINS` environment variable
- [ ] **SECU-03**: All services reject requests with bodies exceeding the size limit and paths containing traversal sequences via shared input sanitization middleware
- [ ] **SECU-04**: `[AdminBypass]` attribute guards all `IgnoreQueryFilters()` usage — only super-admin can bypass tenant filters
- [ ] **SECU-05**: `SECURITY.md` documents the auth flow, tenant isolation guarantees, secret rotation procedure, and incident response steps

### Testing

- [ ] **TEST-01**: `SaaS.TestHelpers` provides `TestWebApplicationFactory`, `DatabaseFixture` (TestContainers with PostgreSQL), and `TestConstants` shared across all test projects
- [ ] **TEST-02**: Each service has a unit test project and an integration test project; MassTransit uses in-memory transport in tests
- [ ] **TEST-03**: User Service integration tests prove tenant isolation — a user in Tenant A cannot read, update, or delete data from Tenant B
- [ ] **TEST-04**: API Gateway integration tests cover JWT validation, rate limiting enforcement, and tenant header injection
- [ ] **TEST-05**: Test suite uses xUnit + FluentAssertions (pinned to `[7.0.0]`) + Moq + Bogus + TestContainers

### Documentation

- [ ] **DOCS-01**: Root `README.md` includes quickstart (clone → `make up` → access), architecture diagram reference, and service map
- [ ] **DOCS-02**: All .NET services expose Swagger UI at `/swagger` in development
- [ ] **DOCS-03**: `/infra/keycloak/README.md` documents realm export procedure, tenant group management, and secret rotation
- [ ] **DOCS-04**: `/docs/SECURITY.md` covers auth flow, tenant isolation guarantees, and incident response
- [ ] **DOCS-05**: `/infra/github-actions/SECRETS.md` documents all required GitHub repository secrets

## v2 Requirements

### Deferred Features

- **V2-01**: Team invitation flow (invite user to tenant via email link)
- **V2-02**: User impersonation for support/debugging by super-admin
- **V2-03**: Per-tenant feature flag configuration via Unleash admin UI integration
- **V2-04**: In-app notifications (real-time via WebSockets or SSE)
- **V2-05**: OAuth2 social login activation (Google, Microsoft IdPs — stubs exist in Keycloak, need activation flow)
- **V2-06**: Dunning / grace period flow for failed payments before subscription cancellation
- **V2-07**: Audit log retention policy and export endpoint

## Out of Scope

| Feature | Reason |
|---------|--------|
| Per-tenant database isolation | Adds migration complexity; shared-DB with discriminator covers 95% of SaaS use cases at launch |
| Kubernetes / Helm charts | Docker Compose targets the indie hacker / small team audience; pre-K8s scale |
| GraphQL API | REST + BFF pattern covers all use cases; GraphQL doubles API surface area |
| Mobile apps (iOS/Android) | Web-first; mobile is a fork concern |
| Cloud-managed services (AWS RDS, Azure Service Bus, GCP) | Docker-hosted services maintain dev/prod parity without cloud vendor dependency |
| Multi-region / HA clustering | Single VPS is the correct starting point; HA is a fork concern |
| Custom JWT issuer | Keycloak is battle-tested; maintaining a custom issuer is a security liability |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| INFRA-01–05 | Phase 1 | Pending |
| KERN-01–06 | Phase 1 | Pending |
| KCLO-01–05 | Phase 2 | Pending |
| GTWY-01–06 | Phase 2 | Pending |
| AUTH-01–08 | Phase 2 | Pending |
| TNNT-01–05 | Phase 3 | Pending |
| USER-01–05 | Phase 3 | Pending |
| BILL-01–06 | Phase 4 | Pending |
| MAIL-01–04 | Phase 5 | Pending |
| ADMN-01–05 | Phase 5 | Pending |
| FRNT-01–08 | Phase 6 | Pending |
| OBS-01–04 | Phase 6 | Pending |
| CICD-01–05 | Phase 7 | Pending |
| SECU-01–05 | Phase 7 | Pending |
| TEST-01–05 | Phase 7 | Pending |
| DOCS-01–05 | Phase 7 | Pending |

**Coverage:**
- v1 requirements: 66 total
- Mapped to phases: 66
- Unmapped: 0 ✓

---
*Requirements defined: 2026-04-03*
*Last updated: 2026-04-03 after initial definition*
