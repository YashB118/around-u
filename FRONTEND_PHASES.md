# AroundU — Frontend Implementation Phases

Step-by-step build plan for the web frontend. One phase per session. Pairs with [FRONTEND.md](FRONTEND.md) and aligns with [BACKEND_PHASES.md](BACKEND_PHASES.md).

---

## How to use this file

1. Read phase before starting.
2. Make sure matching backend phase is shipped + running locally. Frontend phase N needs backend phase N's tRPC endpoints live.
3. Gather "What You Provide" items.
4. Copy **"Prompt for Claude"** block. Paste into fresh Claude Code session at repo root.
5. Review generated code. Run `pnpm --filter web dev`. Click through acceptance criteria.
6. Commit. Next phase.

**Rule**: one phase per session.

---

## Pre-Phase 0 — Design + Account Setup

Do once. ~30 min.

### What you need to do

1. **Brand basics (rough is fine)**
   - App name confirm: AroundU
   - 1 primary color hex (e.g. `#2563EB`)
   - 1 accent color hex
   - Font choice (default: Inter via next/font)
   - Logo: even a placeholder SVG works. Generate via https://realfavicongenerator.net or use text logo.

2. **Accounts (free tiers)**
   - Sentry — frontend project (separate from backend)
   - PostHog — frontend project key
   - Mapbox token (free tier 50k loads/mo) — optional; Leaflet free alternative
   - Vercel account if planning to deploy frontend there (recommend)

3. **Decisions to make**
   - Default language: English only at launch (i18n in Phase 7 if needed)
   - Default theme: light or dark first (default: system, user toggle)
   - PWA install prompt: aggressive or passive (default: passive)

### Confirm before Phase 0

- [ ] Backend Phase 0 done (hello-svc + gateway up locally)
- [ ] Brand colors + name written down
- [ ] Sentry + PostHog frontend keys saved
- [ ] Mapbox token (optional, else Leaflet)

---

## Phase 0 — Scaffold + Provider Setup

**Goal**: `apps/web` lives in monorepo. tRPC connects to `web-bff` health endpoint. Tailwind + shadcn ready. Tests + Storybook + Playwright bootstrapped. One landing page renders.

### What You Provide

- Backend Phase 0 must be running: `docker compose ... up && pnpm dev:hello` works
- Brand color hex codes
- Sentry frontend DSN + PostHog key (can be placeholders if not ready)

### What Gets Built

- `apps/web/` Next.js 15 App Router + React 19 + TS strict
- TailwindCSS 4 + shadcn/ui base components (button, input, dialog, dropdown, toast)
- tRPC client (web + server) wired to `web-bff` (uses hello endpoint to verify)
- TanStack Query provider, hydration setup
- Auth.js skeleton (custom phone OTP provider stub)
- Sentry + PostHog providers
- Storybook 8
- Playwright bootstrapped, one E2E: `/` renders
- Vitest + Testing Library
- ESLint + Prettier (shared root config)
- `lib/env.ts` zod-validated env
- Landing page at `/` with logo + tagline + "Get Started" CTA
- Root layout with provider stack

### Acceptance Criteria

- [ ] `pnpm --filter web dev` boots, `http://localhost:3000` shows landing
- [ ] Browser DevTools: no console errors
- [ ] PostHog network call fires (or skipped if no key)
- [ ] tRPC hits backend hello via BFF, shown in Network tab
- [ ] `pnpm --filter web test` green
- [ ] `pnpm --filter web test:e2e` green
- [ ] `pnpm --filter web storybook` opens with button + input stories

### Prompt for Claude (Phase 0)

```
I am building AroundU per FRONTEND.md (Next.js 15 App Router + TS, monorepo
shared with backend). Backend Phase 0 is complete and running locally.

Initialize Frontend Phase 0: scaffold + provider setup.

Generate apps/web/ in the existing monorepo:

1. apps/web/ with Next.js 15 (App Router, React 19, TS strict), package.json
   wired into pnpm workspace, depending on:
   - @aroundu/shared-types (create empty package now)
   - @aroundu/proto-gen (from backend, type-only import)
   - @aroundu/errors

2. Styling: TailwindCSS 4 + shadcn/ui init. shadcn components: button, input,
   label, dialog, dropdown-menu, sonner (toast), skeleton, badge, avatar,
   form (react-hook-form integration), tooltip, sheet, tabs, switch.
   Configure tailwind.config.ts with brand tokens — I will provide hex
   colors (primary, accent). Use Inter via next/font.

3. tRPC + TanStack Query:
   - lib/trpc/server.ts (RSC), lib/trpc/client.ts (client), lib/trpc/provider.tsx
   - superjson transformer
   - Type import from @aroundu/web-bff (declare external type stub now; will
     resolve once web-bff exposes AppRouter type)
   - app/api/trpc/[trpc]/route.ts proxies to http://localhost:4100 (env-driven)

4. Auth scaffold:
   - Auth.js (NextAuth) with credentials provider stub for phone OTP flow
   - lib/auth/session.ts helpers
   - middleware.ts redirects unauthed users from /(app)/* to /login

5. Observability:
   - Sentry @sentry/nextjs init in client + server config
   - PostHog provider (lib/analytics.ts wrapper)

6. lib/env.ts: zod-validated env. Crash on missing. Vars per FRONTEND.md sec 17.

7. App routes:
   - app/layout.tsx — root, provider stack, dark/light theme via class strategy
   - app/error.tsx, app/not-found.tsx
   - app/(marketing)/page.tsx — landing: logo, headline, "Get Started" → /login
   - app/(auth)/login/page.tsx — placeholder
   - app/(app)/feed/page.tsx — placeholder protected
   - app/globals.css with Tailwind directives + CSS vars for theme

8. components/:
   - ui/ shadcn-generated primitives
   - layout/nav-bar.tsx, bottom-nav.tsx, sidebar.tsx (skeletons)
   - common/empty-state.tsx, error-state.tsx, loading-state.tsx
   - theme/theme-provider.tsx, theme-toggle.tsx

9. Storybook 8: stories for button, input, badge, empty-state, error-state.

10. Testing:
    - Vitest config + setup
    - Testing Library example test for button
    - Playwright config + one E2E: visit / and assert headline visible

11. lib/trpc/health-check.ts: server component fetches backend hello.
    Render result on landing as proof of connectivity.

12. PWA preflight (no SW yet): manifest.webmanifest stub, public/icons/ placeholders.

13. Root scripts updates: dev:web, build:web, test:web, lint:web (via turbo).

14. .env.example in apps/web/ with all required vars.

15. apps/web/README.md with run instructions.

I will provide:
- Brand colors: primary hex + accent hex
- Sentry frontend DSN (or "skip" to leave placeholder)
- PostHog public key (or "skip")

Acceptance: pnpm --filter web dev → http://localhost:3000 renders landing
page with tagline, fetches backend hello via BFF (shown as small "API:
healthy" indicator). No console errors. Storybook + tests pass.

Follow FRONTEND.md conventions strictly (kebab-case files, server-by-default,
named exports, zod validation, no `any`).
```

