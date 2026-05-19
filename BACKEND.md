# AroundU — Backend Build Guide

Microservices backend. NestJS + TypeScript. Monorepo. Build in phases. Each phase ships working slice.

---

## 1. Architecture Overview

```
                       ┌──────────────────────┐
                       │   Clients (web/app)  │
                       └──────────┬───────────┘
                                  │ HTTPS
                       ┌──────────▼───────────┐
                       │  API Gateway (Traefik)│
                       │  - TLS, rate limit    │
                       │  - JWT verify         │
                       │  - inject x-user-id   │
                       └──────────┬───────────┘
                                  │
                ┌─────────────────┼─────────────────┐
                │                 │                 │
          ┌─────▼─────┐    ┌──────▼─────┐    ┌──────▼─────┐
          │  web-bff  │    │ admin-bff  │    │ mobile-bff │
          │  (tRPC)   │    │            │    │            │
          └─────┬─────┘    └──────┬─────┘    └──────┬─────┘
                │ gRPC            │                 │
   ┌────────────┼─────────────────┼─────────────────┘
   │            │                 │
┌──▼───┐  ┌────▼────┐  ┌─────▼─────┐  ┌──────────┐  ┌──────────┐
│auth  │  │  user   │  │   post    │  │   feed   │  │   chat   │
│ svc  │  │   svc   │  │    svc    │  │    svc   │  │    svc   │
└──┬───┘  └────┬────┘  └─────┬─────┘  └────┬─────┘  └────┬─────┘
   │           │             │             │             │
   PG+Redis    PG            PG+PostGIS    Redis         Mongo+Redis

┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│notif svc │  │search svc│  │media svc │  │moder svc │  │interest  │
└────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  └─────┬────┘
     PG           Meilisearch    S3+PG         PG             PG

                       ┌──────────────────────┐
                       │  NATS JetStream      │  ← event bus
                       │  (pub/sub all svcs)  │
                       └──────────────────────┘

  Observability: OpenTelemetry → Jaeger + Prometheus + Loki + Grafana
```

---

## 2. Services List

| Service | Owns | DB | Port (local) |
|---------|------|----|---:|
| `gateway` | Routing, JWT verify | — | 8080 |
| `auth-svc` | OTP, JWT, sessions | PG + Redis | 4001 |
| `user-svc` | Profile, follow, block | PG | 4002 |
| `geo-svc` | City, polygons, IP→city | PG + PostGIS | 4003 |
| `post-svc` | Post CRUD, lifecycle | PG + PostGIS | 4004 |
| `interest-svc` | "I'm in" matching | PG | 4005 |
| `feed-svc` | Feed assembly | Redis | 4006 |
| `chat-svc` | Rooms, messages | Mongo + Redis | 4007 |
| `notification-svc` | Push, email fanout | PG + Redis | 4008 |
| `search-svc` | Search index | Meilisearch | 4009 |
| `media-svc` | Uploads, transforms | S3 + PG | 4010 |
| `moderation-svc` | AI scan + queue | PG | 4011 |
| `web-bff` | Aggregator for Next.js | — | 4100 |
| `admin-bff` | Aggregator for admin | — | 4101 |

**Rule**: service owns its DB. No cross-DB reads. Talk via gRPC or events only.

---

## 3. Tech Stack

- **Runtime**: Node.js 22 LTS
- **Language**: TypeScript 5.x strict
- **Framework**: NestJS 10
- **ORM**: Prisma (PG services), Mongoose (chat-svc)
- **RPC**: gRPC + Protobuf (`@grpc/grpc-js`, `ts-proto`)
- **Events**: NATS JetStream (`nats.js`)
- **Validation**: zod (DTOs + event schemas)
- **Gateway**: Traefik v3
- **Auth**: JWT RS256, refresh tokens in Redis
- **Queue**: BullMQ (Redis) inside notification-svc + moderation-svc
- **Observability**: OpenTelemetry SDK → Jaeger, Prometheus, Loki
- **Container**: Docker multi-stage
- **Orchestration**: docker-compose (dev), K3s/K8s (prod)
- **CI**: GitHub Actions
- **Secrets**: Doppler (dev), Vault or cloud secrets (prod)

