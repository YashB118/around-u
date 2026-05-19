# AroundU — Backend Implementation Phases

Step-by-step build plan. One phase per session. Each phase = self-contained slice that ships working code.

Pairs with [BACKEND.md](BACKEND.md).

---

## How to use this file

1. Read phase you're about to start.
2. Gather "What You Provide" items first. Don't skip — phase blocks without them.
3. Copy the **"Prompt for Claude"** block at end of phase.
4. Paste into a fresh Claude Code session at repo root.
5. Review generated code, run tests, confirm acceptance criteria pass.
6. Commit. Move to next phase.

**Rule**: one phase per session keeps context clean. Don't mash phases together.

---

## Pre-Phase 0 — Account + Tool Setup (Once)

Do this once before Phase 0. Takes ~30 min.

### What you need to do

1. **Install local tools**
   - Node.js 22 LTS — https://nodejs.org
   - pnpm 9+ — `npm i -g pnpm`
   - Docker Desktop — https://docker.com
   - Git
   - VS Code (or your editor)

2. **Create accounts (free tiers fine for now)**
   - GitHub — for repo + CI
   - Twilio — phone OTP (need verified phone for trial)
   - Cloudflare R2 OR AWS S3 — media storage (R2 cheaper)
   - Sentry — error tracking
   - PostHog — analytics
   - Doppler — secrets (optional, can use `.env` for now)
   - Cloudflare — DNS + CDN later (skip if no domain yet)

3. **Generate keys**
   - `openssl genrsa -out jwt-private.pem 2048`
   - `openssl rsa -in jwt-private.pem -pubout -out jwt-public.pem`
   - Save both. Don't commit to git.
   - VAPID keys for web push: `npx web-push generate-vapid-keys`

4. **Pick pilot city**
   - One city only. Where you live ideally.
   - Get its polygon: download from https://nominatim.openstreetmap.org or OpenStreetMap relation.
   - Save as GeoJSON file `pilot-city.geojson`.

### Confirm before Phase 0

- [ ] Node, pnpm, Docker installed (`node -v`, `pnpm -v`, `docker -v` all return versions)
- [ ] GitHub account ready, repo name decided (e.g. `aroundu`)
- [ ] Twilio account SID + auth token written down
- [ ] JWT key pair generated, files saved locally
- [ ] Pilot city name + GeoJSON polygon saved
- [ ] R2 or S3 bucket created, access keys saved

---

## Phase 0 — Foundation + Reference Service

**Goal**: monorepo scaffolded, all infra running locally, one example service (`hello-svc`) wired with every cross-cutting concern. Pattern proven so copying it = new service in 1 hour.

### What You Provide

- Empty GitHub repo URL (e.g. `git@github.com:you/aroundu.git`)
- JWT public + private key file contents (paste into chat or place at `infra/keys/`)

### What Gets Built

- pnpm workspace + Turborepo config
- `packages/` shared packages scaffold: `config`, `errors`, `logger`, `otel`, `auth-utils`, `events`, `proto`, `proto-gen`, `testing`
- `infra/docker-compose.dev.yml` with: Postgres 16 + PostGIS, Redis 7, NATS JetStream, Jaeger, Prometheus, Grafana, Loki, Meilisearch
- `infra/traefik/` config
- `services/hello-svc/` complete: NestJS + gRPC + Prisma + OTel + tests + Dockerfile + Helm
- `.github/workflows/ci.yml`: lint, typecheck, test, build images
- Root scripts: `pnpm proto:gen`, `pnpm dev:infra`, `pnpm dev:hello`

### Acceptance Criteria