---

## Phase 1 — Auth + Profile UI

**Goal**: Full signup flow: enter phone → receive OTP → verify → onboarding → profile.

### What You Provide

- Backend Phase 1 running (auth-svc + user-svc + web-bff with auth + user tRPC routers)
- Decision: which fields are required in onboarding (default: name, city pick, optional avatar + bio)
- Default avatar placeholder image or rule (default: initial letter on color background)

### What Gets Built

- `(auth)/login` — phone input with country code, validates E.164
- `(auth)/verify` — OTP 6-digit input with paste support + resend countdown
- `(auth)/onboarding` — name, city select (from `geo.listCities` stub or "I'll set later"), optional avatar, optional bio
- `(app)/profile` — view me
- `(app)/profile/edit` — edit form
- `(app)/profile/[userId]` — view other user (follow + block buttons, stubs OK)
- Logout flow
- Session hook + global user state (TanStack Query, not Zustand)
- Toast on auth errors with friendly messages
- middleware enforces auth on `(app)/*`
- Skeleton loaders on profile

### Acceptance Criteria

- [ ] Phone entry → OTP screen → enter code → land on onboarding
- [ ] Onboarding submit → profile page shows entered data
- [ ] Refresh page → still logged in (token refresh works)
- [ ] Edit profile → optimistic update + revalidate
- [ ] Logout clears session, redirects to landing
- [ ] Invalid phone or OTP shows friendly error
- [ ] Rate-limited (429) shows "Too many attempts, try in N minutes"
- [ ] Mobile responsive (375px)

### Prompt for Claude (Phase 1)

```
Continuing AroundU. Frontend Phase 0 done. Backend Phase 1 (auth + user
tRPC) is live.

Implement Frontend Phase 1: Auth + Profile UI.

Build:

1. app/(auth)/login/page.tsx
   - Server component renders client child <PhoneInput />
   - PhoneInput: country code select (default IN, popular at top), phone
     input, E.164 validation via libphonenumber-js, zod schema, react-hook-form
   - Submit: trpc.auth.requestOtp.useMutation → router.push(`/verify?phone=${e164}`)
   - Error handling: friendly toast on rate limit / invalid

2. app/(auth)/verify/page.tsx
   - 6-input OTP component with paste + auto-advance + auto-submit
   - Display masked phone (first 2, last 2)
   - Resend OTP button with 60s countdown
   - On success: trpc returns {accessToken, user, needsOnboarding}
     - new user → push /onboarding
     - existing → push /feed

3. app/(auth)/onboarding/page.tsx
   - Multi-step wizard or single form (single is simpler — single form):
     - name (required, 2-50 chars)
     - city (Select; loads from trpc.geo.listCities; "Pick later" allowed,
       defaults user to ungated mode)
     - avatar (optional, file input; stub upload for now — store as data URL
       in form state, real upload in Phase 5)
     - bio (optional, 0-200 chars)
   - zod schema + react-hook-form
   - Submit: trpc.user.update.useMutation → router.push('/feed')

4. app/(app)/profile/page.tsx (me)
   - RSC: getServerTrpc().user.me.query()
   - Renders avatar, name, bio, city, joined date, stats (posts count,
     followers, following — stubs OK for counts)
   - Edit button → /profile/edit
   - Logout button (client component) → trpc.auth.logout → clear cookies →
     push '/'

5. app/(app)/profile/edit/page.tsx
   - Form same as onboarding (prefilled)
   - trpc.user.update with optimistic update
   - Cancel returns to /profile

6. app/(app)/profile/[userId]/page.tsx
   - RSC: getServerTrpc().user.get.query({id})
   - Show profile read-only
   - Follow/Unfollow button (client island) using trpc.user.follow / unfollow
   - Block button → confirm dialog → trpc.user.block

7. lib/auth/:
   - session.ts: server-side getSession() reading cookie
   - hooks: useSession() (client) wrapping trpc.auth.me
   - logout helper

8. middleware.ts:
   - If path starts with /feed|/profile|/post|/chat|/notifications and no
     refresh cookie → redirect /login

9. components/:
   - auth/phone-input.tsx, auth/otp-input.tsx
   - user/profile-header.tsx, user/profile-stats.tsx, user/follow-button.tsx,
     user/block-button.tsx, user/avatar.tsx (with initials fallback)

10. features/auth/:
    - schemas.ts: phone, otp, profile schemas (zod)
    - lib/format.ts: phone masking, country code helpers
    - hooks: useResendCountdown

11. features/user/:
    - schemas.ts
    - lib/avatar.ts: generate initials + background color from userId

12. Error mapping:
    - lib/errors/messages.ts: map backend error codes (AUTH.OTP_INVALID,
      RATE.LIMITED, etc.) to user-friendly strings

13. Tests:
    - Unit: phone format helpers, OTP input behavior, initials avatar
    - Component: PhoneInput renders + validates, OTP input collects 6 digits
    - E2E: full signup flow with backend running (or mocked tRPC)
    - Storybook: PhoneInput, OtpInput, ProfileHeader, FollowButton

I will provide:
- Required onboarding fields confirmation (default: name + city + optional)
- Avatar fallback rule (default: initials on color from userId hash)

Acceptance: I can go from / → login → enter phone → enter OTP from backend
Twilio → onboarding → /profile shows my data → edit → logout. Refresh
mid-session keeps me logged in.

Follow FRONTEND.md conventions strictly.
```

