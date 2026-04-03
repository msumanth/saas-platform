# SaaS Application Development Boilerplate
## Implementation Guide for Claude Code

> **How to use this guide with Claude Code**: Each section contains precise implementation prompts you can paste directly into Claude Code. Work through phases sequentially. Each phase builds on the previous one.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Repository & Solution Structure](#2-repository--solution-structure)
3. [Phase 1 — Infrastructure & Docker](#3-phase-1--infrastructure--docker)
4. [Phase 2 — Keycloak Identity](#4-phase-2--keycloak-identity)
5. [Phase 3 — API Gateway](#5-phase-3--api-gateway)
6. [Phase 4 — Shared Kernel](#6-phase-4--shared-kernel)
7. [Phase 4b — .NET Aspire AppHost](#7-phase-4b--net-aspire-apphost)
8. [Phase 5 — Auth Service](#8-phase-5--auth-service)
8. [Phase 6 — Tenant Service](#8-phase-6--tenant-service)
9. [Phase 7 — User Service](#9-phase-7--user-service)
10. [Phase 8 — Billing Service (Stripe)](#10-phase-8--billing-service-stripe)
11. [Phase 9 — Email Service](#11-phase-9--email-service)
12. [Phase 10 — Admin Service](#12-phase-10--admin-service)
13. [Phase 11 — React Frontend](#13-phase-11--react-frontend)
14. [Phase 12 — OpenTelemetry & Observability](#14-phase-12--opentelemetry--observability)
15. [Phase 13 — CI/CD Pipeline](#15-phase-13--cicd-pipeline)
16. [Phase 14 — Security Hardening](#16-phase-14--security-hardening)
17. [Environment Variables Reference](#17-environment-variables-reference)
18. [Testing Strategy](#18-testing-strategy)

---

## 1. Architecture Overview

### Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + TypeScript + Vite + TanStack Query |
| API Gateway | .NET 10 + YARP (Yet Another Reverse Proxy) |
| Microservices | .NET 10 Web API (per service) |
| Identity | Keycloak 24 (OAuth2 / OIDC / SAML) |
| ORM | Entity Framework Core 10 + PostgreSQL |
| Orchestration (dev) | .NET Aspire 9 (AppHost + ServiceDefaults) |
| Messaging | RabbitMQ + MassTransit 8 |
| Caching | Redis 7 + StackExchange.Redis |
| Object Storage | MinIO (S3-compatible) |
| Search / Logs | Elasticsearch 8 |
| Observability | OpenTelemetry + Prometheus + Grafana + Jaeger + Seq |
| Payments | Stripe .NET SDK |
| Email | SendGrid / Mailkit + FluentEmail |
| Reverse Proxy | Nginx (prod) / Traefik (dev) |
| Containers | Docker + Docker Compose |
| CI/CD | GitHub Actions |
| Rate Limiting | Built-in `Microsoft.AspNetCore.RateLimiting` (since .NET 7) |
| Feature Flags | Unleash (self-hosted) |

### Multi-tenancy Strategy

Use **shared database, tenant-discriminator column** approach:
- Every entity inherits from `TenantEntity` which has `TenantId` (Guid)
- EF Core global query filters enforce tenant isolation automatically
- Keycloak realm groups map to tenants
- API Gateway injects `X-Tenant-Id` header after token validation

---

## 2. Repository & Solution Structure

### Claude Code Prompt — Scaffold Repository

```
Create a monorepo with the following structure. Use the exact folder names shown.
Do not add any code yet — just create the directory tree, .gitignore, .editorconfig,
global.json (pinned to .NET 10), and a root README.md stub.

/saas-boilerplate
  /frontend                         <- React SPA
  /services
    /api-gateway                    <- YARP gateway (.NET 10)
    /auth-service                   <- Auth + Keycloak adapter (.NET 10)
    /tenant-service                 <- Multi-tenancy management (.NET 10)
    /user-service                   <- User CRUD + profiles (.NET 10)
    /billing-service                <- Stripe subscriptions (.NET 10)
    /email-service                  <- Transactional email (.NET 10)
    /admin-service                  <- Admin dashboard BFF (.NET 10)
  /shared
    /SaaS.Contracts                 <- DTOs + event schemas (NuGet package)
    /SaaS.Common                    <- Shared middleware, EF base classes
    /SaaS.ServiceDefaults           <- .NET Aspire ServiceDefaults (OTEL, health checks, resilience)
  /aspire
    /SaaS.AppHost                   <- .NET Aspire AppHost (dev orchestration of all services + infra)
  /infra
    /docker                         <- docker-compose files
    /nginx                          <- nginx.conf + certs
    /keycloak                       <- realm-export.json + themes
    /monitoring                     <- Prometheus + Grafana configs
    /github-actions                 <- Reusable workflow fragments

.gitignore          <- covers .NET, Node, Docker, JetBrains, VS, VS Code
.editorconfig       <- 4-space indent for C#, 2-space for TS/JSON/YAML
global.json         <- "sdk": { "version": "10.0.100", "rollForward": "latestMinor" }
                       Also ensure the Aspire workload is installed: dotnet workload install aspire
README.md
```

---

## 3. Phase 1 — Infrastructure & Docker

### Claude Code Prompt — Docker Compose Stack

```
In /infra/docker, create the following files:

1. docker-compose.yml          <- Core infrastructure services only (no app services yet)
2. docker-compose.override.yml <- Dev overrides (volume mounts, debug ports)
3. docker-compose.monitoring.yml <- Prometheus, Grafana, Jaeger, Seq

docker-compose.yml must include these services with health checks on all of them:
  - postgres:16-alpine
      env: POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB
      volume: postgres_data
      healthcheck: pg_isready
  - redis:7-alpine
      volume: redis_data
      healthcheck: redis-cli ping
  - rabbitmq:3.13-management-alpine
      env: RABBITMQ_DEFAULT_USER, RABBITMQ_DEFAULT_PASS
      ports: 5672, 15672 (management UI)
      volume: rabbitmq_data
      healthcheck: rabbitmq-diagnostics -q ping
  - keycloak:24.0 (quay.io/keycloak/keycloak:24.0)
      command: start-dev --import-realm
      env: KC_DB=postgres, KC_DB_URL, KC_DB_USERNAME, KC_DB_PASSWORD,
           KEYCLOAK_ADMIN, KEYCLOAK_ADMIN_PASSWORD
      volume: mount /infra/keycloak/realm-export.json to /opt/keycloak/data/import/realm-export.json
      depends_on: postgres (healthy)
      healthcheck: curl -f http://localhost:8080/health/ready
  - minio:latest (minio/minio)
      command: server /data --console-address ":9001"
      env: MINIO_ROOT_USER, MINIO_ROOT_PASSWORD
      ports: 9000, 9001
      volume: minio_data
  - elasticsearch:8.13.0
      env: discovery.type=single-node, xpack.security.enabled=false
      volume: es_data
  - seq:latest (datalust/seq)
      env: ACCEPT_EULA=Y
      port: 5341 (ingestion), 5342 (UI)
  - unleash:latest (unleashorg/unleash-server)
      env: DATABASE_URL (postgres), INIT_FRONTEND_API_TOKENS
      depends_on: postgres

docker-compose.monitoring.yml:
  - prometheus:v2.51.0
      volume: mount /infra/monitoring/prometheus.yml
  - grafana:10.4.0
      env: GF_SECURITY_ADMIN_PASSWORD
      volume: grafana_data, mount /infra/monitoring/grafana/provisioning
  - jaeger:all-in-one (jaegertracing/all-in-one:1.57)
      ports: 4317 (OTLP gRPC), 16686 (UI)

All services share a network named: saas_network
Use an .env file at /infra/docker/.env for all secrets — provide a .env.example with placeholder values.
Add a Makefile at the repo root with targets: up, down, up-monitoring, reset, logs.
```

### Makefile targets reference

```makefile
# Generated targets — include in Makefile prompt above
up:           docker compose -f infra/docker/docker-compose.yml up -d
down:         docker compose -f infra/docker/docker-compose.yml down
up-monitoring: docker compose -f infra/docker/docker-compose.monitoring.yml up -d
reset:        down + docker volume prune -f + up
logs:         docker compose -f infra/docker/docker-compose.yml logs -f
```

---

## 4. Phase 2 — Keycloak Identity

### Claude Code Prompt — Keycloak Realm Configuration

```
Create /infra/keycloak/realm-export.json — a Keycloak realm configuration file
for a realm named "saas" with the following setup:

Realm settings:
  - enabled: true
  - registrationAllowed: true
  - loginWithEmailAllowed: true
  - duplicateEmailsAllowed: false
  - resetPasswordAllowed: true
  - editUsernameAllowed: false
  - accessTokenLifespan: 300 (5 minutes)
  - refreshTokenMaxReuse: 0
  - ssoSessionMaxLifespan: 36000 (10 hours)

Clients:
  1. "saas-frontend" (public client, PKCE)
     - rootUrl: http://localhost:5173
     - redirectUris: ["http://localhost:5173/*"]
     - webOrigins: ["http://localhost:5173"]
     - standardFlowEnabled: true
     - directAccessGrantsEnabled: false
  2. "saas-api-gateway" (confidential client)
     - serviceAccountsEnabled: true
     - authorizationServicesEnabled: true

Roles (realm-level):
  - super-admin
  - tenant-admin
  - tenant-member
  - billing-admin

Client scopes:
  - "tenant_id" (custom claim mapped from user attribute "tenant_id")
  - "roles" (include realm roles in token)

Groups:
  - /tenants (parent group for all tenant sub-groups)

Identity providers (stubs — leave clientId/Secret empty):
  - Google (oidc)
  - Microsoft (microsoft identity platform)

Password policy:
  length(12) and upperCase(1) and digits(1) and specialChars(1) and notUsername

Also create /infra/keycloak/README.md explaining:
  - How to export an updated realm: docker exec keycloak /opt/keycloak/bin/kc.sh export --realm saas --file /tmp/realm-export.json
  - How to create a tenant group via Keycloak admin API
  - How to assign tenant_id attribute to a user
  - How to rotate the saas-api-gateway client secret
```

---

## 5. Phase 3 — API Gateway

### Claude Code Prompt — YARP Gateway

```
Create a .NET 10 Web API project at /services/api-gateway named SaaS.ApiGateway.
Add a project reference to /shared/SaaS.ServiceDefaults.

Add NuGet packages:
  - Yarp.ReverseProxy (latest stable)
  - Microsoft.AspNetCore.Authentication.JwtBearer
  - Microsoft.AspNetCore.RateLimiting (built-in, no package needed)
  - Serilog.AspNetCore + Serilog.Sinks.OpenTelemetry

Implement the following:

1. Program.cs — wire up in this order:
   a. builder.AddServiceDefaults() — from SaaS.ServiceDefaults (registers OTEL, health checks, resilience)
   b. Serilog from configuration
   c. YARP reverse proxy from appsettings (AddReverseProxy().LoadFromConfig())
   d. JWT bearer auth pointing to Keycloak:
      Authority = http://keycloak:8080/realms/saas
      ValidateAudience = false (YARP validates downstream)
      RequireHttpsMetadata = false (dev only — make configurable via env)
   e. Rate limiting policies:
      - "fixed" policy: 100 req/min per IP (FixedWindowLimiter)
      - "sliding" policy: 500 req/5min per authenticated user (SlidingWindowLimiter, partition by sub claim)
      - "strict" policy: 10 req/min per IP for auth endpoints (FixedWindowLimiter)
   f. app.MapDefaultEndpoints() — from ServiceDefaults (maps /healthz, /healthz/ready, /metrics)
   g. YARP pipeline with middleware:
      - RequireAuthorization() on all routes except /auth/** and /health/**
      - Inject X-Tenant-Id header from token claim "tenant_id" before forwarding
      - Inject X-User-Id header from token sub claim
      - Inject X-Correlation-Id (generate if not present)
      - Strip Authorization header on internal routes (use service-to-service JWT instead)

2. appsettings.json — YARP routes config:
   ReverseProxy:
     Routes:
       auth-route:      match /auth/**    -> auth-cluster     (rate: "strict", no auth required)
       tenant-route:    match /tenants/** -> tenant-cluster   (rate: "sliding", auth required)
       user-route:      match /users/**   -> user-cluster     (rate: "sliding", auth required)
       billing-route:   match /billing/** -> billing-cluster  (rate: "sliding", auth required)
       email-route:     match /email/**   -> email-cluster    (rate: "fixed",   auth required)
       admin-route:     match /admin/**   -> admin-cluster    (rate: "fixed",   auth required, policy: "super-admin or tenant-admin")
     Clusters:
       Each cluster points to http://{service-name}:8080 (Docker service names)
       Add health check probes on /healthz/ready for each cluster

3. TenantMiddleware.cs — extracts tenant_id from JWT claims, validates it's a valid Guid,
   adds X-Tenant-Id header, returns 400 if missing on non-public routes.

4. CorrelationMiddleware.cs — reads X-Correlation-Id request header, generates a new Guid if
   absent, sets it on response headers and in Serilog LogContext.

5. Dockerfile — multi-stage build:
   FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
   FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
   Non-root user, EXPOSE 8080, health check via curl /healthz

6. appsettings.Development.json — overrides for local Docker Compose / Aspire-injected connection strings.
```

---

## 6. Phase 4 — Shared Kernel

### Claude Code Prompt — Shared Libraries

```
Create three class library projects under /shared:

=== Project 0: SaaS.ServiceDefaults ===
Target: .NET 10 class library — generated via: dotnet new aspire-servicedefaults -o SaaS.ServiceDefaults
This is the standard .NET Aspire ServiceDefaults project. It configures:
  - OpenTelemetry (tracing, metrics, logging) wired to the Aspire dashboard / OTLP exporter
  - Health checks (/healthz liveness, /healthz/ready readiness) via app.MapDefaultEndpoints()
  - HttpClient resilience via Microsoft.Extensions.Http.Resilience
  - Service discovery via Microsoft.Extensions.ServiceDiscovery
Every .NET service in this solution must call builder.AddServiceDefaults() and app.MapDefaultEndpoints().

=== Project 1: SaaS.Common ===
Target: .NET 10 class library

Implement these components:

1. BaseEntity.cs
   public abstract class BaseEntity
   {
     public Guid Id { get; init; } = Guid.NewGuid();
     public DateTimeOffset CreatedAt { get; init; } = DateTimeOffset.UtcNow;
     public DateTimeOffset? UpdatedAt { get; set; }
     public string CreatedBy { get; set; } = "system";
     public string? UpdatedBy { get; set; }
   }

2. TenantEntity.cs — inherits BaseEntity, adds:
   public Guid TenantId { get; set; }

3. TenantDbContext.cs (abstract, generic)
   - Constructor accepts ITenantContext (interface, below)
   - OnModelCreating: scans all entity types implementing TenantEntity,
     applies HasQueryFilter(e => e.TenantId == _tenantContext.TenantId)
     and HasIndex on TenantId for all tenant-scoped tables
   - Override SaveChangesAsync: auto-set CreatedBy/UpdatedBy from ITenantContext.UserId,
     auto-set UpdatedAt on modified entities

4. ITenantContext.cs (interface)
   Guid TenantId { get; }
   string UserId { get; }
   string? UserEmail { get; }
   IReadOnlyList<string> Roles { get; }

5. HttpTenantContext.cs — implements ITenantContext
   Reads X-Tenant-Id, X-User-Id headers + JWT claims from IHttpContextAccessor
   Throws UnauthorizedException if TenantId header missing

6. ServiceCollectionExtensions.cs
   AddTenantContext() — registers IHttpContextAccessor + HttpTenantContext as Scoped
   AddSharedSerilog() — JSON structured logging to stdout + Seq sink (env: SEQ_URL)
   Note: OpenTelemetry configuration is handled by SaaS.ServiceDefaults (AddServiceDefaults()).
         SaaS.Common may add EFCore and MassTransit instrumentation sources to the existing
         OTEL builder via IServiceCollection extension if those aren't covered by ServiceDefaults.

7. RateLimitPolicies.cs — static class with policy name constants

8. GlobalExceptionHandler.cs — IExceptionHandler implementation:
   Maps DomainException -> 400, UnauthorizedException -> 401,
   ForbiddenException -> 403, NotFoundException -> 404,
   ValidationException (FluentValidation) -> 422 with errors array,
   all others -> 500 with correlation ID.
   Returns RFC 7807 ProblemDetails JSON.

9. DomainException.cs, NotFoundException.cs, ForbiddenException.cs, UnauthorizedException.cs
   All inherit from Exception. DomainException has a Code (string) property.

10. PagedResult<T>.cs — generic wrapper:
    record PagedResult<T>(IReadOnlyList<T> Items, int Page, int PageSize, long Total)
    { int TotalPages => (int)Math.Ceiling((double)Total / PageSize); }

=== Project 2: SaaS.Contracts ===
Target: .NET 10 class library (no dependencies — pure DTOs and event schemas)

Create folders: /Events, /Dtos, /Requests, /Responses

Events (for MassTransit, use IEvent marker interface):
  - UserCreatedEvent         { UserId, TenantId, Email, Timestamp }
  - UserDeletedEvent         { UserId, TenantId, Timestamp }
  - TenantProvisionedEvent   { TenantId, PlanId, OwnerId, Timestamp }
  - TenantSuspendedEvent     { TenantId, Reason, Timestamp }
  - SubscriptionCreatedEvent { TenantId, StripeSubscriptionId, PlanId, Timestamp }
  - SubscriptionCancelledEvent { TenantId, StripeSubscriptionId, Reason, Timestamp }
  - InvoicePaidEvent         { TenantId, StripeInvoiceId, AmountCents, Timestamp }
  - EmailRequestedEvent      { To, Subject, TemplateName, TemplateData (Dictionary<string,string>), TenantId, Timestamp }

Dtos:
  - UserDto         { Id, Email, FirstName, LastName, Roles, TenantId, CreatedAt }
  - TenantDto       { Id, Name, PlanId, Status (enum: Active/Suspended/Trial), CreatedAt }
  - SubscriptionDto { Id, TenantId, PlanId, Status, CurrentPeriodEnd, CancelAtPeriodEnd }
  - PlanDto         { Id, Name, PriceMonthly, PriceYearly, Features (List<string>), StripePriceId }
```

---

## 7. Phase 4b — .NET Aspire AppHost

### Claude Code Prompt — Aspire AppHost

```
Create the .NET Aspire AppHost project at /aspire/SaaS.AppHost.

Run: dotnet new aspire-apphost -o SaaS.AppHost

Add project references to all service projects so the AppHost can orchestrate them.

In Program.cs, wire up all resources:

// Infrastructure resources (Aspire manages containers in dev)
var postgres   = builder.AddPostgres("postgres")
                        .WithPgAdmin()
                        .AddDatabase("tenantdb")
                        .AddDatabase("userdb")
                        .AddDatabase("billingdb")
                        .AddDatabase("auditdb");

var redis      = builder.AddRedis("redis").WithRedisCommander();
var rabbitmq   = builder.AddRabbitMQ("rabbitmq").WithManagementPlugin();

// Keycloak — use a container resource; mount realm-export.json
var keycloak   = builder.AddContainer("keycloak", "quay.io/keycloak/keycloak", "24.0")
                        .WithArgs("start-dev", "--import-realm")
                        .WithEnvironment("KC_DB", "dev-mem")  // dev: in-memory DB
                        .WithEnvironment("KEYCLOAK_ADMIN", "admin")
                        .WithEnvironment("KEYCLOAK_ADMIN_PASSWORD", "admin")
                        .WithBindMount("../../infra/keycloak/realm-export.json",
                                       "/opt/keycloak/data/import/realm-export.json", isReadOnly: true)
                        .WithHttpEndpoint(port: 8080, targetPort: 8080, name: "http");

// Application services — pass resource references so Aspire injects connection strings
var authService    = builder.AddProject<Projects.SaaS_AuthService>("auth-service")
                            .WithReference(rabbitmq);

var tenantService  = builder.AddProject<Projects.SaaS_TenantService>("tenant-service")
                            .WithReference(postgres.GetDatabase("tenantdb"))
                            .WithReference(rabbitmq);

var userService    = builder.AddProject<Projects.SaaS_UserService>("user-service")
                            .WithReference(postgres.GetDatabase("userdb"))
                            .WithReference(rabbitmq);

var billingService = builder.AddProject<Projects.SaaS_BillingService>("billing-service")
                            .WithReference(postgres.GetDatabase("billingdb"))
                            .WithReference(rabbitmq);

var emailService   = builder.AddProject<Projects.SaaS_EmailService>("email-service")
                            .WithReference(rabbitmq);

var adminService   = builder.AddProject<Projects.SaaS_AdminService>("admin-service")
                            .WithReference(postgres.GetDatabase("auditdb"))
                            .WithReference(tenantService)
                            .WithReference(userService)
                            .WithReference(billingService);

var apiGateway     = builder.AddProject<Projects.SaaS_ApiGateway>("api-gateway")
                            .WithReference(redis)
                            .WithReference(authService)
                            .WithReference(tenantService)
                            .WithReference(userService)
                            .WithReference(billingService)
                            .WithReference(emailService)
                            .WithReference(adminService);

builder.Build().Run();

Notes:
- Run with: dotnet run --project aspire/SaaS.AppHost
- The Aspire dashboard (http://localhost:15888) shows all services, logs, traces, and metrics.
- Connection strings are injected automatically via environment variables;
  each service uses builder.AddServiceDefaults() + the named AddNpgsqlDbContext("dbname") calls
  to pick them up — no manual connection string config needed in dev.
- For production, continue using Docker Compose (infra/docker/) with explicit env vars.
```

---

## 7. Phase 5 — Auth Service

### Claude Code Prompt — Auth Service

```
Create a .NET 10 Web API at /services/auth-service named SaaS.AuthService.
Add project references to SaaS.ServiceDefaults, SaaS.Common, and SaaS.Contracts.

NuGet packages:
  - Keycloak.AuthServices.Authentication
  - Keycloak.AuthServices.Authorization
  - Refit (for Keycloak Admin REST API calls)
  - FluentValidation.AspNetCore
  - MassTransit.RabbitMQ
  - Reference SaaS.Common and SaaS.Contracts projects

Implement:

1. KeycloakAdminClient.cs — Refit interface wrapping Keycloak Admin REST API:
   - GetUserByEmail(string realm, string email)
   - CreateUser(string realm, KeycloakUserRepresentation user)
   - UpdateUserAttributes(string realm, string userId, Dictionary<string,string> attributes)
   - AssignRealmRole(string realm, string userId, RoleRepresentation role)
   - CreateGroup(string realm, GroupRepresentation group)
   - AddUserToGroup(string realm, string userId, string groupId)
   - DeleteUser(string realm, string userId)
   - GetAccessToken() — client credentials grant for saas-api-gateway client

2. AuthController.cs — endpoints:
   POST /auth/register
     Body: { email, password, firstName, lastName, tenantName (optional, creates new tenant) }
     Logic:
       a. Validate with FluentValidation
       b. Create user in Keycloak via admin API
       c. If tenantName provided: publish TenantProvisionedEvent via MassTransit
       d. Assign tenant_id attribute to Keycloak user
       e. Publish UserCreatedEvent to MassTransit
       f. Return 201 with UserDto

   POST /auth/token
     Body: { email, password }
     Proxy to Keycloak token endpoint (grant_type=password) and return tokens
     Apply "strict" rate limit policy (via [EnableRateLimiting("strict")])

   POST /auth/refresh
     Body: { refreshToken }
     Proxy to Keycloak token endpoint (grant_type=refresh_token)

   POST /auth/logout
     Header: Authorization Bearer
     Revoke refresh token via Keycloak

   POST /auth/forgot-password
     Body: { email }
     Trigger Keycloak "execute-actions-email" with UPDATE_PASSWORD action

   GET /auth/me
     [Authorize] — decode JWT, return UserDto from claims

3. RegisterRequestValidator.cs — FluentValidation rules:
   - Email: not empty, valid email format
   - Password: min 12 chars, must contain uppercase, digit, special char
   - FirstName, LastName: not empty, max 100 chars
   - TenantName: optional, max 200 chars, no special chars

4. Program.cs:
   - builder.AddServiceDefaults() — from SaaS.ServiceDefaults
   - AddKeycloakWebApiAuthentication() from Keycloak.AuthServices
   - AddFluentValidationAutoValidation()
   - AddMassTransit(x => x.UsingRabbitMq(...)) — configure with retry policy (3 attempts, exponential backoff)
   - Register IKeycloakAdminClient via Refit with typed HttpClient
   - AddSharedSerilog()
   - AddGlobalExceptionHandler()
   - app.MapDefaultEndpoints() — from ServiceDefaults (liveness + readiness + metrics)

5. Dockerfile — same multi-stage pattern as gateway (sdk:10.0 / aspnet:10.0).
```

---

## 8. Phase 6 — Tenant Service

### Claude Code Prompt — Tenant Service

```
Create a .NET 10 Web API at /services/tenant-service named SaaS.TenantService.
Add project references to SaaS.ServiceDefaults, SaaS.Common, and SaaS.Contracts.

NuGet packages:
  - Microsoft.EntityFrameworkCore.Design
  - Npgsql.EntityFrameworkCore.PostgreSQL
  - MassTransit.RabbitMQ
  - FluentValidation.AspNetCore
  - Ardalis.Specification.EntityFrameworkCore
  - Reference SaaS.Common and SaaS.Contracts

Domain model:

1. Tenant.cs (inherits BaseEntity — NOT TenantEntity; Tenant IS the root, not scoped to a tenant)
   Properties: Name (string), Slug (string, unique, URL-safe), Status (TenantStatus enum),
   PlanId (Guid?), TrialEndsAt (DateTimeOffset?), Settings (TenantSettings owned entity),
   MaxUsers (int, default 5)

2. TenantSettings.cs (owned EF entity)
   Properties: AllowedDomains (List<string>), SsoEnabled (bool), CustomLogoUrl (string?),
   Timezone (string, default "UTC"), Locale (string, default "en-US")

3. TenantStatus.cs enum: Trial, Active, Suspended, Cancelled

4. TenantDbContext.cs — inherits DbContext directly:
   - DbSet<Tenant> Tenants
   - Configure Tenant: HasIndex(t => t.Slug).IsUnique()
   - Configure TenantSettings as OwnsOne

5. ITenantRepository interface + TenantRepository implementation using EF Core
   Methods: GetByIdAsync, GetBySlugAsync, GetAllPagedAsync, AddAsync, UpdateAsync, DeleteAsync

6. TenantService.cs (application service):
   - ProvisionTenantAsync(TenantProvisionedEvent) — called by MassTransit consumer
   - GetTenantAsync(Guid id)
   - UpdateTenantSettingsAsync(Guid tenantId, UpdateTenantSettingsRequest request)
   - SuspendTenantAsync(Guid tenantId, string reason) — publishes TenantSuspendedEvent
   - GetTenantsPagedAsync(int page, int pageSize, string? search)

7. TenantsController.cs:
   GET    /tenants              [Authorize(Roles="super-admin")] — paged list
   GET    /tenants/{id}         [Authorize] — get own tenant only (validate TenantId matches)
   POST   /tenants              [Authorize(Roles="super-admin")] — create tenant manually
   PATCH  /tenants/{id}         [Authorize(Roles="tenant-admin")] — update settings
   DELETE /tenants/{id}         [Authorize(Roles="super-admin")] — soft delete (set Cancelled)
   GET    /tenants/{id}/stats   [Authorize(Roles="tenant-admin")] — user count, storage used

8. MassTransit consumers:
   - TenantProvisionedConsumer — listens for TenantProvisionedEvent, creates DB record
   - SubscriptionCreatedConsumer — updates Tenant.PlanId + Status=Active
   - SubscriptionCancelledConsumer — sets Status=Cancelled

9. EF Core migration: generate initial migration named "InitialCreate"

10. Program.cs with full wiring:
    - builder.AddServiceDefaults() — from SaaS.ServiceDefaults
    - builder.AddNpgsqlDbContext<TenantDbContext>("tenantdb") — Aspire-style named connection
      (connection string injected by AppHost; falls back to env POSTGRES_CONNECTION in prod)
    - AddMassTransit with consumers registered
    - AddTenantContext() from SaaS.Common
    - app.MapDefaultEndpoints()
```

---

## 9. Phase 7 — User Service

### Claude Code Prompt — User Service

```
Create a .NET 10 Web API at /services/user-service named SaaS.UserService.
Add project references to SaaS.ServiceDefaults, SaaS.Common, and SaaS.Contracts.

NuGet packages: same as TenantService plus AWSSDK.S3 (for MinIO).

Domain model:

1. User.cs (TenantEntity)
   Properties: KeycloakId (string, Keycloak sub), Email (string), FirstName (string),
   LastName (string), DisplayName (string, computed), AvatarUrl (string?),
   IsActive (bool, default true), LastLoginAt (DateTimeOffset?),
   Roles (List<string>), Preferences (UserPreferences owned entity)

2. UserPreferences.cs (owned entity)
   Properties: Theme ("light"|"dark"), NotificationsEnabled (bool), Locale (string), Timezone (string)

3. UserDbContext.cs — inherits TenantDbContext from SaaS.Common
   - DbSet<User> Users
   - Configure: HasIndex(u => u.KeycloakId), HasIndex on (TenantId, Email) unique

4. UsersController.cs:
   GET    /users                [Authorize] — paged list of users in caller's tenant
   GET    /users/{id}           [Authorize] — get user (must be same tenant)
   GET    /users/me             [Authorize] — get current user profile
   POST   /users                [Authorize(Roles="tenant-admin")] — invite/create user
   PATCH  /users/{id}           [Authorize] — update own profile; tenant-admin can update any
   PATCH  /users/{id}/roles     [Authorize(Roles="tenant-admin")] — update roles
   DELETE /users/{id}           [Authorize(Roles="tenant-admin")] — deactivate user
   POST   /users/{id}/avatar    [Authorize] — upload avatar to MinIO, return URL

5. Avatar upload:
   - Accept multipart/form-data, max 5MB, allow: jpg/png/webp only
   - Upload to MinIO bucket "avatars" at path {tenantId}/{userId}/{filename}
   - Return presigned URL (24h expiry)
   - Inject MINIO_ENDPOINT, MINIO_ACCESS_KEY, MINIO_SECRET_KEY from env

6. MassTransit consumers:
   - UserCreatedConsumer — creates User DB record from UserCreatedEvent
   - UserDeletedConsumer — deactivates user on UserDeletedEvent

7. Publishers:
   - On user deactivation, publish UserDeletedEvent

8. Implement cursor-based pagination for GET /users (use CreatedAt as cursor)
   alongside standard page/pageSize for compatibility.

9. Program.cs with full wiring:
   - builder.AddServiceDefaults()
   - builder.AddNpgsqlDbContext<UserDbContext>("userdb")
   - AddMinioClient() configured from env vars
   - AddTenantContext() from SaaS.Common
   - app.MapDefaultEndpoints()
```

---

## 10. Phase 8 — Billing Service (Stripe)

### Claude Code Prompt — Billing Service

```
Create a .NET 10 Web API at /services/billing-service named SaaS.BillingService.
Add project references to SaaS.ServiceDefaults, SaaS.Common, and SaaS.Contracts.

NuGet packages:
  - Stripe.net (latest)
  - MassTransit.RabbitMQ
  - Npgsql.EntityFrameworkCore.PostgreSQL
  - Reference SaaS.Common and SaaS.Contracts

Domain model:

1. Subscription.cs (TenantEntity)
   Properties: StripeCustomerId (string), StripeSubscriptionId (string?),
   StripePriceId (string?), PlanId (Guid?), Status (SubscriptionStatus enum),
   CurrentPeriodStart (DateTimeOffset), CurrentPeriodEnd (DateTimeOffset),
   CancelAtPeriodEnd (bool), TrialEnd (DateTimeOffset?)

2. Invoice.cs (TenantEntity)
   Properties: StripeInvoiceId (string), AmountCents (long), Currency (string),
   Status (string), PaidAt (DateTimeOffset?), InvoicePdfUrl (string?)

3. Plan.cs (NOT a TenantEntity — global config)
   Properties: Name, Description, PriceMonthly (decimal), PriceYearly (decimal),
   StripePriceIdMonthly (string), StripePriceIdYearly (string),
   Features (string[] as JSON column), IsActive (bool), MaxUsers (int), StorageGb (int)

4. BillingController.cs:
   GET    /billing/plans                [public] — list active plans
   GET    /billing/subscription         [Authorize] — get tenant's subscription
   POST   /billing/subscription         [Authorize(Roles="billing-admin,tenant-admin")] — create subscription
     Body: { planId, priceId, paymentMethodId, coupon? }
     Logic: create/retrieve Stripe customer, create Stripe subscription,
            store locally, publish SubscriptionCreatedEvent
   DELETE /billing/subscription         [Authorize(Roles="billing-admin")] — cancel at period end
   POST   /billing/subscription/reactivate [Authorize(Roles="billing-admin")] — undo cancellation
   GET    /billing/invoices             [Authorize] — paged invoice history
   POST   /billing/portal               [Authorize(Roles="billing-admin")] — create Stripe Customer Portal session
   POST   /billing/webhook             — Stripe webhook (NO auth, verify Stripe-Signature header)

5. StripeWebhookController.cs (separate controller, no [Authorize]):
   Verify event using StripeClient.ConstructEvent() + webhook secret from env STRIPE_WEBHOOK_SECRET
   Handle these events:
     - customer.subscription.created  -> publish SubscriptionCreatedEvent
     - customer.subscription.updated  -> update local subscription record
     - customer.subscription.deleted  -> publish SubscriptionCancelledEvent
     - invoice.paid                   -> create Invoice record, publish InvoicePaidEvent
     - invoice.payment_failed         -> publish EmailRequestedEvent for payment failure notification
   Return 200 immediately; all heavy logic via MassTransit

6. StripeService.cs — wraps Stripe SDK:
   - CreateOrRetrieveCustomer(tenantId, email, tenantName)
   - CreateSubscription(customerId, priceId, trialDays?)
   - CancelSubscription(subscriptionId, atPeriodEnd)
   - CreatePortalSession(customerId, returnUrl)
   - GetInvoices(customerId, limit, startingAfter?)

7. Configure Stripe in Program.cs:
   - builder.AddServiceDefaults()
   - builder.AddNpgsqlDbContext<BillingDbContext>("billingdb")
   - StripeConfiguration.ApiKey = env["STRIPE_SECRET_KEY"]
   - Register StripeClient as singleton
   - app.MapDefaultEndpoints()

8. Seed Plans in HasData() migration:
   - Starter:    $29/mo, $290/yr,  5 users, 10GB
   - Growth:     $99/mo, $990/yr,  25 users, 100GB
   - Enterprise: $299/mo, $2990/yr, unlimited users, 1TB
```

---

## 11. Phase 9 — Email Service

### Claude Code Prompt — Email Service

```
Create a .NET 10 Worker Service (not Web API) at /services/email-service named SaaS.EmailService.
Add project references to SaaS.ServiceDefaults, SaaS.Common, and SaaS.Contracts.

NuGet packages:
  - MassTransit.RabbitMQ
  - FluentEmail.Core + FluentEmail.SendGrid + FluentEmail.Liquid (template engine)
  - Reference SaaS.Common and SaaS.Contracts

Implement:

1. EmailRequestedConsumer.cs — MassTransit consumer for EmailRequestedEvent:
   - Look up template by TemplateName from /templates folder
   - Render template using Fluid (Liquid) engine with TemplateData
   - Send via FluentEmail (SendGrid or SMTP based on env EMAIL_PROVIDER)
   - On failure: retry 3x with exponential backoff, then dead-letter queue
   - Log every send attempt with TenantId and correlation ID

2. Email templates (create as .liquid files in /templates):
   - welcome.liquid           — welcome email after registration
   - invite.liquid            — tenant admin inviting a new user
   - reset-password.liquid    — password reset link (Keycloak provides link via TemplateData)
   - payment-failed.liquid    — Stripe payment failure notice
   - subscription-cancelled.liquid — cancellation confirmation
   - trial-ending.liquid      — 3 days before trial expiry

   Each template receives: {{ user.firstName }}, {{ tenant.name }}, {{ actionUrl }}, {{ year }}

3. EmailTemplateRenderer.cs — reads .liquid template, parses and renders with Fluid,
   returns (subject, htmlBody, textBody)

4. IEmailSender interface + SendGridEmailSender + SmtpEmailSender implementations
   Selected via env EMAIL_PROVIDER ("sendgrid" | "smtp")
   SmtpEmailSender uses MailKit, configured from env: SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASS

5. Worker.cs — BackgroundService that starts MassTransit bus

6. Program.cs:
   - CreateDefaultBuilder() for Worker service
   - builder.AddServiceDefaults() — from SaaS.ServiceDefaults
   - AddMassTransit with EmailRequestedConsumer
   - Register IEmailSender based on env
   - AddSharedSerilog()
   - app.MapDefaultEndpoints()

7. Dockerfile — same multi-stage pattern (sdk:10.0 / aspnet:10.0). No HTTP port (Worker service).
```

---

## 12. Phase 10 — Admin Service

### Claude Code Prompt — Admin Service (BFF)

```
Create a .NET 10 Web API at /services/admin-service named SaaS.AdminService.
Add project references to SaaS.ServiceDefaults, SaaS.Common, and SaaS.Contracts.

This is a Backend-for-Frontend — it aggregates data from other services via typed
HttpClients rather than having its own DB (except for audit logs).

NuGet packages:
  - Refit
  - Polly (resilience: retry + circuit breaker)
  - Npgsql.EntityFrameworkCore.PostgreSQL (for audit log only)
  - Reference SaaS.Common and SaaS.Contracts

Implement:

1. Typed HttpClients via Refit:
   ITenantServiceClient — wraps TenantService REST API
   IUserServiceClient   — wraps UserService REST API
   IBillingServiceClient — wraps BillingService REST API

   Each client:
   - Base URL from env (TENANT_SERVICE_URL, USER_SERVICE_URL, BILLING_SERVICE_URL)
   - Attach service-to-service JWT from env SERVICE_JWT_SECRET (HS256 signed, 1 hour expiry)
   - Polly policies: retry 3x (exponential backoff), circuit breaker (open after 5 failures)

2. AdminController.cs [Authorize(Roles="super-admin")]:
   GET  /admin/dashboard              — aggregate stats: total tenants, MRR, active users, storage
   GET  /admin/tenants                — paged tenant list with subscription status
   POST /admin/tenants/{id}/suspend   — call TenantService to suspend
   POST /admin/tenants/{id}/activate  — reactivate
   GET  /admin/users                  — cross-tenant user search
   GET  /admin/audit-logs             — paged audit log query

3. AuditLog.cs (entity — not TenantEntity):
   Properties: Id (Guid), TenantId (Guid?), UserId (string), Action (string),
   Resource (string), ResourceId (string), OldValues (string JSON), NewValues (string JSON),
   IpAddress (string), UserAgent (string), Timestamp (DateTimeOffset)

4. AuditLogDbContext.cs — single DbSet<AuditLog> Audit
   Index on (TenantId, Timestamp) and (UserId, Timestamp)

5. AuditMiddleware.cs — logs every mutating request (POST/PUT/PATCH/DELETE) to AuditLog table:
   Capture: TenantId from header, UserId from claims, action from method+path, IP, UserAgent
   Run as fire-and-forget background task — don't block request pipeline

6. DashboardAggregator.cs — calls all three typed clients in parallel (Task.WhenAll),
   assembles DashboardDto { TotalTenants, ActiveTenants, TrialTenants,
   MonthlyRecurringRevenue, TotalUsers, ActiveUsersLast30Days, StorageUsedGb }

7. Program.cs with Refit clients registered:
   - builder.AddServiceDefaults() — from SaaS.ServiceDefaults (includes HttpClient resilience + service discovery)
   - builder.AddNpgsqlDbContext<AuditLogDbContext>("auditdb")
   - AddRefitClient<ITenantServiceClient>().AddServiceDiscovery() (use Aspire service discovery in dev)
   - (repeat for each Refit client)
   - app.MapDefaultEndpoints()
```

---

## 13. Phase 11 — React Frontend

### Claude Code Prompt — React Frontend Scaffold

```
Scaffold the React frontend at /frontend using Vite + TypeScript.

Run: npm create vite@latest . -- --template react-ts
Then install these packages:
  @tanstack/react-query @tanstack/react-router
  keycloak-js @react-keycloak/web
  @stripe/stripe-js @stripe/react-stripe-js
  axios
  zustand
  react-hook-form @hookform/resolvers zod
  @radix-ui/react-dialog @radix-ui/react-dropdown-menu @radix-ui/react-toast
  tailwindcss @tailwindcss/forms clsx tailwind-merge
  lucide-react
  recharts
  date-fns

Create this folder structure:
  /src
    /api            <- Axios instances + React Query hooks per service
    /components
      /ui           <- Reusable Radix-based components (Button, Input, Modal, Toast)
      /layout       <- AppShell, Sidebar, TopBar, PageHeader
      /auth         <- LoginPage, RegisterPage, ForgotPasswordPage
      /dashboard    <- DashboardPage, StatsCard, RecentActivity
      /tenants      <- TenantSettingsPage
      /users        <- UsersPage, UserTable, InviteUserModal, UserProfilePage
      /billing      <- BillingPage, PlanCard, InvoiceTable, SubscriptionStatus
      /admin        <- AdminLayout, AdminDashboard, TenantList
    /hooks          <- useAuth, useTenant, useCurrentUser, useToast
    /stores         <- Zustand stores: authStore, tenantStore, uiStore
    /types          <- TypeScript interfaces matching SaaS.Contracts DTOs
    /utils          <- cn() tailwind helper, formatCurrency, formatDate

Implement:

1. keycloak.ts — initialize Keycloak with:
   url: import.meta.env.VITE_KEYCLOAK_URL
   realm: import.meta.env.VITE_KEYCLOAK_REALM
   clientId: import.meta.env.VITE_KEYCLOAK_CLIENT_ID

2. AuthProvider.tsx — wraps app with ReactKeycloakProvider,
   on token refresh: update Axios default Authorization header,
   expose useAuth() hook returning { token, user, roles, isAuthenticated, login, logout }

3. api/axiosClient.ts — base Axios instance:
   baseURL: import.meta.env.VITE_API_GATEWAY_URL
   Interceptor: attach Bearer token from Keycloak on every request
   Interceptor: on 401 response -> call keycloak.updateToken() -> retry request once
   Interceptor: on 403 -> navigate to /forbidden
   Interceptor: extract X-Correlation-Id from response, store in zustand for error display

4. API hooks (React Query, one file per domain):
   useUsers.ts:   useUsers(page, filter), useUser(id), useUpdateUser(), useInviteUser()
   useTenant.ts:  useTenant(), useUpdateTenantSettings()
   useBilling.ts: usePlans(), useSubscription(), useInvoices(), useCreatePortalSession()
   useAdmin.ts:   useAdminDashboard(), useAdminTenants(), useAdminAuditLogs()

5. ProtectedRoute.tsx — checks isAuthenticated + optional role,
   redirects to Keycloak login if unauthenticated, renders /forbidden if unauthorized

6. BillingPage.tsx — integrate Stripe Elements:
   - Load @stripe/stripe-js with VITE_STRIPE_PUBLISHABLE_KEY
   - Show plan cards with monthly/yearly toggle
   - Embed CardElement for new subscriptions
   - "Manage Billing" button -> call POST /billing/portal -> redirect to Stripe portal URL

7. .env.example with all VITE_ variables:
   VITE_API_GATEWAY_URL=http://localhost:8081
   VITE_KEYCLOAK_URL=http://localhost:8080
   VITE_KEYCLOAK_REALM=saas
   VITE_KEYCLOAK_CLIENT_ID=saas-frontend
   VITE_STRIPE_PUBLISHABLE_KEY=pk_test_...

8. vite.config.ts — proxy /api to gateway during dev (avoids CORS),
   configure @tailwindcss in postcss.

9. tailwind.config.ts — extend theme with brand color scale,
   configure darkMode: "class"

10. Dockerfile:
    Stage 1: node:20-alpine -> npm ci -> npm run build
    Stage 2: nginx:alpine -> copy /dist -> serve on port 80
    Copy /nginx/nginx.conf — configure try_files for SPA routing
```

---

## 14. Phase 12 — OpenTelemetry & Observability

### Claude Code Prompt — Observability Configuration

```
Create observability configuration files:

1. /infra/monitoring/prometheus.yml
   global: scrape_interval: 15s
   scrape_configs (one per service + postgres-exporter + redis-exporter):
     each with static_configs targets pointing to Docker service names on port 8080
     metrics_path: /metrics

2. /infra/monitoring/grafana/provisioning/datasources/datasources.yml
   Configure: Prometheus (http://prometheus:9090), Jaeger (http://jaeger:16686),
   Elasticsearch (http://elasticsearch:9200) as datasources.

3. /infra/monitoring/grafana/dashboards/saas-overview.json
   Panels:
     - Request rate per service (rate[5m] by service_name label)
     - P50/P95/P99 latency per service
     - Error rate (5xx) per service
     - Active HTTP connections
     - RabbitMQ queue depth per queue
     - PostgreSQL connections + query time
     - Redis hit rate
     - .NET runtime: GC collections, heap used, thread pool queue length

4. In SaaS.ServiceDefaults (AddServiceDefaults()), ensure these resource attributes:
   service.name, service.version (from Assembly version),
   deployment.environment (from env ASPNETCORE_ENVIRONMENT),
   host.name (from Environment.MachineName)

   In development the Aspire dashboard (http://localhost:15888) collects OTLP traces, metrics,
   and logs automatically — no separate Jaeger/Seq needed for dev.
   In production (Docker Compose) the OTLP exporter targets Jaeger + Seq as before.

5. Add /metrics endpoint to all .NET services:
   app.MapPrometheusScrapingEndpoint("/metrics");
   (requires OpenTelemetry.Exporter.Prometheus.AspNetCore package)

6. /infra/monitoring/alerts/rules.yml — Prometheus alerting rules:
   - HighErrorRate:        error rate > 5% for 5 min   -> critical
   - HighLatency:          P95 > 2s for 5 min           -> warning
   - ServiceDown:          up == 0 for 1 min            -> critical
   - RabbitMQQueueDepth:   queue > 1000 messages        -> warning
   - DiskUsage:            > 80%                        -> warning

7. Add OpenTelemetry Collector to docker-compose.monitoring.yml:
   - otel-collector (otel/opentelemetry-collector-contrib)
     config: /infra/monitoring/otel-collector.yml
     receives: OTLP (4317 gRPC, 4318 HTTP)
     exports: to Jaeger (traces), Prometheus (metrics), Seq (logs)

   Create /infra/monitoring/otel-collector.yml with receivers, processors
   (batch, memory_limiter), exporters (jaeger, prometheus, logging) and service pipelines.
```

---

## 15. Phase 13 — CI/CD Pipeline

### Claude Code Prompt — GitHub Actions

```
Create GitHub Actions workflows at /.github/workflows/:

1. pr-check.yml — triggers on: pull_request to main/develop
   Jobs (run in parallel where possible):

   lint-and-format:
     - dotnet format --verify-no-changes (all .NET projects)
     - eslint + prettier check (frontend)

   test-backend:
     services: postgres:16, redis:7, rabbitmq:3.13
     steps:
       - dotnet restore (all projects)
       - dotnet build --no-restore
       - dotnet test --no-build --collect:"XPlat Code Coverage" --results-directory ./coverage
       - Upload coverage to Codecov (codecov/codecov-action@v4)
     matrix strategy: [auth-service, tenant-service, user-service, billing-service, admin-service]

   test-frontend:
     steps:
       - npm ci
       - npm run typecheck
       - npm run test -- --coverage
       - npm run build (ensure build succeeds)

   docker-build-check:
     steps:
       - docker buildx build for each service (no push, just verify builds)
       - Use docker/build-push-action@v5
       - Cache layers with actions/cache@v4

2. deploy-staging.yml — triggers on: push to develop (after pr-check passes)
   steps:
     - Build and push Docker images to GitHub Container Registry (ghcr.io):
       Tag: ghcr.io/${{ github.repository }}/{service}:staging-{sha}
     - SSH to staging server (secrets: STAGING_HOST, STAGING_SSH_KEY)
     - Pull new images + docker compose up -d --remove-orphans
     - Run EF Core migrations: docker exec {service} dotnet ef database update
     - Health check: curl --retry 5 --retry-delay 5 https://staging.yourdomain.com/healthz/ready
     - Notify Slack on success/failure (slackapi/slack-github-action@v1)

3. deploy-production.yml — triggers on: push to main
   environment: production (configure in GitHub Environments with required reviewer approval gate)
   steps:
     - Same as staging but tag: {service}:latest and {service}:{sha}
     - Zero-downtime: docker compose up --no-deps -d {service} (one service at a time,
       with health check between each)
     - Run migrations
     - Tag Git commit with version

4. Reusable workflow /.github/workflows/_build-push.yml:
   inputs: service-name, dockerfile-path, image-name
   Does: build + push to GHCR with layer caching

5. .github/dependabot.yml:
   - package-ecosystem: nuget,          directory: /services/*, schedule: weekly
   - package-ecosystem: npm,            directory: /frontend,   schedule: weekly
   - package-ecosystem: docker,         directory: /infra/docker, schedule: weekly
   - package-ecosystem: github-actions, directory: /,            schedule: weekly

Required GitHub secrets to document in /infra/github-actions/SECRETS.md:
  STAGING_HOST, STAGING_SSH_KEY, STAGING_ENV_FILE,
  PROD_HOST, PROD_SSH_KEY, PROD_ENV_FILE,
  CODECOV_TOKEN, SLACK_BOT_TOKEN, SLACK_CHANNEL_ID
```

---

## 16. Phase 14 — Security Hardening

### Claude Code Prompt — Security

```
Add security hardening across all services:

1. In SaaS.Common, create SecurityHeadersMiddleware.cs:
   Add these response headers on every request:
   - Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
   - X-Content-Type-Options: nosniff
   - X-Frame-Options: DENY
   - X-XSS-Protection: 1; mode=block
   - Referrer-Policy: strict-origin-when-cross-origin
   - Content-Security-Policy: default-src 'self'; script-src 'self' js.stripe.com;
     frame-src js.stripe.com; connect-src 'self' api.stripe.com;
     img-src 'self' data: blob:; style-src 'self' 'unsafe-inline'
   - Permissions-Policy: camera=(), microphone=(), geolocation=()
   Remove: Server header, X-Powered-By header

2. In SaaS.Common, create InputSanitizationMiddleware.cs:
   - Reject requests with Content-Length > 10MB (configurable via env)
   - Reject requests where URL contains path traversal patterns (../, ..\)

3. In API Gateway, configure CORS policy:
   AllowedOrigins: from env ALLOWED_ORIGINS (comma-separated)
   AllowedMethods: GET, POST, PUT, PATCH, DELETE, OPTIONS
   AllowedHeaders: Authorization, Content-Type, X-Correlation-Id, X-Tenant-Id
   AllowCredentials: false (use Bearer tokens, not cookies)

4. In each service, ensure all request bodies use explicit DTO classes with
   FluentValidation — never bind directly to entity models (prevents over-posting).

5. In TenantDbContext, add a guard on IQueryable.IgnoreQueryFilters() —
   only allow it in repository methods explicitly annotated [AdminBypass]
   and only when ITenantContext.Roles contains "super-admin".

6. Create /docs/SECURITY.md documenting:
   - Authentication flow (browser -> gateway -> keycloak -> JWT -> service)
   - Tenant isolation guarantees and how to verify them
   - How to rotate secrets (Keycloak client secret, Stripe keys, DB password)
   - Incident response: how to suspend a tenant, revoke all tokens for a user
   - Rate limiting tiers and how to adjust them
   - Security headers explanation

7. Add HaveIBeenPwned password check in RegisterRequestValidator:
   Use k-anonymity API (api.pwnedpasswords.com/range/{first5ofSHA1})
   Hash password with SHA1, send first 5 chars, check if suffix appears in response.
   Reject passwords found in breach database with a clear validation message.
```

---

## 17. Environment Variables Reference

All services read from environment variables. Use this as your `.env.example` template:

```bash
# === DATABASE ===
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
POSTGRES_USER=saas_user
POSTGRES_PASSWORD=change_me_in_prod
POSTGRES_DB=saas
POSTGRES_CONNECTION=Host=postgres;Port=5432;Database=saas;Username=saas_user;Password=change_me_in_prod

# === KEYCLOAK ===
KEYCLOAK_URL=http://keycloak:8080
KEYCLOAK_REALM=saas
KEYCLOAK_CLIENT_ID=saas-api-gateway
KEYCLOAK_CLIENT_SECRET=change_me
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=change_me

# === RABBITMQ ===
RABBITMQ_HOST=rabbitmq
RABBITMQ_PORT=5672
RABBITMQ_USER=saas_user
RABBITMQ_PASSWORD=change_me
RABBITMQ_VHOST=/

# === REDIS ===
REDIS_CONNECTION=redis:6379,abortConnect=false

# === MINIO ===
MINIO_ENDPOINT=minio:9000
MINIO_ACCESS_KEY=minio_user
MINIO_SECRET_KEY=change_me
MINIO_BUCKET_AVATARS=avatars
MINIO_BUCKET_DOCUMENTS=documents

# === STRIPE ===
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# === EMAIL ===
EMAIL_PROVIDER=smtp
EMAIL_FROM_ADDRESS=noreply@yourdomain.com
EMAIL_FROM_NAME=Your SaaS
SMTP_HOST=mailhog
SMTP_PORT=1025
SMTP_USER=
SMTP_PASS=
SENDGRID_API_KEY=SG....

# === OBSERVABILITY ===
OTEL_EXPORTER_OTLP_ENDPOINT=http://jaeger:4317
SEQ_URL=http://seq:5341

# === UNLEASH (Feature Flags) ===
UNLEASH_URL=http://unleash:4242/api
UNLEASH_API_TOKEN=change_me

# === SERVICE URLs (for admin-service BFF) ===
TENANT_SERVICE_URL=http://tenant-service:8080
USER_SERVICE_URL=http://user-service:8080
BILLING_SERVICE_URL=http://billing-service:8080
AUTH_SERVICE_URL=http://auth-service:8080

# === FRONTEND (Vite / build-time) ===
VITE_API_GATEWAY_URL=http://localhost:8081
VITE_KEYCLOAK_URL=http://localhost:8080
VITE_KEYCLOAK_REALM=saas
VITE_KEYCLOAK_CLIENT_ID=saas-frontend
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_...

# === GATEWAY ===
ALLOWED_ORIGINS=http://localhost:5173,https://yourdomain.com
```

---

## 18. Testing Strategy

### Claude Code Prompt — Test Projects

```
Create test projects for each service following this pattern:

For each /services/{service-name}, add a sibling project:
  /services/{service-name}.Tests
    /Unit           <- pure unit tests, no I/O
    /Integration    <- uses TestContainers for real DB/Redis/RabbitMQ

Shared test infrastructure in /shared/SaaS.TestHelpers (target .NET 10):

1. TestWebApplicationFactory<TProgram>.cs — inherits WebApplicationFactory<TProgram>:
   - Override ConfigureServices to replace real DB with TestContainers PostgreSQL
   - Replace MassTransit with InMemory transport (MassTransit.Testing)
   - Replace Redis with in-process mock
   - Add test tenant context: fixed TenantId=TestConstants.TenantId, UserId="test-user"

2. DatabaseFixture.cs — xUnit IAsyncLifetime:
   - Spin up PostgreSQL container via Testcontainers.PostgreSql
   - Apply EF migrations
   - Seed test data
   - Expose ConnectionString property

3. TestConstants.cs:
   public static readonly Guid TenantId = Guid.Parse("00000000-0000-0000-0000-000000000001");
   public static readonly Guid OtherTenantId = Guid.Parse("00000000-0000-0000-0000-000000000002");
   public const string AdminUserId = "test-admin";
   public const string MemberUserId = "test-member";

Write these specific tests:

Unit tests — TenantService:
  - ProvisionTenantAsync_ValidEvent_CreatesTenantRecord
  - ProvisionTenantAsync_DuplicateSlug_ThrowsDomainException
  - SuspendTenantAsync_ActiveTenant_SetsSuspendedStatus
  - SuspendTenantAsync_AlreadySuspended_ThrowsDomainException

Unit tests — BillingService:
  - StripeWebhook_InvalidSignature_Returns400
  - StripeWebhook_SubscriptionCreated_PublishesEvent
  - StripeWebhook_InvoicePaymentFailed_PublishesEmailEvent

Integration tests — UserService (uses TestContainers):
  - GetUsers_ReturnOnlyUsersInCallersTenant  <- CRITICAL: tests tenant isolation
  - GetUsers_OtherTenantToken_ReturnsEmptyList
  - CreateUser_ValidRequest_PersistsAndPublishesEvent
  - UpdateUser_DifferentTenant_Returns403

Integration tests — API Gateway:
  - Request_WithValidJWT_ForwardsWithTenantIdHeader
  - Request_WithoutJWT_Returns401
  - Request_ExceedsRateLimit_Returns429
  - Request_MissingTenantClaim_Returns400

NuGet packages for test projects:
  xunit, xunit.runner.visualstudio
  Microsoft.AspNetCore.Mvc.Testing
  Testcontainers.PostgreSql, Testcontainers.Redis, Testcontainers.RabbitMq
  MassTransit.Testing
  FluentAssertions
  Moq
  Bogus (fake data generation)
```

---

## Quick Start Sequence

Once all phases are implemented, bring everything up with:

```bash
# 1. Copy env file and populate secrets
cp infra/docker/.env.example infra/docker/.env

# 2. Start core infrastructure
make up

# 3. Start monitoring (optional for dev)
make up-monitoring

# 4. Run EF Core migrations
docker exec saas-tenant-service  dotnet ef database update
docker exec saas-user-service    dotnet ef database update
docker exec saas-billing-service dotnet ef database update
docker exec saas-admin-service   dotnet ef database update

# 5. Start frontend dev server
cd frontend && npm install && npm run dev

# 6. Verify stack health
curl http://localhost:8081/healthz/ready
```

### Service Port Map (local dev)

| Service | Port |
|---|---|
| React Frontend (Vite) | 5173 |
| API Gateway | 8081 |
| Keycloak | 8080 |
| RabbitMQ Management UI | 15672 |
| MinIO Console | 9001 |
| Grafana | 3000 |
| Jaeger UI | 16686 |
| Seq UI | 5342 |
| Prometheus | 9090 |
| Unleash | 4242 |

---

*Generated for Claude Code implementation. Work through phases 1–14 sequentially.*
*Each Claude Code prompt is self-contained and references shared code from previous phases.*