- [ ] `pnpm install` succeeds from clean clone
- [ ] `docker compose -f infra/docker-compose.dev.yml up -d` brings all infra healthy
- [ ] `pnpm dev:hello` starts hello-svc, listens on gRPC port 4000
- [ ] `curl http://localhost:8080/hello/ping` via Traefik returns `{ok:true}`
- [ ] Jaeger UI (http://localhost:16686) shows trace for the request
- [ ] Prometheus (http://localhost:9090) shows hello-svc metrics
- [ ] `pnpm test` green
- [ ] CI passes on push

### Prompt for Claude (Phase 0)

```
I am building AroundU, a hyperlocal social networking app, per spec in
BACKEND.md (microservices, NestJS + TypeScript + gRPC + NATS, monorepo).

Initialize Phase 0: Foundation + reference service.

Generate the full monorepo scaffold in current directory:

1. pnpm-workspace.yaml + turbo.json + root package.json + tsconfig.base.json
   + .gitignore + .editorconfig + .nvmrc (node 22) + .prettierrc + .eslintrc.cjs
   shared across all workspaces.

2. packages/ with these workspaces (each its own package.json + tsconfig + src):
   - @aroundu/config — zod env loader
   - @aroundu/errors — AppError class + error code enum + gRPC/HTTP status mapping
   - @aroundu/logger — pino + OTel correlation
   - @aroundu/otel — NodeSDK setup, exports tracer + meter
   - @aroundu/auth-utils — JWT verify (RS256), inject user types
   - @aroundu/events — base event envelope, NATS publisher/consumer helpers
   - @aroundu/proto — empty for now (proto files go here)
   - @aroundu/proto-gen — placeholder, will hold generated TS
   - @aroundu/testing — Testcontainers helpers (postgres, redis, nats)

3. infra/:
   - docker-compose.dev.yml with: postgres-16 + postgis, redis-7, nats-jetstream,
     jaeger-all-in-one, prometheus, grafana, loki, promtail, meilisearch
   - traefik/ config routing /hello/* to hello-svc:4000
   - keys/ directory with .gitkeep (I will place jwt-private.pem + jwt-public.pem here)

4. services/hello-svc/ — full reference service:
   - NestJS 10 app exposing gRPC (HelloService.Ping) + HTTP /healthz + /readyz
   - Prisma with a trivial Hello model (id, message, createdAt)
   - OTel instrumentation initialized in main.ts before NestJS bootstrap
   - pino logger via @aroundu/logger
   - config via @aroundu/config (zod-validated env)
   - Error filter using @aroundu/errors
   - Unit tests (Vitest) + one integration test using Testcontainers
   - Dockerfile multi-stage (build → distroless run)
   - Helm chart skeleton at infra/helm/hello-svc/
   - proto file at packages/proto/hello.proto

5. .github/workflows/ci.yml — pnpm install → turbo lint typecheck test → build images.

6. Root scripts in package.json:
   - dev:infra → docker compose up
   - dev:hello → turbo run dev --filter hello-svc
   - proto:gen → ts-proto codegen pipeline
   - db:migrate → prisma migrate per service
   - lint, typecheck, test

7. README.md at root with first-time setup steps.

Acceptance: pnpm install + docker compose up + pnpm dev:hello → curl
http://localhost:8080/hello/ping returns 200, trace visible in Jaeger.

Follow conventions in BACKEND.md exactly: kebab-case files, named exports,
zod everywhere, no `any`. Output complete file tree.
```

---

## Phase 1 — Identity (auth-svc + user-svc + web-bff stub)

**Goal**: user can sign up via phone OTP, complete profile, log in, log out.

### What You Provide

- Twilio Account SID + Auth Token + verified Twilio phone number (sender)
- Decision: minimum age requirement (default 16)
- Decision: countries allowed at launch (default: pilot country only)

### What Gets Built

- `services/auth-svc/` — phone OTP, JWT issue/refresh, sessions in Redis
- `services/user-svc/` — User profile CRUD, follow, block
- `services/web-bff/` — first tRPC routers: `auth.requestOtp`, `auth.verifyOtp`, `auth.refresh`, `auth.me`, `auth.logout`, `user.update`, `user.get`, `user.follow`, `user.unfollow`, `user.block`
- gateway routing: `/api/trpc/*` → web-bff
- Events emitted: `user.created`, `user.verified`, `user.blocked`
- OTel traces flow client → gateway → bff → auth-svc + user-svc

### Acceptance Criteria

- [ ] `curl` flow: requestOtp → check Twilio log → verifyOtp returns tokens
- [ ] JWT validates at gateway, `x-user-id` reaches services
- [ ] Profile update mutates user-svc DB, returns updated data
- [ ] Refresh token rotation works (old refresh invalidated)
- [ ] Rate limit: max 3 OTP per phone per 10 min returns 429
- [ ] Tests green, CI green
- [ ] Trace shows full path in Jaeger

### Prompt for Claude (Phase 1)

```
Continuing AroundU per BACKEND.md and BACKEND_PHASES.md.

Phase 0 is complete (foundation + hello-svc working).
Now implement Phase 1: Identity.

Build:

1. services/auth-svc/
   - gRPC: AuthService.RequestOtp, VerifyOtp, RefreshAccess, Logout, Me
   - Phone OTP: 6-digit, store in Redis `otp:<phone>` TTL 5min, 3 attempts max
   - Twilio integration for SMS send (env: TWILIO_SID, TWILIO_TOKEN, TWILIO_FROM)
   - JWT issue: access (15min, RS256, keys from infra/keys/), refresh (30d, opaque, Redis)
   - Refresh rotation: invalidate old, return new pair
   - Rate limit: 3 OTP/phone/10min via Redis sliding window
   - Prisma model: Session (id, userId, refreshHash, createdAt, expiresAt, revokedAt)
   - Emits: nothing yet (auth-svc doesn't own User)

2. services/user-svc/
   - gRPC: UserService.CreateFromAuth, GetById, GetByPhone, UpdateProfile,
     Follow, Unfollow, Block, Unblock, ListFollowers, ListFollowing
   - Prisma models: User (id, phone, name, avatarUrl, bio, cityId, homeGeo,
     verifiedAt, createdAt), Follow (followerId, followedId), Block (blockerId, blockedId)
   - User created via gRPC call from auth-svc on first OTP verify
   - Emits: user.created, user.verified, user.blocked (outbox pattern)

3. services/web-bff/
   - NestJS + tRPC + superjson
   - tRPC routers: auth (requestOtp, verifyOtp, refresh, me, logout),
     user (get, update, follow, unfollow, block)
   - gRPC clients to auth-svc + user-svc (codegen via ts-proto)
   - Passes traceparent, x-user-id through
   - Sets httpOnly refresh cookie on verifyOtp success

4. Update traefik to route /api/trpc/* → web-bff:4100, validate JWT (skip for
   /auth/* endpoints), inject x-user-id + x-user-roles.

5. packages/events/src/user.ts — UserCreated, UserVerified, UserBlocked zod schemas.

6. Outbox pattern in user-svc:
   - outbox table in Prisma
   - service writes user + outbox row in same tx
   - background publisher (BullMQ in same service) polls outbox → NATS → marks sent

7. Tests:
   - auth-svc unit: OTP gen/verify, rate limit, JWT issue
   - auth-svc integration: full OTP flow with Testcontainers
   - user-svc unit + integration
   - web-bff e2e: signup → me → update profile

8. Update docker-compose.dev.yml + helm charts for new services.

9. Update root README with auth flow + Twilio setup notes.

Provide me Twilio + JWT key placement instructions if I haven't placed them.

Acceptance: I can curl through gateway, get OTP via Twilio (or trial test),
verify, get tokens, call /me, update profile, logout. Full trace in Jaeger.

Follow BACKEND.md conventions strictly. No deviation.
```

---

## Phase 2 — Location + Posts (geo-svc + post-svc)

**Goal**: user creates post in their city; others list posts by city + radius.

### What You Provide

- Pilot city GeoJSON polygon (file path or paste contents)
- Categories list (default: `sports`, `study`, `shop`, `event`, `lost_found`, `activity`)
- Decision: max post lifetime (default 7 days)
- Decision: default search radius in meters (default 5000)

### What Gets Built

- `services/geo-svc/` — City + Neighborhood with PostGIS polygons, IP→city (MaxMind GeoLite2), point→city
- `services/post-svc/` — Post CRUD, expiry job, list by city + radius (PostGIS `ST_DWithin`)
- `web-bff` tRPC: `geo.detectCity`, `geo.listCities`, `post.create`, `post.get`, `post.listByCity`, `post.listNearby`, `post.delete`
- Events: `post.created`, `post.expired`, `post.deleted`
- Seed script imports your pilot city polygon

### Acceptance Criteria

- [ ] `geo.detectCity` returns pilot city for an IP inside it
- [ ] Create post with lat/lng → stored as `geography(Point, 4326)`
- [ ] List nearby returns posts within radius, ordered by distance
- [ ] Expired posts hidden from list (status=expired job runs every 5min)
- [ ] Cross-city posts not returned
- [ ] Trace + events visible

### Prompt for Claude (Phase 2)

```
Continuing AroundU. Phase 1 done.

Phase 2: Location + Posts.

Build:

1. services/geo-svc/
   - Prisma + PostGIS: City (id, name, slug, country, polygon geography(Polygon,4326)),
     Neighborhood (id, cityId, name, polygon)
   - gRPC: GeoService.DetectCityByIp, DetectCityByPoint, ListCities, GetCityById,
     GetCityBySlug, ListNeighborhoods
   - MaxMind GeoLite2 city DB downloaded on first boot to /data
   - Seed script: imports pilot city polygon from infra/seed/pilot-city.geojson
     (I will place file there)

2. services/post-svc/
   - Prisma + PostGIS: Post (id, userId, cityId, category, title, body, tags string[],
     geo geography(Point,4326), radiusM, startsAt, expiresAt, status enum
     (pending|active|expired|removed), createdAt, updatedAt, deletedAt)
   - Indexes: GIST(geo), cityId+status+expiresAt, userId, category
   - gRPC: PostService.Create, GetById, ListByCity (filters: category, tags,
     radius, paginated), ListNearby (point + radius), ListByUser, Delete, Expire
   - Validation: title 3-120 chars, body ≤2000, max 5 tags, expiresAt ≤ now+7d
   - Background job (BullMQ): every 5min mark expired posts status=expired,
     emit post.expired
   - Calls geo-svc on create to validate point inside city polygon
   - Emits: post.created, post.expired, post.deleted (outbox)

3. web-bff additions:
   - tRPC routers: geo.* (detectCity, listCities), post.* (create, get,
     listByCity, listNearby, delete)
   - Server-side input zod validation (categories enum from shared package)

4. packages/events/src/post.ts — PostCreated, PostExpired, PostDeleted.

5. packages/shared-types — categories enum (single source of truth for
   web + backend).

6. Tests:
   - geo-svc: polygon contains point, IP lookup
   - post-svc: create within city OK, outside city rejected, radius search
     returns correct distance-ordered
   - e2e via web-bff: end-to-end post creation + listing

7. Seed: pilot city + 10 demo posts spread across city.

8. Update docker-compose, helm, README.

Ask me to place pilot-city.geojson before running seed. I will also confirm:
- Pilot city name + country
- Categories list (default: sports, study, shop, event, lost_found, activity)
- Max post lifetime (default 7d)
- Default search radius meters (default 5000)

Acceptance: I can list cities, detect mine by IP, create a post in my city,
list posts within 5km of a point. Events visible in NATS, traces in Jaeger.

Follow BACKEND.md conventions.
```

---

## Phase 3 — Engagement (interest-svc + feed-svc + notification-svc)

**Goal**: User B clicks "I'm in" on User A's post; User A gets notification; per-user feed precomputed in Redis.

### What You Provide

- VAPID public + private keys (generated in Pre-Phase 0)
- Decision: notification types to enable (default: interest, new_match, message, follow)
- Decision: feed ranking (default: simple recency + distance, no ML)
- SendGrid OR Resend API key for email digests (Resend recommended, free tier)

### What Gets Built

- `services/interest-svc/` — Interest model, "I'm in" creates Interest + emits event
- `services/feed-svc/` — listens to `post.created`, fans out to nearby users' Redis feeds
- `services/notification-svc/` — listens to all relevant events, web push + in-app + email
- tRPC: `interest.express`, `interest.listForPost`, `interest.listMine`, `feed.get`, `notification.list`, `notification.markRead`, `push.subscribe`

### Acceptance Criteria

- [ ] User B clicks interested → Interest row + event → User A sees notification
- [ ] User A's feed includes new posts from nearby users in real time
- [ ] Web push delivered (test via DevTools)
- [ ] Email digest sent on schedule
- [ ] Mark read updates badge

### Prompt for Claude (Phase 3)

```
Continuing AroundU. Phases 0-2 done.

Phase 3: Engagement.

Build:

1. services/interest-svc/
   - Prisma: Interest (id, postId, userId, message, status enum
     (pending|accepted|rejected|withdrawn), createdAt)
   - gRPC: InterestService.Express, Withdraw, UpdateStatus,
     ListForPost, ListMine
   - Validation: cannot express interest on own post, one interest per
     (postId,userId), check post is active via gRPC to post-svc
   - Emits: interest.expressed, interest.withdrawn, interest.accepted, interest.rejected

2. services/feed-svc/
   - No SQL DB. Redis only.
   - Consumes: post.created, post.expired, post.deleted, user.followed,
     user.blocked
   - On post.created: look up users in same city within radius (call geo-svc
     + user-svc), for each active user push postId to their Redis ZSET
     `feed:<userId>` with score = createdAtMs - distanceMeters
   - On post.expired/deleted: remove from all feeds via secondary index
   - gRPC: FeedService.Get (userId, cursor, limit) returns paginated postIds,
     hydrated via post-svc batch get
   - "Active user" = logged in last 7d (track in Redis `active:<userId>` on
     each tRPC call from BFF)
   - Ranking: simple score (recency - distance penalty). Document for future ML.

3. services/notification-svc/
   - Prisma: Notification (id, userId, type, payload jsonb, read enum, createdAt),
     PushSubscription (id, userId, endpoint, keys jsonb)
   - Consumes: interest.expressed, interest.accepted, post.expired,
     user.followed (and later message.sent)
   - Per notification: create row + send web push (web-push lib with VAPID)
     + queue email digest
   - gRPC: NotificationService.List, MarkRead, MarkAllRead, Subscribe (push),
     Unsubscribe, GetUnreadCount
   - Email: daily digest via BullMQ cron, uses Resend (env: RESEND_API_KEY)
   - VAPID keys from env VAPID_PUBLIC + VAPID_PRIVATE

4. web-bff:
   - tRPC routers: interest.*, feed.*, notification.*, push.subscribe/unsubscribe

5. packages/events: add interest.ts, notification.ts schemas.

6. Tests:
   - interest-svc: express, dedupe, own-post rejected
   - feed-svc: post.created fans out to right users only, expired removed
   - notification-svc: event → row created + push sent (mock web-push)
   - e2e: User A creates post, User B in same city sees in feed, expresses
     interest, User A gets notification.

7. Update docker-compose, helm, README.

I will provide:
- VAPID public + private keys (paste here when asked)
- Resend API key
- Confirmation on notification types + feed ranking defaults

Acceptance: Two test users in same city, one posts, other sees in feed +
expresses interest, first gets push notification. Logs + traces clean.

Follow BACKEND.md conventions.
```

---

## Phase 4 — Chat (chat-svc)

**Goal**: When User B's interest is accepted, a chat room opens. Real-time messaging.

### What You Provide

- Decision: message retention (default 90 days, then archive)
- Decision: allow images in chat (default yes, via media-svc signed URLs)
- Decision: max message length (default 2000 chars)

### What Gets Built

- `services/chat-svc/` — MongoDB for rooms + messages, Socket.IO server, REST + gRPC for history
- Event-driven room creation from `interest.accepted`
- Presence (online/typing) in Redis
- tRPC: `chat.listRooms`, `chat.getRoom`, `chat.getMessages` (paginated history)
- Socket events: `join`, `leave`, `message`, `typing`, `read`

### Acceptance Criteria

- [ ] Interest accepted → chat room auto-created
- [ ] Two browsers exchange messages real-time
- [ ] History paginated correctly
- [ ] Online + typing indicators work
- [ ] Read receipts update message status

### Prompt for Claude (Phase 4)

```
Continuing AroundU. Phases 0-3 done.

Phase 4: Chat.

Build:

1. services/chat-svc/
   - MongoDB (Mongoose):
     - Room (id, postId, participantIds string[], createdAt, lastMessageAt, lastMessagePreview)
     - Message (id, roomId, senderId, body, attachments[], readBy string[], createdAt, deletedAt)
   - Indexes: Room.participantIds + lastMessageAt desc, Message.roomId + createdAt
   - Redis for presence: `presence:<userId>` SET TTL 30s on heartbeat
   - Socket.IO server on port 4007 (auth via JWT in connection handshake)
   - gRPC: ChatService.GetRoom, ListRoomsForUser, GetMessages (cursor),
     SendMessage (also via socket), MarkRead
   - Socket events: join(roomId), leave(roomId), message(roomId, body, attachments),
     typing(roomId, isTyping), read(roomId, messageId)
   - Consumes: interest.accepted → create Room + emit room.created
   - Emits: message.sent, room.created (NATS, for notification-svc fanout)
   - Max message length 2000 chars
   - Image attachments: store mediaId from media-svc (built in Phase 5; for now,
     accept media URLs)

2. Add docker-compose service for mongodb-7.

3. web-bff:
   - tRPC routers: chat.listRooms, chat.getRoom, chat.getMessages
   - No socket via tRPC; web connects directly to chat-svc:4007 with JWT

4. packages/events: chat.ts (MessageSent, RoomCreated).

5. notification-svc updates:
   - Consume message.sent → if recipient not in room presence, send push.

6. Tests:
   - chat-svc unit: message create/read, room create from event
   - integration: socket connect, join room, message broadcast to other socket
   - e2e: full match flow → chat room created → 2 clients exchange messages

7. Update docker-compose, helm, README.

I will confirm:
- Message retention (default 90d)
- Allow image attachments (default yes)
- Max message length (default 2000)

Acceptance: 2 browsers logged in as different users, after match → both see
chat room → live message exchange → typing indicator → read receipt updates.

Follow BACKEND.md conventions.
```

---

## Phase 5 — Search + Media (search-svc + media-svc)

**Goal**: Posts indexed in Meilisearch, searchable. Image uploads via signed URLs.

### What You Provide

- Cloudflare R2 / AWS S3 bucket name + access key + secret + region + endpoint
- Decision: max image size (default 10MB)
- Decision: image transformations needed (default: thumb 200, small 480, medium 960, large 1920)

### What Gets Built

- `services/search-svc/` — wraps Meilisearch, indexes posts via events, search API
- `services/media-svc/` — signed upload URLs, post-upload transform pipeline, virus scan optional
- tRPC: `search.posts`, `search.users`, `media.requestUpload`, `media.complete`, `media.get`

### Acceptance Criteria

- [ ] Search "badminton" returns matching posts in pilot city
- [ ] Filter by category + tags works
- [ ] Image upload: request URL → PUT direct to S3 → confirm → get back transformed URLs
- [ ] Transformations generated async, accessible via CDN URL

### Prompt for Claude (Phase 5)

```
Continuing AroundU. Phases 0-4 done.

Phase 5: Search + Media.

Build:

1. services/search-svc/
   - Wraps Meilisearch client
   - Consumes: post.created, post.updated, post.expired, post.deleted,
     user.created, user.updated
   - On post.created: upsert into "posts" index with {id, userId, cityId,
     category, title, body, tags, geo (for geo filter), createdAtMs}
   - Search settings: searchable [title, body, tags], filterable [cityId,
     category, tags, createdAtMs], sortable [createdAtMs]
   - gRPC: SearchService.SearchPosts (q, cityId, category?, tags?, radius?,
     limit, offset), SearchUsers
   - Reindex command: full rebuild via post-svc gRPC stream
   - Idempotent (use processed_events table in PG or eventId in Meili meta)

2. services/media-svc/
   - Prisma: Media (id, userId, kind enum (avatar|post|chat), key string,
     mimetype, sizeBytes, status enum (pending|ready|failed),
     variants jsonb {thumb, small, medium, large}, createdAt)
   - S3/R2 client (AWS SDK v3 with custom endpoint for R2)
   - gRPC: MediaService.RequestUpload (returns presigned PUT URL + mediaId),
     CompleteUpload (mediaId), GetById, ListByUser, Delete
   - Validation: mimetype whitelist (image/jpeg, image/png, image/webp),
     max size 10MB
   - On CompleteUpload: enqueue BullMQ job → use sharp to generate variants,
     upload back to S3 with keys `<mediaId>/thumb.webp` etc, update DB status=ready
   - Optional: ClamAV scan step (skip for now, document hook)
   - CDN URL pattern: returned per variant, prefer R2/Cloudflare CDN public URL
   - Emits: media.uploaded, media.ready

3. web-bff:
   - tRPC routers: search.*, media.requestUpload, media.complete, media.get

4. Updates:
   - post-svc: accept mediaIds[] on create, validates via media-svc gRPC,
     stores in Post.mediaIds
   - user-svc: avatarMediaId field on User
   - chat-svc: message attachments accept mediaIds[]

5. Tests:
   - search-svc: index from event, search returns expected, filter works
   - media-svc: request URL valid signature, complete triggers transform,
     variants accessible
   - e2e: upload image → use as avatar → see avatar URL on profile

6. Update docker-compose (Meilisearch already there), helm, README.

I will provide:
- R2 or S3: bucket name, region, endpoint URL, access key, secret key
- Confirmation: max size 10MB, variants {200, 480, 960, 1920}

Acceptance: Search for posts works with filters. Upload image via 3-step
flow, see transformed thumbnails on post card.

Follow BACKEND.md conventions.
```

---

## Phase 6 — Trust + Safety (moderation-svc + reports + admin-bff)

**Goal**: AI auto-moderation on post create, human moderator queue, report + block flows, admin dashboard.

### What You Provide

- OpenAI API key (or Anthropic; choose one) for moderation endpoint
- Decision: auto-publish threshold (default 0.9 confidence)
- Decision: identity verification provider (default: skip for now, Persona/Stripe Identity later)
- List of initial moderator user IDs/phones (you + trusted person)

### What Gets Built

- `services/moderation-svc/` — AI scan on `post.created`, holds post in pending until pass/fail
- `services/user-svc` additions — Report model + endpoints
- `services/admin-bff/` — protected by `admin` role, exposes moderation queue, report queue, user search, post search, hide/remove actions
- tRPC: `report.create`, `report.listForAdmin`, `moderation.approve`, `moderation.reject`

### Acceptance Criteria

- [ ] New post starts in `pending`, becomes `active` after AI pass
- [ ] Flagged content held in queue
- [ ] Admin can approve/reject from admin-bff
- [ ] Report flow stores + notifies moderators
- [ ] Blocked user's content not in feed/search

### Prompt for Claude (Phase 6)

```
Continuing AroundU. Phases 0-5 done.

Phase 6: Trust + Safety.

Build:

1. services/moderation-svc/
   - Prisma: ModerationDecision (id, targetType enum (post|message|profile),
     targetId, decision enum (auto_approve|auto_reject|manual_pending|
     manual_approve|manual_reject), score, categories jsonb, reviewerId?,
     notes?, createdAt)
   - Consumes: post.created (starts moderation)
   - Calls OpenAI moderation API (env: OPENAI_API_KEY)
     - score < 0.5 → auto_approve → call post-svc UpdateStatus(active) →
       emit post.approved
     - score > 0.9 → auto_reject → emit post.rejected, notify user
     - between → manual_pending → enters queue
   - gRPC: ModerationService.GetQueue (paginated), Approve (decisionId, reviewerId),
     Reject (decisionId, reviewerId, reason), ReScan
   - Background: re-scan top trending posts daily

2. user-svc additions:
   - Prisma: Report (id, reporterId, targetType, targetId, reason enum (spam|
     harassment|inappropriate|fake|other), description, status enum
     (open|reviewing|actioned|dismissed), createdAt)
   - gRPC: UserService.CreateReport, ListReports (admin), ResolveReport

3. post-svc:
   - Default status = pending on create
   - Add UpdateStatus gRPC, only callable by moderation-svc
   - Filter active-only in ListByCity/ListNearby

4. feed-svc:
   - Consume post.approved (not just post.created) to fan out
   - On post.rejected: remove from feeds

5. services/admin-bff/
   - tRPC routers (admin role required, JWT role check):
     - moderation: listQueue, approve, reject
     - report: list, resolve
     - user: search, viewDetails, ban, unban, verify
     - post: search, hide, remove
   - Runs on port 4101

6. Gateway:
   - Route /admin/* → admin-bff (role=admin required)

7. Update user-svc with `banned` flag, ban propagates: user can't post/interact.

8. Tests:
   - moderation-svc: clean post → auto_approve; toxic post → auto_reject;
     borderline → queue
   - report flow end-to-end
   - admin actions effective (banned user blocked from post create)

9. Update docker-compose, helm, README.

I will provide:
- OpenAI API key (or Anthropic; recommend OpenAI moderation as it's free)
- Initial admin user phones (will mark them admin in seed)
- Decision on auto thresholds

Acceptance: Submit spam-like post → held → I approve in admin → goes live.
Real report flow → appears in admin queue.

Follow BACKEND.md conventions.
```

---

## Phase 7 — Hardening (resilience + observability + safety)

**Goal**: Production-readiness. Circuit breakers, rate limits, backups, chaos test, SLOs.

### What You Provide

- Decision: SLO targets (default: 99.5% availability, p95 < 500ms BFF)
- Backup destination (default: same R2 bucket, separate prefix)
- Decision: alert channel (Slack webhook URL, or email)

### What Gets Built

- Circuit breakers (`opossum`) on every gRPC client + fallback behaviors
- Rate limits per endpoint at gateway + per-service
- Backup scripts per DB → S3/R2, restore drill documented
- Chaos test script: kills random service, asserts critical paths still work
- Grafana SLO dashboards
- Alert rules in Prometheus → Alertmanager → Slack
- Sentry wired in every service

### Acceptance Criteria

- [ ] Kill post-svc → feed still loads from cache, error UI for new posts
- [ ] Spam endpoint → 429 returned, alert fires
- [ ] Restore drill: drop DB, restore from backup, app works
- [ ] Grafana shows per-service SLOs

### Prompt for Claude (Phase 7)

```
Continuing AroundU. Phases 0-6 done.

Phase 7: Hardening.

Build:

1. Resilience:
   - opossum circuit breaker wrapper in packages/grpc-client (shared)
     - timeout 5s, errorThresholdPercentage 50, resetTimeout 30s
     - Fallback hooks per call site (return cached, return empty, throw 503)
   - Retries with exponential backoff + jitter for transient errors only
   - Bulkhead via gRPC client connection pool config

2. Rate limits:
   - Gateway level (Traefik plugin or NestJS gateway): per-IP global,
     per-user per-endpoint
   - Service-level (Redis sliding window in @aroundu/rate-limit shared package):
     - auth.requestOtp: 3/phone/10min
     - post.create: 10/user/hour
     - interest.express: 30/user/day
     - chat.message: 60/user/minute
     - report.create: 10/user/day

3. Backups:
   - infra/scripts/backup-pg.sh per Postgres DB → pg_dump → upload to R2 with timestamp
   - infra/scripts/backup-mongo.sh for chat
   - infra/scripts/backup-redis.sh (RDB snapshot)
   - GitHub Actions cron: nightly backup, retain 30d daily + 12 monthly
   - infra/docs/restore.md with drill procedure

4. Chaos:
   - tools/chaos/kill-random.sh kills random service
   - tools/chaos/scenarios/*.spec.ts using Playwright + service kills
   - Verify: feed loads (cached), profile loads, chat shows offline state
     gracefully

5. Observability:
   - Grafana dashboards in infra/grafana/dashboards/:
     - per-service: req rate, error rate, p50/p95/p99, saturation
     - business: signups/day, posts/day, interests/day, matches/day
   - SLO definitions in infra/slo.yaml + sloth rules → Prometheus
   - Sentry SDK in every service (env: SENTRY_DSN_*)
   - Alertmanager → Slack webhook (env: SLACK_WEBHOOK)
   - Alert rules: high error rate, latency breach, DB connection pool exhausted,
     queue depth high

6. Tests:
   - Chaos scenarios automated, run nightly in CI
   - Restore drill runbook tested manually, documented

7. Update README + runbooks at infra/runbooks/.

I will provide:
- Slack webhook URL for alerts
- Sentry DSNs (one project per service or one shared)
- SLO target confirmation (default 99.5% avail, p95 < 500ms BFF)

Acceptance: Manual chaos test (kill post-svc) → feed still shows cached
posts, sensible error UX for create. Backup script runs, restore drill
passes. Grafana dashboard live.

Follow BACKEND.md conventions.
```

---

## Phase 8 — Production Deploy

**Goal**: App live on a real domain with TLS, K8s, GitOps.

### What You Provide

- Domain name (e.g. `aroundu.app`) + DNS provider access (Cloudflare recommended)
- Cloud provider chosen (DigitalOcean K8s cheapest, ~$30/mo for control plane; or Hetzner cheaper)
- Budget: $50-150/mo to start
- Final review of compliance basics: privacy policy + terms of service URLs

### What Gets Built

- K3s or managed K8s cluster bootstrapped
- Helm umbrella chart for all services
- ArgoCD installed, watching `infra/k8s/overlays/prod`
- cert-manager + Let's Encrypt for TLS
- External Secrets Operator pulling from Doppler/Vault
- Production env values reviewed (secrets, DB URLs, S3 endpoints, real Twilio)
- Staging env mirroring prod, deploy-on-merge to main
- Domain + Cloudflare DNS + WAF rules

### Acceptance Criteria

- [ ] `https://aroundu.app` resolves, valid cert, app loads
- [ ] Signup via real Twilio works
- [ ] Push notification works on real phone (PWA installed)
- [ ] Monitoring dashboards accessible internally
- [ ] CI auto-deploys staging on merge

### Prompt for Claude (Phase 8)

```
Continuing AroundU. Phases 0-7 done. Ready for production deploy.

Phase 8: Production Deploy.

Build:

1. Terraform in infra/terraform/:
   - VPC + managed K8s (DigitalOcean default; flag for AWS/GCP later)
   - Managed Postgres (one cluster, separate databases per service)
   - Managed Redis
   - R2/S3 already configured

2. Helm umbrella chart at infra/helm/aroundu/ that depends on per-service charts.

3. infra/k8s/:
   - base/ kustomize per service
   - overlays/staging/ + overlays/prod/

4. ArgoCD:
   - Application manifests in infra/argocd/
   - Auto-sync staging from main branch
   - Manual sync prod from tags

5. cert-manager + Let's Encrypt ClusterIssuer.

6. External Secrets Operator config pulling from Doppler.

7. ingress-nginx or Traefik ingress for *.aroundu.app routing:
   - api.aroundu.app → gateway
   - chat.aroundu.app → chat-svc socket
   - admin.aroundu.app → admin-bff

8. Cloudflare:
   - DNS records (Terraform)
   - WAF rules (basic OWASP, rate limit)
   - R2 bucket public URL config

9. CI/CD updates:
   - On merge to main: build images, push to registry, bump staging tag,
     ArgoCD syncs
   - Manual gate for prod (PR to infra/argocd/prod-version.yaml)

10. Runbooks updated for prod:
    - Deploy procedure
    - Rollback (ArgoCD rollback)
    - Incident response
    - On-call rotation template

11. Production checklist before flipping DNS:
    - [ ] All services scaled to 2+ replicas
    - [ ] DB backups verified
    - [ ] Secrets rotated from dev values
    - [ ] Twilio upgraded from trial
    - [ ] Sentry projects per service
    - [ ] PostHog production project
    - [ ] Privacy policy + ToS pages live
    - [ ] DMCA/abuse contact email set up
    - [ ] App store / TestFlight prep (Phase 9)

I will provide:
- Domain name
- Cloud provider chosen
- Doppler workspace token (or alternate secrets store)
- Cloudflare API token
- Final confirmation on cluster sizing (recommend: 3x s-4vcpu-8gb DO nodes)

Acceptance: I can hit https://aroundu.app, signup with real phone, create
post, see in feed. Monitoring live. Staging auto-deploys.

Follow BACKEND.md conventions.
```

---

## Cross-Phase Reminders

- Every phase: run full test suite before commit.
- Every phase: update `README.md` with new env vars + endpoints.
- Every phase: tag git commit `phase-N-complete`.
- If a phase blocks because something from "What You Provide" is missing, **pause**. Don't let Claude mock or invent values that should be real.
- Keep a `DECISIONS.md` log of every decision you made (default vs custom) so future-you remembers why.

---

## After Phase 8

- **Phase 9 — Mobile App** (Expo, separate plan; pair with frontend phases).
- **Phase 10 — Growth features** (referral, promoted posts, business profiles).
- **Phase 11 — Scale** (sharding, read replicas, multi-region).

Each later phase gets its own document when you reach it.

---

End. Ready to start Phase 0?