---

## Phase 2 — City + Feed + Post Create

**Goal**: User picks city, sees feed of nearby posts, creates new post with map pin.

### What You Provide

- Backend Phase 2 running (geo-svc + post-svc + tRPC routers)
- Pilot city geo center (lat, lng) for map default
- Decision: feed default sort (default: nearest first, with recency tiebreak)
- Mapbox token or confirm Leaflet (Leaflet default if no Mapbox)

### What Gets Built

- City switcher in nav (auto-detect + manual)
- `(app)/feed/page.tsx` — infinite scroll list, filter chips (category, radius)
- Filter state in URL search params
- `(app)/post/new/page.tsx` — form with map pin drop
- `(app)/post/[id]/page.tsx` — post detail
- Map component (lazy, ssr:false): Leaflet + OSM tiles, marker cluster
- Empty + loading skeletons + error states
- Optimistic post create → redirect on success

### Acceptance Criteria

- [ ] On first visit, city auto-detected (mocked OK), shown in nav
- [ ] City switcher opens, shows list, switch updates feed
- [ ] Feed loads posts from selected city, infinite scroll
- [ ] Filter by category + radius via chips; URL reflects state; shareable
- [ ] Create post: pin map, fill form, submit → see post in feed
- [ ] Detail page renders title, body, tags, map of location, author header
- [ ] Mobile responsive

### Prompt for Claude (Phase 2)

```
Continuing AroundU. Frontend Phase 1 done. Backend Phase 2 (geo + post tRPC) live.

Implement Frontend Phase 2: City + Feed + Post Create.

Build:

1. City selection:
   - On first auth, if user.cityId is null, trpc.geo.detectCity (uses IP)
     → setUserCity prompt → trpc.user.update
   - components/layout/city-switcher.tsx in nav: shows current city,
     opens sheet with searchable city list (trpc.geo.listCities)

2. app/(app)/feed/page.tsx (RSC + client island)
   - searchParams: cityId, category?, radiusM?, cursor? (zod-validated)
   - Server fetches first page via getServerTrpc().post.listByCity
   - Client island <FeedList /> handles infinite scroll via trpc.post.listByCity.useInfiniteQuery
   - Filter chips component: client; updates URL via router.replace
   - Empty state: "No posts in {city} yet — be first to post"
   - Skeleton loader cards while pending
   - Pull-to-refresh on mobile (via overscroll detection — simple impl)

3. components/post/post-card.tsx (server-safe)
   - Avatar + name + posted time
   - Category badge + radius badge
   - Title + body excerpt (clamp 3 lines)
   - Tags as small chips
   - Distance "1.2km away" if user has location
   - Click → /post/[id]
   - "I'm in" button on card (Phase 3 wires it; visual only now)

4. app/(app)/post/new/page.tsx (client component)
   - Form (react-hook-form + zod from features/post/schemas.ts):
     - category (segmented control)
     - title
     - body
     - tags (input with comma split, max 5)
     - location: "Use current location" or "Drop pin on map"
     - radiusM slider (500m - 25km, default 5km)
     - expiresAt (preset chips: 1d / 3d / 7d, default 3d)
   - Map (dynamic import, Leaflet + OSM): drop marker, drag to adjust
   - Submit: trpc.post.create.useMutation → optimistic add to feed cache,
     router.push(`/post/${id}`)
   - Cancel confirm if dirty

5. app/(app)/post/[id]/page.tsx (RSC)
   - getServerTrpc().post.get.query({id})
   - Author header (avatar + name, link to profile)
   - Title, body, tags, category, radius, expiresAt countdown
   - Map preview (read-only, dynamic import)
   - "I'm in" button (Phase 3 functional; show as primary CTA)
   - Share button (Web Share API fallback to copy link)
   - Report + Block (overflow menu) — wires to existing user.block + new
     report endpoint (Phase 6 functional; show menu now)
   - If author === me: Edit + Delete buttons

6. components/map/:
   - post-map.tsx (client only): Leaflet wrapper, controlled marker, supports
     read-only + drag modes
   - dynamic-map.tsx: dynamic import wrapper, loading skeleton

7. features/post/:
   - schemas.ts: createPostSchema, updatePostSchema, listFiltersSchema (for URL parse)
   - lib/distance.ts: haversine helper for client-side "X km away"
   - lib/time.ts: humanizeRelative (date-fns) + countdown

8. features/feed/:
   - hooks/use-feed-filters.ts: read+write URL searchParams with zod
   - hooks/use-infinite-feed.ts: wraps useInfiniteQuery for posts

9. features/geo/:
   - hooks/use-current-position.ts: navigator.geolocation with permission state
   - hooks/use-user-city.ts: returns active city + setter

10. Tests:
    - Unit: distance helper, filter URL parse, time helpers
    - Component: PostCard renders, FeedList shows skeletons → posts
    - E2E: create post flow with backend (or fixture)
    - Storybook: PostCard, FilterChips, EmptyState (in feed context)

I will provide:
- Pilot city geo center (lat, lng) for default map view
- Confirm Leaflet (free) or Mapbox token
- Feed default sort confirmation (default: nearest + recency)

Acceptance: City picker works → feed shows pilot city posts → filter by
category → create new post with map pin → see in feed → click into detail.
Mobile + desktop responsive. No console errors.

Follow FRONTEND.md conventions.
```