---

## 4. Monorepo Layout

```
aroundu/
├── services/
│   ├── auth-svc/
│   ├── user-svc/
│   ├── post-svc/
│   ├── geo-svc/
│   ├── feed-svc/
│   ├── interest-svc/
│   ├── chat-svc/
│   ├── notification-svc/
│   ├── search-svc/
│   ├── media-svc/
│   ├── moderation-svc/
│   ├── web-bff/
│   └── admin-bff/
├── packages/
│   ├── proto/                # .proto files (shared contract)
│   ├── proto-gen/            # generated TS clients
│   ├── events/               # zod event schemas + types
│   ├── errors/               # AppError, error codes
│   ├── logger/               # pino + OTel wrapper
│   ├── otel/                 # tracing setup
│   ├── auth-utils/           # JWT verify, types
│   ├── testing/              # test helpers, db reset, fixtures
│   └── config/               # env loader + zod validation
├── infra/
│   ├── docker-compose.yml
│   ├── docker-compose.dev.yml
│   ├── traefik/
│   ├── k8s/{base,overlays}
│   ├── helm/
│   └── terraform/
├── tools/
│   ├── scripts/
│   └── codegen/
├── .github/workflows/
├── turbo.json
├── pnpm-workspace.yaml
├── package.json
└── tsconfig.base.json
```

---

## 5. Standard Service Structure

Every service follows same layout. Copy-paste, replace name.

```
services/<name>-svc/
├── src/
│   ├── main.ts                  # bootstrap, OTel init, gRPC + HTTP listen
│   ├── app.module.ts
│   ├── config/
│   │   └── env.ts               # zod-validated env
│   ├── modules/
│   │   └── <domain>/
│   │       ├── <domain>.module.ts
│   │       ├── <domain>.controller.ts   # gRPC handler
│   │       ├── <domain>.service.ts      # business logic
│   │       ├── <domain>.repo.ts         # DB access (Prisma)
│   │       ├── dto/                     # zod schemas
│   │       └── events/                  # event publishers/handlers
│   ├── grpc/
│   │   └── server.ts            # gRPC bootstrap
│   ├── events/
│   │   ├── publisher.ts         # NATS publish
│   │   └── consumer.ts          # NATS subscribe + dispatch
│   ├── health/                  # /healthz, /readyz
│   └── common/
│       ├── filters/             # error filter
│       ├── interceptors/        # logging, tracing
│       └── guards/              # auth guard for internal
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── test/
│   ├── unit/
│   └── integration/
├── proto/                       # symlink to packages/proto/<name>.proto
├── Dockerfile
├── package.json
└── tsconfig.json
```

---

## 6. Conventions (Non-Negotiable)

### Naming
- Service folder: `<name>-svc` (e.g. `post-svc`).
- gRPC service name: `PostService`.
- Proto package: `aroundu.post.v1`.
- Event subjects: `<domain>.<verb-past>` (e.g. `post.created`, `user.verified`).
- DB tables: snake_case plural (`posts`, `user_blocks`).
- Prisma models: PascalCase singular (`Post`, `UserBlock`).
- Env vars: `SCREAMING_SNAKE_CASE`.

### Code style
- ESLint + Prettier shared config in root.
- No `any`. Use `unknown` + narrow.
- No default exports (named only).
- Files kebab-case: `post.service.ts`.
- One class per file.

### Errors
- Throw `AppError` from `packages/errors` only. Carries `code`, `message`, `httpStatus`, `grpcStatus`.
- Error codes: `AUTH.OTP_INVALID`, `POST.NOT_FOUND`, `RATE.LIMITED`. Stable, documented.
- Never leak stack to client. Filter in `AllExceptionsFilter`.

### Validation
- All input: zod schema. Parse at controller boundary. Reject early.
- No "trust the caller" — even internal gRPC validated.

