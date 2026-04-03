# SaaS.Platform

## What This Is

A production-ready, reusable SaaS boilerplate built on .NET 10 microservices and React 18. It provides the complete foundation — identity, multi-tenancy, billing, messaging, observability, and CI/CD — so any new SaaS product can be bootstrapped by forking this template and adding domain-specific business logic on top.

## Core Value

A developer should be able to clone this repo, run `make up`, and have a fully working multi-tenant SaaS backend with auth, billing, and a React frontend running locally within minutes.

## Requirements

### Validated

(None yet — ship to validate)

### Active

**Infrastructure & Dev Orchestration**
- [ ] Docker Compose stack with PostgreSQL, Redis, RabbitMQ, Keycloak, MinIO, Elasticsearch, Seq, Unleash — all with health checks
- [ ] .NET Aspire AppHost for local dev orchestration (service discovery, OTEL dashboard, injected connection strings)
- [ ] Monitoring stack: Prometheus, Grafana, Jaeger, OTEL Collector (docker-compose.monitoring.yml)
- [ ] Root Makefile with `up`, `down`, `up-monitoring`, `reset`, `logs` targets
- [ ] `.env.example` covering all secrets across all services

**Shared Kernel**
- [ ] `SaaS.ServiceDefaults` — Aspire-standard OTEL, health checks, resilience, service discovery
- [ ] `SaaS.Common` — `BaseEntity`, `TenantEntity`, `TenantDbContext` with EF global query filters, `ITenantContext`, `HttpTenantContext`, `GlobalExceptionHandler` (RFC 7807), domain exceptions, `PagedResult<T>`, security headers middleware, input sanitization middleware
- [ ] `SaaS.Contracts` — pure DTOs, event schemas (8 domain events), request/response types; no dependencies

**Keycloak Identity**
- [ ] Realm export JSON: `saas` realm with PKCE frontend client, confidential gateway client, 4 realm roles, `tenant_id` custom claim, Google + Microsoft IdP stubs, password policy
- [ ] Realm README: export instructions, tenant group management, secret rotation

**API Gateway (YARP)**
- [ ] JWT bearer auth against Keycloak, rate limiting (fixed/sliding/strict policies), `X-Tenant-Id` injection from token claim, `X-Correlation-Id` propagation, `X-User-Id` injection
- [ ] Routes for all 6 downstream services; per-cluster health check probes
- [ ] Multi-stage Dockerfile (non-root, health check)

**Auth Service**
- [ ] Keycloak Admin API client (Refit): user CRUD, group management, role assignment
- [ ] Endpoints: register, token, refresh, logout, forgot-password, me
- [ ] Registration triggers `UserCreatedEvent` + optional `TenantProvisionedEvent` via MassTransit
- [ ] FluentValidation including HaveIBeenPwned k-anonymity password breach check

**Tenant Service**
- [ ] `Tenant` aggregate (not tenant-scoped), `TenantSettings` owned entity, `TenantStatus` enum
- [ ] CRUD endpoints with role-based authorization; suspend/activate flow
- [ ] MassTransit consumers: `TenantProvisioned`, `SubscriptionCreated`, `SubscriptionCancelled`
- [ ] EF Core initial migration

**User Service**
- [ ] `User` entity (TenantEntity) with `UserPreferences`, avatar upload to MinIO (presigned URL, 5MB limit, jpg/png/webp)
- [ ] Cursor-based + page-based pagination; tenant-scoped CRUD; role management by tenant-admin
- [ ] MassTransit consumers: `UserCreated`, `UserDeleted`

**Billing Service (Stripe)**
- [ ] `Subscription`, `Invoice`, `Plan` entities; 3 seeded plans (Starter/Growth/Enterprise)
- [ ] Stripe customer + subscription lifecycle; Stripe Customer Portal session
- [ ] Webhook handler verifying `Stripe-Signature`; publishes domain events on subscription/invoice events
- [ ] `StripeService` wrapping SDK; `BillingController` with role-gated endpoints