---

## Phase 3 — Interest + Chat + Notifications

**Goal**: "I'm in" works. Chat rooms open on match. Real-time messaging. Notification bell + page.

### What You Provide

- Backend Phase 3 + 4 running (interest, feed, notification, chat services)
- VAPID public key (from backend Pre-Phase 0)
- Decision: chat message preview length in rooms list (default 60 chars)

### What Gets Built

- "I'm in" button functional on post detail + cards (with optional message)
- Interests received list on post detail (visible to author)
- Accept/Reject UI for author → creates chat room
- `(app)/chat/page.tsx` — rooms list, sorted by recent
- `(app)/chat/[roomId]/page.tsx` — chat UI with realtime
- Typing indicators, read receipts, presence dot
- `(app)/notifications/page.tsx` — list, mark read
- Bell icon in nav with unread badge
- Push notification subscribe prompt + grant flow

### Acceptance Criteria

- [ ] Click "I'm in" → see "Requested" state → author sees in their interests
- [ ] Author accepts → both navigate to chat room (or shown link)
- [ ] Real-time message exchange between 2 browsers
- [ ] Typing indicator + read receipts work
- [ ] Bell shows unread count, page lists notifications
- [ ] Web push: subscribe → receive push on backend trigger
- [ ] Mobile responsive

### Prompt for Claude (Phase 3)

```
Continuing AroundU. Frontend Phase 2 done. Backend Phases 3 + 4 live
(interest, feed, notification, chat).

Implement Frontend Phase 3: Interest + Chat + Notifications.

Build:

1. Interest flow:
   - components/post/interest-button.tsx (client):
     - States: idle | requesting | requested | accepted | rejected
     - Optional message dialog (textarea, 200 char limit, optional)
     - trpc.interest.express.useMutation, optimistic state
     - Disabled if own post or user blocked / not authed
   - On post detail (author view): InterestsList component
     - trpc.interest.listForPost
     - Each row: avatar, name, message, Accept + Reject buttons
     - Accept → trpc.interest.updateStatus(accepted) → room.created event
       handled by chat-svc → toast "Chat opened" + link to room

2. Chat:
   - lib/socket.ts: singleton socket.io-client to chat-svc URL with JWT auth
   - features/chat/hooks/:
     - use-socket.ts: connect/disconnect lifecycle
     - use-chat-room.ts: join on mount, emit/receive, update TanStack cache
     - use-typing.ts: debounce emit typing(true/false)
     - use-presence.ts: subscribe to presence events
   - app/(app)/chat/page.tsx (RSC):
     - getServerTrpc().chat.listRooms.query()
     - List rooms sorted by lastMessageAt
     - Each row: other participant avatar + name, last message preview
       (60 chars), unread badge, timestamp
   - app/(app)/chat/[roomId]/page.tsx:
     - RSC: getServerTrpc().chat.getRoom + getMessages.query()
     - Client island <ChatRoom />: handles socket + message append + scroll
   - components/chat/:
     - chat-room.tsx: split into header (participant info, online dot),
       MessageList (virtualized via tanstack/react-virtual), MessageComposer
     - message-list.tsx: scrollable, day separators, pagination on scroll up
     - message-bubble.tsx: own vs other styles, timestamp on hover, read tick
     - message-composer.tsx: textarea (auto-grow), emoji button (stub),
       attachment button (Phase 5), send on Enter (Shift+Enter newline)
     - typing-indicator.tsx
     - presence-dot.tsx

3. Notifications:
   - app/(app)/notifications/page.tsx (RSC):
     - trpc.notification.list
     - Group by today / this week / older
     - Each: icon by type, message, timestamp, action link
     - Mark read on hover/visible (IntersectionObserver)
     - "Mark all read" button
   - components/layout/notification-bell.tsx (client):
     - trpc.notification.getUnreadCount.useQuery (refetch every 30s)
     - Badge with count
     - Click → /notifications
     - Socket listener: notification:new → invalidate count + toast

4. Web Push:
   - lib/push.ts:
     - registerServiceWorker, subscribePush(vapidPublicKey),
       unsubscribePush, getPermissionState
   - public/sw.js: service worker with push event handler → showNotification
     + click → focus client window
   - components/push/push-prompt.tsx: triggered after first match success;
     non-pushy UI ("Stay updated on responses?")
   - On grant: subscribe → trpc.push.subscribe.mutate with subscription JSON

5. features/notification/:
   - lib/types.ts: NotificationKind + payload types
   - lib/format.ts: format notification message + link by type

6. Layout updates:
   - Bottom nav (mobile): Feed | Map | Post (+) | Chat | Profile
   - Top nav (desktop): logo | search (Phase 4) | Feed | Chat | Bell | Profile
   - Bell shows in both

7. Tests:
   - Unit: notification message format
   - Component: InterestButton state transitions, MessageBubble rendering,
     PushPrompt grant flow (mock Permission API)
   - E2E: 2 browser contexts — User A creates post, User B expresses,
     User A accepts, both navigate to chat, exchange messages
   - Storybook: InterestButton (all states), MessageBubble, NotificationBell,
     EmptyState (no notifications)

I will provide:
- VAPID public key from backend
- Confirm message preview length (default 60 chars)

Acceptance: Full match flow + real-time chat with 2 logged-in browsers.
Bell shows unread, page lists notifications. Push notification subscribe
flow completes. Mobile + desktop responsive.

Follow FRONTEND.md conventions.
```