### Logging
- pino JSON. One logger per service from `packages/logger`.
- Every log line: `traceId`, `spanId`, `userId?`, `service`, `module`.
- Levels: `debug` (off in prod), `info` (state changes), `warn` (recoverable), `error` (action needed).
- Never log: passwords, tokens, OTP codes, full phone numbers (mask last 4).

### Tracing
- OTel auto-instrument HTTP, gRPC, Prisma, Redis, NATS.
- Custom span around any non-trivial business op.
- Propagate `traceparent` header through gateway → BFF → services → events.

### Config
- `packages/config` loads + zod-validates env at boot. Crash if invalid.
- No `process.env.X` scattered. Always `config.get('X')`.

### Health checks
- `GET /healthz` → 200 if process alive.
- `GET /readyz` → 200 if DB + deps reachable.
- K8s probes use these.

---

## 7. Inter-Service Contracts

### gRPC (sync)
- Proto files live in `packages/proto/<svc>.proto`.
- Generate TS via `pnpm proto:gen` (runs `ts-proto`).
- Versioned package: `aroundu.post.v1`. Bump v2 only for breaking change.
- Backward compat: only ADD fields, never remove or repurpose.

Example `packages/proto/post.proto`:
```proto
syntax = "proto3";
package aroundu.post.v1;

service PostService {
  rpc Create(CreatePostRequest) returns (Post);
  rpc GetById(GetPostByIdRequest) returns (Post);
  rpc ListByCity(ListByCityRequest) returns (ListByCityResponse);
}

message Post {
  string id = 1;
  string user_id = 2;
  string city_id = 3;
  string category = 4;
  string title = 5;
  string body = 6;
  repeated string tags = 7;
  double lat = 8;
  double lng = 9;
  int32 radius_m = 10;
  string starts_at = 11;
  string expires_at = 12;
  string status = 13;
  string created_at = 14;
}
```

### Events (async via NATS)
- Schemas in `packages/events/src/<domain>.ts` as zod.
- Subject naming: `<domain>.<verb-past>`.
- Payload always: `{ id, occurredAt, traceId, data }`.

Example `packages/events/src/post.ts`:
```ts
import { z } from 'zod';

export const PostCreated = z.object({
  id: z.string().uuid(),
  occurredAt: z.string().datetime(),
  traceId: z.string(),
  data: z.object({
    postId: z.string().uuid(),
    userId: z.string().uuid(),
    cityId: z.string().uuid(),
    category: z.string(),
    geo: z.object({ lat: z.number(), lng: z.number() }),
    expiresAt: z.string().datetime(),
  }),
});
export type PostCreated = z.infer<typeof PostCreated>;
export const PostCreatedSubject = 'post.created';
```

### Outbox pattern (required for events from DB writes)
- Service writes domain row + `outbox` row in same DB transaction.
- Separate publisher polls outbox → publishes to NATS → marks sent.
- Prevents "DB write succeeded but event lost" bug.

### Idempotency
- Every event consumer: check `processed_events` table by `eventId` before applying.
- Insert eventId in same tx as side effect.

---

## 8. Database Conventions

### Per-service Prisma schema
- Each service own `prisma/schema.prisma`.
- Migrations checked in: `prisma/migrations/`.
- Never edit applied migration. Always new migration.

### Standard columns
Every table:
```
id          uuid PK default gen_random_uuid()
created_at  timestamptz not null default now()
updated_at  timestamptz not null default now()
deleted_at  timestamptz null         -- soft delete where applicable
```

### Foreign keys across services?
- **No FK constraints** to other service's data.
- Store IDs as plain UUIDs. Validate existence via gRPC at write time if critical, else trust + cleanup job.

### Indexes
- Every FK column: index.
- Every common WHERE column: index.
- Geo columns: `CREATE INDEX ... USING GIST(geo);`.
- Document index reason in migration comment.

### PostGIS (post-svc, geo-svc)
- Column type `geography(Point, 4326)` for points.
- `geography(Polygon, 4326)` for city/neighborhood boundaries.
- Query with `ST_DWithin(geo, ST_MakePoint(:lng, :lat)::geography, :radius_m)`.

---

## 9. Auth Flow