**Email Service**
- [ ] Worker Service consuming `EmailRequestedEvent` via MassTransit
- [ ] 6 Liquid email templates (welcome, invite, reset-password, payment-failed, subscription-cancelled, trial-ending)
- [ ] SendGrid + SMTP (MailKit) backends switchable via `EMAIL_PROVIDER` env var
- [ ] Retry 3x with exponential backoff; dead-letter queue on failure

**Admin Service (BFF)**
- [ ] Aggregates data from Tenant, User, Billing services via Refit typed clients + Polly resilience
- [ ] Admin dashboard (MRR, tenant/user stats), tenant suspend/activate, cross-tenant user search
- [ ] Audit log entity + middleware (fire-and-forget, logs all mutating requests)
- [ ] Service-to-service JWT (HS256) for internal calls

**React Frontend**
- [ ] Vite + TypeScript + TanStack Query + TanStack Router; Keycloak PKCE auth via `@react-keycloak/web`
- [ ] Axios client with token injection, 401 retry, correlation ID capture
- [ ] Pages: Dashboard, Users (with invite), Tenant Settings, Billing (plan cards + Stripe Elements + Portal), Admin section
- [ ] Zustand stores, Radix UI primitives, Tailwind CSS with dark mode
- [ ] Nginx-served Docker image for production

**Observability**
- [ ] Prometheus scrape configs for all services + exporters; Grafana datasources + SaaS overview dashboard + alerting rules (5 alert rules)
- [ ] OTEL Collector routing traces → Jaeger, metrics → Prometheus, logs → Seq
- [ ] All .NET services expose `/metrics` (Prometheus scraping endpoint)
- [ ] Resource attributes: `service.name`, `service.version`, `deployment.environment`, `host.name`

**CI/CD (GitHub Actions)**
- [ ] `pr-check.yml`: lint, backend test matrix (5 services), frontend test, Docker build validation
- [ ] `deploy-staging.yml`: build → GHCR push → SSH deploy → migrations → health check → Slack notify
- [ ] `deploy-production.yml`: production environment gate, zero-downtime rolling deploy
- [ ] `_build-push.yml` reusable workflow; Dependabot for NuGet, npm, Docker, Actions
- [ ] `SECRETS.md` documenting all required GitHub secrets

**Security Hardening**
- [ ] Security response headers (HSTS, CSP, X-Frame-Options, etc.) + Server header removal
- [ ] CORS policy with `ALLOWED_ORIGINS` env var
- [ ] Input sanitization (max body size, path traversal rejection)
- [ ] `[AdminBypass]` guard on `IgnoreQueryFilters()` — super-admin only
- [ ] `SECURITY.md` covering auth flow, tenant isolation, secret rotation, incident response

**Testing**
- [ ] `SaaS.TestHelpers`: `TestWebApplicationFactory`, `DatabaseFixture` (TestContainers), `TestConstants`
- [ ] Per-service unit + integration test projects; MassTransit in-memory transport for tests
- [ ] Critical tenant isolation integration tests in UserService
- [ ] API Gateway integration tests (JWT, rate limiting, tenant header)
- [ ] xUnit + FluentAssertions + Moq + Bogus + Testcontainers

**Documentation**
- [ ] Root `README.md` with quick-start, architecture diagram reference, service map
- [ ] `/infra/keycloak/README.md` — realm export, tenant group management, secret rotation
- [ ] `/docs/SECURITY.md` — auth flow, tenant isolation guarantees, incident response
- [ ] Swagger/OpenAPI on all .NET services (`/swagger` in dev)
- [ ] `/infra/github-actions/SECRETS.md`

### Out of Scope

- Cloud-managed services (AWS RDS, Azure Service Bus, GCP Cloud SQL) — use Docker-hosted services matching production parity
- Kubernetes / Helm charts — Docker Compose is the production deployment target for this boilerplate
- Multi-region or HA clustering — single VPS deployment
- Domain-specific business logic — this is infrastructure/plumbing only; product logic lives in forks
- Mobile apps (iOS/Android) — web frontend only
- GraphQL API — REST only; GraphQL can be added in a fork
- Per-tenant database isolation — shared-DB with discriminator columns is the chosen strategy