---

## Phase 4 — Map View + Search

**Goal**: Posts visible on map (clustered). Search by keyword + tags. Saved/bookmarked posts.

### What You Provide

- Backend Phase 5 running (search-svc tRPC + media-svc)
- Decision: map cluster radius (default 80px)
- Decision: bookmark visibility (default: private only)

### What Gets Built

- `(app)/map/page.tsx` — full-screen map with clustered post pins
- Pin click → bottom sheet with post preview
- Drop-pin "post here" flow on map
- Search bar globally (top nav) with debounced suggestions
- `(app)/search?q=...` — results page
- Bookmark button on post card + detail; `/profile?tab=saved` shows bookmarks

### Acceptance Criteria

- [ ] Map view renders clustered pins for active posts in current city
- [ ] Zoom + pan triggers re-fetch by bounds
- [ ] Click cluster → zoom in; click pin → bottom sheet preview
- [ ] Search "badminton" returns matching posts within 300ms
- [ ] Filter chips on search match feed conventions
- [ ] Bookmark + unbookmark persists across reload
- [ ] Mobile + desktop responsive

### Prompt for Claude (Phase 4)

```
Continuing AroundU. Phase 3 done. Backend Phase 5 (search + media) live.

Implement Frontend Phase 4: Map View + Search.

Build:

1. app/(app)/map/page.tsx (client; full bleed)
   - Leaflet map fills viewport minus nav
   - Marker cluster plugin (leaflet.markercluster)
   - Fetches posts via trpc.post.listByBounds (new endpoint: north, south,
     east, west, cityId, category?) — backend may need extension; if not
     present, fall back to listByCity + client-side filter
   - On bounds change (debounce 400ms): refetch
   - Pin click → bottom sheet (vaul or @radix-ui/dialog mobile-style) with
     PostCard preview + "View details" button
   - Floating action button: "Post here" → opens new post form pre-filled
     with map center coords
   - Top overlay: category filter chips + "List view" toggle → /feed

2. Search:
   - components/search/search-bar.tsx (client):
     - Debounced input (300ms)
     - trpc.search.posts.useQuery (suggestions, limit 5)
     - Dropdown with results + "See all" footer link
     - Recent searches in localStorage
     - Escape closes
   - app/(app)/search/page.tsx (RSC + client):
     - searchParams: q, cityId, category?, tags?, cursor?
     - RSC fetches first page
     - Client island for infinite scroll + filter chips
     - Empty state: "No results for '{q}' in {city}"
     - Tabs: Posts / People (later) — posts only for now

3. Bookmarks:
   - components/post/bookmark-button.tsx (client):
     - trpc.post.bookmark + unbookmark (backend extension; if not yet, add to
     post-svc spec for next backend phase)
     - Optimistic toggle
   - features/post/hooks/use-bookmarks.ts: list bookmarks via trpc.post.listBookmarked
   - Update Profile page with Saved tab: list bookmarked posts

4. Components:
   - map/cluster-renderer.tsx: custom cluster styling
   - map/pin-renderer.tsx: category-colored pins
   - map/bottom-sheet.tsx: mobile-style sheet
   - search/search-results.tsx, search/recent-searches.tsx

5. features/search/:
   - schemas.ts: queryFilters
   - hooks/use-search.ts
   - hooks/use-recent-searches.ts (localStorage)

6. Performance:
   - Map dynamic import, ssr:false
   - Markers limited to 500 max per fetch; if more, server returns clusters
     instead (backend extension)
   - Use IntersectionObserver to pause map updates when off-screen

7. Tests:
   - Unit: search query encode/decode, bookmark hook
   - Component: SearchBar shows suggestions, BookmarkButton toggles
   - E2E: search "badminton" → result appears → bookmark → see in /profile
   - Storybook: SearchBar with results, BookmarkButton states

I will provide:
- Confirm cluster radius (default 80px)
- Confirm bookmark privacy (default private)

If backend lacks listByBounds or bookmark endpoints, note it in output so
I open a backend ticket.

Acceptance: Map view shows clustered pins, click → preview. Search works
with filters. Bookmarks persist. Mobile + desktop ok.

Follow FRONTEND.md conventions.
```

---

## Phase 5 — Media Uploads + PWA Polish

**Goal**: Image uploads in post create, avatar, chat. PWA installable. Lighthouse > 85.

### What You Provide

- Backend Phase 5 running (media-svc fully wired)
- App icons set (192, 256, 384, 512, maskable) — generate via realfavicongenerator or send placeholder logo
- Decision: max images per post (default 4)
- Decision: image lightbox library (default: yet-another-react-lightbox)

### What Gets Built

- Upload component using media-svc 3-step flow (request → PUT → complete)
- Multi-image upload in post form, drag-to-reorder
- Avatar upload in onboarding + edit profile
- Image attachments in chat composer
- Lightbox on click (post detail + chat)
- PWA manifest finalized, service worker (`@serwist/next`) with precache + runtime caches
- Install prompt component
- Lighthouse perf, a11y passes

### Acceptance Criteria

- [ ] Upload up to 4 images per post; progress visible; reorder works
- [ ] Avatar upload + crop (square)
- [ ] Send image in chat → other side sees
- [ ] Lightbox opens, swipe between, close
- [ ] Install prompt fires on mobile + desktop; install works
- [ ] Offline shell loads; offline cached pages accessible
- [ ] Lighthouse: Performance ≥ 85, A11y ≥ 95, Best Practices ≥ 95

### Prompt for Claude (Phase 5)