1. Client → `web-bff.auth.requestOtp(phone)` → gRPC → `auth-svc`.
2. `auth-svc` generates 6-digit OTP, stores in Redis `otp:<phone>` TTL 5min, sends via Twilio.
3. Client → `auth-svc.verifyOtp(phone, code)` → returns `{ accessToken (15min, RS256), refreshToken (30d, opaque, Redis) }`.
4. Client sends `Authorization: Bearer <access>` on all requests.
5. Gateway verifies JWT signature via public key (cached). Injects `x-user-id`, `x-user-roles`. Strips client `Authorization`.
6. Internal services trust gateway headers. Never accept `x-user-id` from external.
7. Refresh: client → `auth-svc.refresh(refreshToken)`. Rotates refresh, returns new access.

### Roles
- `user` (default), `verified`, `business`, `moderator`, `admin`.
- Permissions checked at service level via NestJS guard reading `x-user-roles`.

---

## 10. Testing Strategy

### Unit (per service)
- Test services + business logic. Mock repo + RPC clients.
- Vitest. Fast. Run pre-commit.

### Integration (per service)
- Spin real Postgres + Redis via Testcontainers.
- Test controller → service → real DB.
- Run in CI on every PR.

### Contract tests
- Each consumer of a gRPC service stores `pact` or proto-snapshot.
- CI fails if producer breaks contract.

### E2E (sparse, critical paths only)
- docker-compose up entire stack.
- 5–10 scenarios: signup, post, interest, chat.
- Run nightly + pre-release.

### Targets
- Unit coverage: ≥80% on services/, business logic only.
- No coverage requirement on controllers/repos (integration handles).

---

## 11. CI/CD

### GitHub Actions per service
```
.github/workflows/
├── ci.yml              # lint + typecheck + unit (all)
├── ci-integration.yml  # integration tests (changed services only)
├── build-image.yml     # build + push Docker image on main
└── deploy.yml          # ArgoCD sync trigger
```

### Turborepo `--filter`
- PR touches `services/post-svc/**` → only that service's pipeline runs.
- Shared package changed → all downstream rebuild.

### Image tagging
- `<svc>:<git-sha>` always.
- `<svc>:latest` on main.
- `<svc>:v1.2.3` on release tag.

### Deploy
- Helm chart per service in `infra/helm/<svc>/`.
- ArgoCD watches `infra/k8s/overlays/<env>/` Kustomize.
- New image SHA → ArgoCD syncs → rolling update.

---

## 12. Local Dev Workflow

### First-time setup
```bash
git clone <repo> && cd aroundu
pnpm install
cp .env.example .env
pnpm proto:gen
docker compose -f infra/docker-compose.dev.yml up -d   # PG, Redis, NATS, Jaeger, Meili
pnpm db:migrate:all
pnpm seed
pnpm dev:gateway   # Traefik
pnpm dev:auth      # auth-svc
# ... only services you're working on
```

### Tilt (recommended)
- `Tiltfile` in root → `tilt up` brings infra + all services + live reload.
- Edit code → service rebuilds in <5s.

### Service-by-service
- Working on post-svc? Run gateway + web-bff + post-svc + post-svc deps (PG). Skip others.

---

## 13. Build Order (Phases)

Build vertical slices. Each phase = working feature end-to-end.

### Phase 0 — Foundation (Week 1–2)
- Monorepo scaffold (Turbo + pnpm).
- Shared packages: `errors`, `logger`, `otel`, `config`, `auth-utils`.
- `hello-svc` reference service: gRPC + NATS + OTel + Prisma + tests + Dockerfile + Helm. Fully wired.
- docker-compose.dev.yml with PG, Redis, NATS, Jaeger, Prometheus, Grafana, Meilisearch.
- Traefik gateway routing to `hello-svc`.
- CI green: lint, typecheck, test, build image.

**Done = `curl gateway/hello` works, trace visible in Jaeger, log in Loki.**

### Phase 1 — Identity (Week 3–4)
- `auth-svc`: phone OTP + JWT.
- `user-svc`: profile CRUD, follow, block.
- `web-bff`: tRPC endpoints `auth.*`, `user.*`.
- Events: `user.created`, `user.verified`.