## Context

The guide (`saas-boilerplate-guide.md` in the repo root) contains precise Claude Code implementation prompts for each phase. This is the authoritative spec for what to build — the REQUIREMENTS.md and ROADMAP.md are derived from it.

**Namespace prefix**: `SaaS` (e.g., `SaaS.Common`, `SaaS.ApiGateway`, `SaaS.TenantService`)
**Solution structure**: Monorepo with `/services`, `/shared`, `/frontend`, `/aspire`, `/infra`
**Dev entry point**: `dotnet run --project aspire/SaaS.AppHost` (Aspire dashboard at :15888)
**Prod entry point**: `make up` (Docker Compose)

## Constraints

- **Tech Stack**: .NET 10 + React 18 + Keycloak 24 + .NET Aspire 9 — no substitutions in v1; guide choices are deliberate
- **Multi-tenancy**: Shared-DB with `TenantId` discriminator + EF global query filters — per-tenant DB is out of scope
- **Identity**: Keycloak only — no Auth0, Cognito, or custom JWT issuer
- **Messaging**: RabbitMQ + MassTransit — no Azure Service Bus, AWS SQS, or direct HTTP calls between services
- **Deployment**: Docker Compose on Linux VPS — not Kubernetes, not managed cloud containers
- **Testing**: Full test suite is v1 scope — not optional; tenant isolation tests are critical

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Shared-DB multi-tenancy (discriminator column) | Simpler operations, no per-tenant migration overhead; EF global filters enforce isolation automatically | — Pending |
| YARP as API Gateway | Native .NET, minimal footprint, built-in config-driven routing — avoids running a separate process (Nginx/Traefik) for routing in .NET services | — Pending |
| .NET Aspire for dev orchestration | Eliminates manual connection string management, provides unified OTEL dashboard, health checks, service discovery in dev | — Pending |
| MassTransit over direct HTTP between services | Decouples services, enables retry/dead-letter, prevents cascading failures | — Pending |
| Worker Service for email (not Web API) | Email is pure async consumer — no HTTP surface needed; reduces attack surface | — Pending |
| Admin Service as BFF (no own DB except audit) | Aggregates from source-of-truth services; avoids data duplication and sync bugs | — Pending |
| Refit for typed HTTP clients | Compile-time checked API contracts, Polly integration, eliminates boilerplate HttpClient code | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd:transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd:complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

## Current Milestone: v1.0 SaaS Boilerplate Foundation

**Goal:** Build a production-ready, forkable SaaS boilerplate covering identity, multi-tenancy, billing, messaging, observability, and CI/CD so any developer can clone, run `make up`, and have a fully working multi-tenant SaaS platform running locally within minutes.

**Target features:**
- Infrastructure & Dev Orchestration (Docker Compose, .NET Aspire, monitoring stack)
- Shared Kernel (ServiceDefaults, Common, Contracts)
- Keycloak Identity (realm config, PKCE client, IdP stubs)
- API Gateway YARP (JWT auth, rate limiting, tenant injection)
- Auth Service (Keycloak Admin API, registration, MassTransit events)
- Tenant Service (CRUD, suspend/activate, event consumers)
- User Service (cursor pagination, avatar upload to MinIO)
- Billing Service (Stripe — subscriptions, webhooks, Customer Portal)
- Email Service (Worker Service, 6 Liquid templates, SendGrid + SMTP)
- Admin Service BFF (aggregated dashboard, audit log)
- React Frontend (Vite + TanStack + Keycloak PKCE, Stripe Elements, Zustand)
- Observability (Prometheus, Grafana, Jaeger, OTEL Collector)
- CI/CD GitHub Actions (PR check, staging deploy, production deploy)
- Security Hardening (headers, CORS, input sanitization)
- Testing (TestContainers, tenant isolation tests, API Gateway tests)
- Documentation (README, SECURITY.md, Swagger)

---
*Last updated: 2026-04-02 after milestone v1.0 started*