```
Continuing AroundU. Phase 4 done. Backend Phase 5 fully wired.

Implement Frontend Phase 5: Media Uploads + PWA Polish.

Build:

1. Media upload primitive:
   - lib/upload.ts: uploadImage(file, kind) — does:
     a) trpc.media.requestUpload → {mediaId, uploadUrl, headers}
     b) PUT directly to S3 with file body + headers, track XHR progress
     c) trpc.media.complete({mediaId})
     d) Poll trpc.media.get until status=ready (with timeout)
     - Returns Media object with variant URLs
   - features/media/hooks/use-upload.ts: state {progress, status, error, media}

2. Components:
   - components/media/image-picker.tsx:
     - Drag-drop + click to select
     - Client-side preview (URL.createObjectURL)
     - Client-side validate (size, mime) + downscale via canvas if >2MB
       (browser-image-compression)
     - Progress bar per file
   - components/media/multi-image-uploader.tsx:
     - Manages array of uploads, drag-to-reorder (dnd-kit)
     - Used in post form, chat composer
   - components/media/avatar-uploader.tsx:
     - Square crop (react-easy-crop)
     - Single image
   - components/media/lightbox.tsx:
     - yet-another-react-lightbox wrapper, swipe between, close, image counter

3. Integrations:
   - Post create form: multi-image-uploader (max 4), mediaIds passed in
     trpc.post.create
   - Onboarding + Edit Profile: avatar-uploader, avatarMediaId passed
   - Chat composer: attach button → single image upload, append to next message
   - Post detail: gallery → tap opens lightbox
   - Chat message-bubble: thumbnail → tap opens lightbox

4. PWA:
   - app/manifest.ts (Next.js manifest route): full manifest with all icons,
     scope, start_url, theme_color, background_color, shortcuts
     (Feed, Post, Chat)
   - public/icons/: all sizes (I will provide; if not yet, generate from
     placeholder logo)
   - @serwist/next config:
     - Precache: shell routes (/, /feed empty, /login)
     - Runtime: images CacheFirst 30d, API GET NetworkFirst 1h with 5s fallback
     - Push event handler in sw → notification → click navigates app
   - components/pwa/install-prompt.tsx: listens beforeinstallprompt,
     shows custom prompt after 2 visits (localStorage flag), dismissible

5. Performance polish:
   - next/image everywhere (use media variants as srcset)
   - Dynamic import heavy: map, lightbox, emoji picker
   - Bundle analyzer config, document current sizes in README
   - Defer Sentry replay to interaction; reduce trace sample rate
   - Add prefetch hints on hover for post detail links
   - Add Skeleton everywhere data loads

6. Accessibility pass:
   - Run axe in Playwright on every main route, fail CI on serious issues
   - Fix any contrast issues (Tailwind contrast plugin or manual)
   - Keyboard test: tab order, focus rings visible, escape closes dialogs

7. Tests:
   - Unit: upload flow state machine
   - Component: ImagePicker validates, AvatarUploader crops
   - E2E: upload image in post → see in feed; install prompt fires (Playwright
     install-prompt event mock)
   - Lighthouse CI in workflow: assert thresholds

I will provide:
- Icon set (or use placeholder generator)
- Confirm max images per post (default 4)

Acceptance: All upload flows work end-to-end. Lightbox smooth. App
installable on mobile Chrome + desktop Chrome. Lighthouse thresholds met
on /, /feed, /post/[id].

Follow FRONTEND.md conventions.
```

---

## Phase 6 — Trust + Safety UX

**Goal**: Report flow, block user, verified badge UI, moderation status indicators.

### What You Provide

- Backend Phase 6 running (moderation + report endpoints)
- Decision: report reasons list (default: spam, harassment, inappropriate, fake, other)
- Decision: blocked user visibility (default: hide their content fully)

### What Gets Built

- Report dialog (with reason select + description)
- Block + unblock flow with confirm
- Blocked users list in settings
- Verified badge component (used on profile + post card + chat header)
- "Pending review" badge on user's own pending posts
- Safety center / Settings → Privacy
- Optional: panic button (immediate logout + block + report)

### Acceptance Criteria

- [ ] Report a post → reason + optional desc → submit → toast "Reported"
- [ ] Block a user → confirm → their posts disappear from feed
- [ ] Unblock from settings; their content reappears
- [ ] Verified badge shows on profile + posts of verified user
- [ ] Pending post shown with "Under review" label to author only
- [ ] Rejected post shown with reason + appeal CTA

### Prompt for Claude (Phase 6)

```
Continuing AroundU. Phase 5 done. Backend Phase 6 (moderation + reports) live.

Implement Frontend Phase 6: Trust + Safety UX.

Build:

1. Report:
   - components/safety/report-dialog.tsx:
     - Triggered from overflow menus (post detail, message, profile)
     - Reasons (radio): Spam, Harassment, Inappropriate, Fake/Misleading,
       Other
     - Description textarea (optional, 0-500 chars)
     - Submit → trpc.report.create
     - Success toast + dismiss; failure toast with retry
   - Used on:
     - Post detail overflow menu
     - Profile overflow menu
     - Message context menu (long press on mobile)

2. Block:
   - components/safety/block-button.tsx + confirm dialog
   - trpc.user.block → optimistic remove from any visible list
   - Feed + search + chat lists filter out blocked users client-side as well
     (server already does, this is belt-and-braces)

3. Settings:
   - app/(app)/settings/page.tsx — sections:
     - Account (phone, email coming, delete account stub)
     - Privacy: discoverability toggle, location precision (exact / approx)
     - Notifications: per-type toggles (interest, message, follow, digest)
     - Blocked users list with Unblock buttons
     - Verified status: if not verified, "Verify your identity" CTA (stub
       link to Phase 7+ flow)
     - Safety center: report history (your reports + their status)
     - Logout
     - Danger zone: deactivate (soft), delete (hard) with confirm

4. Badges:
   - components/user/verified-badge.tsx: small checkmark on avatar + after
     name on cards / profile / chat header
   - components/post/status-badge.tsx: "Pending review" yellow,
     "Removed" red — shown to author only when applicable

5. Pending + Rejected post handling:
   - Post detail: if status=pending → banner "This post is being reviewed";
     hide from public listings
   - If status=rejected → banner "This post was removed: {reason}.
     Appeal" — link to settings → safety center → appeal form (stub)

6. Notification types:
   - post.approved, post.rejected, report.actioned → wire icons + messages

7. Tests:
   - Unit: report reason validation
   - Component: ReportDialog submits, BlockButton confirms
   - E2E: report a post → appears in backend report queue (assume backend
     reflected via admin URL not tested here, just verify trpc call result)
   - E2E: block user → their posts disappear from feed
   - Storybook: ReportDialog (all reasons), VerifiedBadge, StatusBadge

I will provide:
- Confirm report reasons list (default above)
- Confirm blocked user visibility (default: full hide)

Acceptance: Report flow ends with success toast. Block hides content
immediately and across reloads. Verified badge renders. Pending post shows
review banner to author.

Follow FRONTEND.md conventions.
```