**Done = signup + profile edit from web app.**

### Phase 2 — Location + Posts (Week 5–6)
- `geo-svc`: city polygons seeded, IP→city, point→city.
- `post-svc`: create, get, list by city + radius (PostGIS).
- `web-bff`: `post.*`, `geo.*`.
- Events: `post.created`, `post.expired`.

**Done = create post, list nearby posts.**

### Phase 3 — Engagement (Week 7–9)
- `interest-svc`: "I'm in" → emits `interest.created`.
- `feed-svc`: subscribes events, builds Redis feeds.
- `notification-svc`: web push on interest received.
- Events: `interest.created`, `notification.sent`.

**Done = User A posts, User B clicks interested, User A gets notification.**

### Phase 4 — Chat (Week 10–11)
- `chat-svc`: rooms (Mongo), messages, Socket.IO server.
- Event-driven: `interest.created` → create room.
- Events: `message.sent`.

**Done = real-time chat between matched users.**

### Phase 5 — Search + Media (Week 12)
- `search-svc`: index `post.created` events.
- `media-svc`: signed S3 uploads, image transforms.

### Phase 6 — Trust + Safety (Week 13–14)
- `moderation-svc`: AI scan on post create, holds pending until pass.
- Report + block flows wired across services.
- Admin-bff + admin dashboard.

### Phase 7 — Hardening (Week 15–16)
- Circuit breakers (`opossum`) on every gRPC client.
- Rate limits per endpoint at gateway + per service.
- Backup + restore drill each DB.
- Chaos test: kill one svc, verify graceful degrade.
- SLO dashboards.

### Phase 8 — Production Deploy (Week 17)
- K3s or managed K8s.
- Helm charts deployed via ArgoCD.
- TLS via cert-manager.
- Staging + prod envs.

---

## 14. Common Pitfalls (Avoid)

1. **Skipping outbox pattern** → events lost when NATS down between DB commit and publish. Always use outbox.
2. **Cross-service DB reads** → coupling nightmare. Always RPC or event.
3. **Synchronous chains** (svc A → B → C → D blocking) → cascading failures. Break with events where possible.
4. **No idempotency** → duplicate events double-process. Always check `processed_events`.
5. **Missing trace propagation** → debugging impossible. Verify `traceparent` flows through events too (NATS header).
6. **Shared database "just to start"** → migration path painful later. Separate from day 1.
7. **Logging full payloads** → PII leak, log volume explosion. Log IDs + status, not bodies.
8. **No version on proto package** → breaking change kills consumers silently. Always `aroundu.<svc>.v1`.
9. **Auto-retry without backoff + jitter** → thundering herd brings down recovered service. Use exponential backoff + jitter.
10. **Letting one service own multiple bounded contexts** → it becomes mini-monolith. Split early when responsibilities diverge.

---

## 15. Definition of Done (per feature)

Feature ships when:
- [ ] Proto + zod schemas defined in `packages/`.
- [ ] Service implements with unit + integration tests passing.
- [ ] OTel spans visible end-to-end in Jaeger.
- [ ] Errors return proper code + status.
- [ ] Events published (if applicable) + consumers idempotent.
- [ ] Outbox used for DB-triggered events.
- [ ] Health checks return correct state.
- [ ] Docs updated in service `README.md` (endpoints, events, env).
- [ ] Helm chart values reviewed.
- [ ] Manual smoke test via web app.

---

## 16. Reference Commands

```bash
# Codegen all protos
pnpm proto:gen

# Run migrations all services
pnpm -r --filter "./services/*" db:migrate

# Run one service in dev
pnpm --filter post-svc dev

# Test changed services only
turbo test --filter='...[origin/main]'

# Build all images
turbo build:docker

# Lint + typecheck
pnpm lint && pnpm typecheck

# Local stack up
docker compose -f infra/docker-compose.dev.yml up -d

# Tail logs of one service
docker compose logs -f post-svc
```

---

Next: scaffold Phase 0. Confirm + I generate boilerplate.