---

## Phase 7 — Polish + Performance + Launch Prep

**Goal**: Production-ready UX. A11y clean. Loading states everywhere. Empty states delightful. Onboarding tour optional.

### What You Provide

- Decision: empty state illustrations (default: simple inline SVG, no external set)
- Decision: onboarding tour (default: skip for v1)
- Lighthouse target confirmation (default thresholds: Perf 85, A11y 95)

### What Gets Built

- Audit pass: every async UI has skeleton + error + empty
- Animation polish (framer-motion, sparingly): page transitions, list inserts
- Optimistic UI cleanup across all mutations
- Error boundary improvements + Sentry breadcrumbs in critical flows
- A11y audit + fixes (axe clean)
- Bundle audit + chunking improvements
- Final Lighthouse pass
- 404 / 500 / offline pages polished
- Legal pages stubs: privacy, terms, community guidelines
- Help center stub

### Acceptance Criteria

- [ ] Every list view: skeleton → data | empty | error all implemented
- [ ] Lighthouse: Perf 90+, A11y 95+, BP 95+, SEO 90+
- [ ] axe-core zero serious issues on top 10 pages
- [ ] All copy reviewed for tone (warm, clear, no jargon)
- [ ] Public pages (landing, city, post) SEO meta tags + OG images

### Prompt for Claude (Phase 7)

```
Continuing AroundU. Phase 6 done.

Implement Frontend Phase 7: Polish + Performance + Launch Prep.

Pass through every existing route and apply:

1. Loading states:
   - Replace all spinners with skeleton matching final layout
   - Use Suspense boundaries where possible (RSC streaming)

2. Empty states:
   - Each list view: dedicated empty state with illustration (inline SVG OK)
     + clear CTA
   - Examples: empty feed "Be the first to post in {city}" → /post/new;
     empty chat "Match with someone first" → /feed; empty bookmarks; empty
     notifications

3. Error states:
   - error.tsx per major route segment, friendly copy, retry button
   - Network offline detection (lib/online.ts) → global banner
   - 404 page with search + popular cities
   - All errors logged to Sentry with breadcrumbs

4. Optimistic UI cleanup:
   - Audit every useMutation → onMutate + rollback in onError
   - InterestButton, FollowButton, BookmarkButton, LikeMessage,
     MarkNotificationRead

5. Animation polish (framer-motion):
   - Subtle page transitions on (app)/* (fade 150ms)
   - List item insertion in feed/chat (slide+fade)
   - Toast enter/exit
   - Avoid: large motion, parallax, anything that fights system prefers-reduced-motion

6. A11y pass:
   - Run axe on top 10 routes in Playwright, fix all serious/critical
   - All forms: label + describedby for errors
   - All dialogs: focus trap + return focus
   - Color contrast: verify with Lighthouse + manual on brand colors
   - Skip-to-content link on layouts
   - alt text on all images + icons (aria-hidden if decorative)
   - Reduced motion: gate framer-motion via useReducedMotion

7. Performance:
   - Audit bundle: pnpm --filter web build:analyze
   - Split heavy: map, lightbox, charts (already)
   - Verify font subsetting (Latin only by default)
   - Verify next/image used everywhere with appropriate sizes attr
   - Defer non-critical scripts (PostHog after interactive)
   - Add prefetch on link hover (Next default)
   - Cache headers on /api/* via middleware

8. SEO + meta:
   - app/(marketing)/in/[citySlug]/page.tsx: generateMetadata with city name +
     OG image (use @vercel/og to render dynamic OG)
   - Post detail: OG meta from post data
   - sitemap.ts + robots.ts
   - JSON-LD structured data (LocalBusiness for shop posts, Event for events)

9. Legal + content:
   - app/(marketing)/privacy/page.tsx — stub with sections + last updated
   - app/(marketing)/terms/page.tsx — stub
   - app/(marketing)/guidelines/page.tsx — community guidelines stub
   - app/(marketing)/help/page.tsx — FAQ stub

10. Copy review:
    - Centralize all user-facing strings in lib/copy.ts (or i18n-ready
      keys file) so future i18n is easier
    - Tone: warm, plain, action-oriented

11. Lighthouse CI:
    - .github/workflows/lighthouse.yml runs on PR
    - Thresholds: Perf 85, A11y 95, BP 95, SEO 90
    - Fail PR on regression

12. Tests:
    - Update E2E to assert no console errors on critical pages
    - Visual regression smoke test on landing + feed via Playwright
      screenshots (golden in repo)

I will provide:
- Confirm Lighthouse thresholds (default: 85/95/95/90)
- Confirm onboarding tour skip (default skip for v1)

Acceptance: Lighthouse passes thresholds on /, /feed, /post/[id], /chat.
axe clean. Every empty list has a delight moment. Legal pages live (even
stub). Ready for production deploy.

Follow FRONTEND.md conventions.
```

---

## Phase 8 — Production Deploy

**Goal**: Frontend live on real domain, CDN, monitored, auto-deployed.

### What You Provide

- Domain ready (from backend Phase 8): e.g. `aroundu.app`
- Vercel account OR Cloudflare Pages OR self-host on K8s
- Decision: deployment target (default: Vercel for speed; Cloudflare Pages cheapest)
- Production env vars finalized

### What Gets Built

- `vercel.json` (or Cloudflare config) tuned
- Preview deploy on PR (auto)
- Production deploy on tag
- Custom domain + TLS
- Edge runtime where appropriate
- Sentry source maps upload in build
- PostHog production project switched
- Status page (optional, statuspage.io or simple)
- Robots, sitemap submitted

### Acceptance Criteria

- [ ] `https://aroundu.app` loads frontend
- [ ] OG image preview works on share
- [ ] PWA installable
- [ ] Push notifications work end-to-end on production
- [ ] PR opens → preview URL posted in comment
- [ ] Sentry receives errors with source maps
- [ ] PostHog receives events

### Prompt for Claude (Phase 8)

```
Continuing AroundU. Frontend Phase 7 done. Backend Phase 8 deployed at
api.aroundu.app.

Implement Frontend Phase 8: Production Deploy.

Build:

1. Choose target by my preference (I will specify Vercel | Cloudflare Pages |
   self-host K8s); generate config for that:

   Vercel:
   - vercel.json with project config, env mapping, headers (security:
     CSP, HSTS, X-Frame-Options, Permissions-Policy)
   - .vercelignore
   - Sentry source maps upload via next.config plugin
   - PostHog reverse-proxy (rewrites) to avoid blockers
   - ISR for marketing pages

   Cloudflare Pages:
   - wrangler.toml + pages_build_output_dir
   - _headers + _redirects files
   - Configure Workers if needed for ISR equivalent

   K8s self-host:
   - Add web to existing helm umbrella
   - Build standalone Next.js output (output: 'standalone')
   - Multi-stage Dockerfile
   - Add to ArgoCD overlays

2. Custom domain:
   - DNS instructions (Cloudflare): A/CNAME records
   - TLS via target (Vercel automatic, CF Pages automatic, K8s via cert-manager)

3. Environment:
   - .env.production.example with prod vars
   - NEXT_PUBLIC_BFF_URL=https://api.aroundu.app
   - NEXT_PUBLIC_CHAT_URL=wss://chat.aroundu.app
   - Production Sentry DSN, PostHog key
   - Production VAPID public key

4. CI/CD:
   - PR: build + tests + lighthouse + preview deploy
   - main merge: deploy to staging (staging.aroundu.app)
   - Tag v*: deploy to prod with manual approval gate
   - Cache pnpm + Next build cache between runs

5. Security headers (verify):
   - Strict-Transport-Security
   - Content-Security-Policy (with image, connect, script sources from
     allowlist; nonce-based for inline)
   - X-Content-Type-Options: nosniff
   - Referrer-Policy: strict-origin-when-cross-origin
   - Permissions-Policy: geolocation=(self), camera=(), microphone=()

6. Monitoring:
   - Sentry: production project, alert rules
   - PostHog: production project, dashboards (signups, posts, matches,
     retention)
   - UptimeRobot or BetterStack: ping landing + /api/health every 1min
   - Optional: status page (statuspage.io free or custom)

7. Launch checklist:
   - [ ] Robots.txt allows production, blocks staging
   - [ ] Sitemap submitted to Google Search Console
   - [ ] OG image rendering verified (debugger.facebook.com,
         cards-dev.twitter.com)
   - [ ] PWA installable on iOS Safari + Android Chrome
   - [ ] Push notifications work via production VAPID
   - [ ] All env vars set in deploy target
   - [ ] Sentry source maps uploaded
   - [ ] Lighthouse passes on production URL
   - [ ] Legal pages live and reviewed
   - [ ] Support email + privacy@ aliases set up

I will provide:
- Deployment target: Vercel | Cloudflare Pages | self-host
- Domain confirmed (aroundu.app or other)
- Cloudflare account API token (for DNS automation if applicable)
- Sentry org slug + project name
- PostHog production key
- Final env value review

Acceptance: https://aroundu.app loads, PWA installable on real phone,
signup with real OTP works end-to-end, push notification arrives. PR
preview deploys auto. Monitoring live.

Follow FRONTEND.md conventions.
```

---

## Phase 9 — Mobile App (Expo)

Separate doc when you reach it. Brief preview:

- `apps/mobile/` Expo + Expo Router
- Reuse: `features/*`, `packages/shared-types`, `packages/api-client`
- Re-implement screens with React Native primitives
- Expo Notifications wired to `notification-svc`
- Expo Location for geo
- React Native Maps (Google Maps / Apple Maps)
- Build + submit to TestFlight + Play Internal track
- Phase 9 doc generated when Phase 8 is live and stable.

---

## Cross-Phase Reminders

- **Backend phase must be done first.** Frontend Phase N is blocked by Backend Phase N missing endpoints.
- Run `pnpm --filter web typecheck` after every backend tRPC update — caught immediately.
- Tag each phase commit: `web-phase-N-complete`.
- Keep a `DECISIONS.md` of choices made (color, copy, default values).
- If a backend endpoint is missing for what frontend phase needs, **stop and open backend ticket**. Don't stub forever.
- Always test on real phone (Chrome DevTools mobile is not enough for PWA + push).

---

End. Frontend Phase 0 next?
