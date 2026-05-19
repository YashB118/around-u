# AroundU — Frontend Build Guide

Web frontend. Next.js 15 App Router + TypeScript. Built mobile-parity-ready so Expo app reuses logic later. Same monorepo as backend.

---

## 1. Architecture Overview

```
                       ┌─────────────────────┐
                       │   User Browser      │
                       └──────────┬──────────┘
                                  │
                       ┌──────────▼──────────┐
                       │   Next.js 15 (App)  │
                       │   - SSR + RSC       │
                       │   - Client islands  │
                       │   - PWA shell       │
                       └──────────┬──────────┘
                                  │ tRPC over HTTPS
                       ┌──────────▼──────────┐
                       │   web-bff (NestJS)  │  ← backend
                       └─────────────────────┘

         packages/shared-types  ←  used by web + mobile + backend
         packages/ui            ←  shared components (web only initially)
         packages/api-client    ←  tRPC client + hooks
```

### Rendering strategy
- **RSC (default)**: static + data-heavy pages (feed list, post detail, city landing).
- **Client components**: interactive bits only (map, chat, form, infinite scroll trigger).
- **SSR**: authenticated pages personalize per request.
- **ISR**: city landing pages, public profile pages.
- **PWA**: service worker for offline shell + push notifications.

---

## 2. Tech Stack

- **Framework**: Next.js 15 (App Router, React 19)
- **Language**: TypeScript 5.x strict
- **Styling**: TailwindCSS 4 + shadcn/ui
- **State (server)**: TanStack Query (via tRPC)
- **State (client)**: Zustand (small global slices)
- **Forms**: react-hook-form + zod resolver
- **Validation**: zod (shared with backend)
- **API client**: tRPC + superjson
- **Realtime**: socket.io-client (chat), Web Push (notifications)
- **Map**: Leaflet + OpenStreetMap (free) or Mapbox GL (paid, better)
- **Date**: `date-fns` + `date-fns-tz`
- **Icons**: lucide-react
- **Animation**: framer-motion (sparingly)
- **Auth**: Auth.js (NextAuth) + custom phone OTP provider
- **Analytics**: PostHog
- **Errors**: Sentry
- **Testing**: Vitest (unit), Playwright (E2E), Testing Library (component)
- **Lint**: ESLint + Prettier (shared root config)
- **PWA**: `next-pwa` or `@serwist/next`

---

## 3. Folder Structure

```
apps/web/
├── app/
│   ├── (marketing)/              # public, no auth
│   │   ├── page.tsx              # landing
│   │   ├── in/[citySlug]/
│   │   │   ├── page.tsx          # city home
│   │   │   └── [category]/page.tsx
│   │   └── about/page.tsx
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   ├── verify/page.tsx
│   │   └── onboarding/page.tsx
│   ├── (app)/                    # authenticated shell
│   │   ├── layout.tsx            # nav + auth guard
│   │   ├── feed/page.tsx
│   │   ├── post/
│   │   │   ├── new/page.tsx
│   │   │   └── [id]/page.tsx
│   │   ├── map/page.tsx
│   │   ├── chat/
│   │   │   ├── page.tsx          # rooms list
│   │   │   └── [roomId]/page.tsx
│   │   ├── profile/
│   │   │   ├── page.tsx          # me
│   │   │   ├── edit/page.tsx
│   │   │   └── [userId]/page.tsx
│   │   ├── notifications/page.tsx
│   │   └── settings/page.tsx
│   ├── api/
│   │   ├── trpc/[trpc]/route.ts  # tRPC proxy → web-bff
│   │   ├── auth/[...nextauth]/route.ts
│   │   └── webhooks/             # push subscription endpoints
│   ├── layout.tsx                # root, providers
│   ├── error.tsx                 # root error boundary
│   ├── not-found.tsx
│   └── globals.css
├── components/
│   ├── ui/                       # shadcn primitives (button, input, dialog)
│   ├── post/
│   │   ├── post-card.tsx
│   │   ├── post-feed.tsx
│   │   ├── post-form.tsx
│   │   └── post-map-pin.tsx
│   ├── chat/
│   │   ├── chat-room.tsx
│   │   ├── message-list.tsx
│   │   └── message-composer.tsx
│   ├── user/
│   ├── feed/
│   ├── layout/
│   │   ├── nav-bar.tsx
│   │   ├── bottom-nav.tsx        # mobile-style nav
│   │   └── sidebar.tsx
│   ├── map/
│   └── common/
│       ├── empty-state.tsx
│       ├── error-state.tsx
│       └── loading-state.tsx
├── features/                     # feature-scoped logic
│   ├── auth/
│   │   ├── hooks/
│   │   ├── lib/
│   │   └── schemas.ts
│   ├── post/
│   ├── feed/
│   ├── chat/
│   ├── notification/
│   └── geo/
├── lib/
│   ├── trpc/
│   │   ├── client.ts
│   │   ├── server.ts
│   │   └── provider.tsx
│   ├── auth/
│   │   └── session.ts
│   ├── analytics.ts
│   ├── sentry.ts
│   ├── push.ts
│   ├── socket.ts
│   ├── env.ts                    # zod-validated env
│   └── utils.ts
├── stores/                       # Zustand
│   ├── ui-store.ts
│   ├── location-store.ts
│   └── draft-store.ts
├── hooks/                        # cross-feature hooks
│   ├── use-geolocation.ts
│   ├── use-online.ts
│   ├── use-media-query.ts
│   └── use-debounce.ts
├── styles/
│   └── tokens.css
├── public/
│   ├── icons/
│   ├── manifest.webmanifest
│   └── sw.js                     # service worker
├── test/
│   ├── unit/
│   ├── component/
│   └── e2e/
├── middleware.ts                 # auth guard, locale, redirects
├── next.config.mjs
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## 4. Conventions (Non-Negotiable)

### Files + naming
- Components kebab-case: `post-card.tsx`. Export named PascalCase: `export function PostCard()`.
- Hooks: `use-*.ts`, return tuple or object consistently.
- Stores: `*-store.ts`, exports `useXStore`.
- Schemas: colocate next to form in `schemas.ts`.
- One component per file. No barrel exports except `components/ui/index.ts`.

### Server vs Client components
- **Server by default.** Add `"use client"` only when component needs: state, effects, browser API, event handlers.
- Keep client components leaf-level. Pass server-fetched data down as props.
- Never import server-only modules in client components (TS will fail; verify).

### Data fetching
- **Initial render**: server component calls tRPC server-side, passes data as props.
- **Mutations + revalidation**: client component uses tRPC hooks (TanStack Query).
- **Optimistic updates**: `useMutation` with `onMutate` + rollback in `onError`.
- **Realtime**: socket.io listener invalidates relevant query keys.

### State decision tree
| State | Tool |
|-------|------|
| Server data, cached | tRPC + TanStack Query |
| Form input | react-hook-form (local to form) |
| URL state (filters, pagination) | `searchParams` + `useRouter` |
| Cross-component UI (modal open, theme) | Zustand store |
| Auth session | NextAuth `useSession` |
| Truly local (counter, toggle) | `useState` |

**Never** store server data in Zustand. Never duplicate URL state in component state.

### Styling
- Tailwind only. No CSS modules, no styled-components.
- Design tokens in `tailwind.config.ts` (colors, spacing, radii, shadows).
- Common patterns extracted into shadcn components.
- Dark mode via `class` strategy. Toggle in Zustand UI store.
- Mobile-first responsive. Breakpoints: `sm 640`, `md 768`, `lg 1024`, `xl 1280`.

### Forms
```tsx
// features/post/schemas.ts
export const createPostSchema = z.object({
  title: z.string().min(3).max(120),
  body: z.string().max(2000).optional(),
  category: z.enum(['sports', 'study', 'shop', 'event']),
  lat: z.number(),
  lng: z.number(),
  radiusM: z.number().int().min(500).max(25000),
  expiresAt: z.string().datetime(),
});

// components/post/post-form.tsx
const form = useForm<z.infer<typeof createPostSchema>>({
  resolver: zodResolver(createPostSchema),
  defaultValues: { ... },
});
const create = trpc.post.create.useMutation({
  onSuccess: () => router.push(`/post/${data.id}`),
});
```

### Errors
- Wrap each route in `error.tsx` + `loading.tsx` (App Router convention).
- Client errors → Sentry via `captureException`.
- User-facing: never raw error. Map to friendly string via error code → message table.
- Use `error-state.tsx` component for in-page errors.

### Accessibility
- Every interactive element keyboard-reachable.
- `aria-label` on icon-only buttons.
- Focus visible (Tailwind `focus-visible:ring`).
- Color contrast ≥ AA.
- Test with axe in CI.

### Performance budgets
- LCP < 2.5s on 3G.
- JS bundle per route < 200KB gzipped.
- Image: `next/image` always. AVIF + WebP.
- Dynamic import heavy bits: map, chart, rich editor.

---

## 5. tRPC Setup

### Server (`lib/trpc/server.ts`) — for RSC
```ts
import { createTRPCProxyClient, httpLink } from '@trpc/client';
import type { AppRouter } from '@aroundu/web-bff';
import { headers } from 'next/headers';

export async function getServerTrpc() {
  const h = await headers();
  return createTRPCProxyClient<AppRouter>({
    links: [
      httpLink({
        url: process.env.BFF_URL!,
        headers: () => ({
          authorization: h.get('authorization') ?? '',
          'x-forwarded-for': h.get('x-forwarded-for') ?? '',
          traceparent: h.get('traceparent') ?? '',
        }),
      }),
    ],
  });
}
```

### Client (`lib/trpc/client.ts`)
```ts
import { createTRPCReact } from '@trpc/react-query';
import type { AppRouter } from '@aroundu/web-bff';
export const trpc = createTRPCReact<AppRouter>();
```

### Provider mounted in root `layout.tsx`.

---

## 6. Auth Flow (Frontend)

1. User enters phone → `trpc.auth.requestOtp.mutate({phone})`.
2. Redirect `/verify?phone=...`.
3. User enters code → `trpc.auth.verifyOtp.mutate({phone, code})` → BFF returns tokens.
4. Tokens stored: access in memory + Zustand, refresh in httpOnly cookie set by BFF.
5. `middleware.ts` checks cookie on `(app)` routes. No cookie → redirect `/login`.
6. tRPC client interceptor: attach `Authorization: Bearer <access>`. On 401: call `refresh`, retry once.

### Session hook
```ts
// features/auth/hooks/use-session.ts
export function useSession() {
  const { data, isLoading } = trpc.auth.me.useQuery(undefined, {
    staleTime: 5 * 60 * 1000,
  });
  return { user: data, isLoading, isAuthed: !!data };
}
```

---

## 7. Routing + Navigation

### Route groups
- `(marketing)` — public, no auth.
- `(auth)` — login flow.
- `(app)` — authenticated, has shared layout with nav.

### Middleware
```ts
// middleware.ts
export function middleware(req: NextRequest) {
  const isAppRoute = req.nextUrl.pathname.startsWith('/feed') /* ... */;
  if (isAppRoute && !req.cookies.get('refresh')) {
    return NextResponse.redirect(new URL('/login', req.url));
  }
}
```

### Search params for filters
- City, category, radius live in URL: `/feed?city=mumbai&cat=sports&r=5`.
- Shareable, browser back works.
- Parse via `searchParams` in server component, validate with zod.

---

## 8. Realtime (Chat + Notifications)

### Socket setup
```ts
// lib/socket.ts
let socket: Socket | null = null;
export function getSocket(token: string) {
  if (!socket) {
    socket = io(process.env.NEXT_PUBLIC_CHAT_URL!, {
      auth: { token },
      transports: ['websocket'],
    });
  }
  return socket;
}
```

### Hook
```ts
// features/chat/hooks/use-chat-room.ts
export function useChatRoom(roomId: string) {
  const qc = useQueryClient();
  useEffect(() => {
    const s = getSocket(token);
    s.emit('join', { roomId });
    s.on('message', (msg) => {
      qc.setQueryData(['chat.messages', roomId], (old) => [...old, msg]);
    });
    return () => s.emit('leave', { roomId });
  }, [roomId]);
}
```

### Web Push
- Service worker subscribes via VAPID on user opt-in.
- POST subscription to `/api/webhooks/push-subscribe` → BFF stores per user.
- Backend `notification-svc` sends push.

---

## 9. Map View

- Lazy load Leaflet (client-only, dynamic import with `ssr: false`).
- Marker cluster plugin for dense feeds.
- Pin click → bottom sheet with post preview.
- Drop-pin mode for post creation.

```ts
const Map = dynamic(() => import('@/components/map/post-map'), { ssr: false });
```

---

## 10. PWA Setup

- `manifest.webmanifest` with icons, theme color, `display: standalone`.
- Service worker via `@serwist/next`:
  - Precache static shell.
  - Runtime cache images (CacheFirst, 30d).
  - Runtime cache API GET (NetworkFirst, 1h).
- Push notifications via SW `push` event.
- Install prompt component when `beforeinstallprompt` fires.

---

## 11. Mobile Parity Strategy

Phase 4 brings Expo. Frontend now must be mobile-friendly:

- All logic in `features/<domain>/` is pure TS — Expo imports same.
- All schemas in `packages/shared` — Expo imports same.
- API client in `packages/api-client` — Expo imports same.
- Only `components/` is web-specific. Mobile re-implements with React Native primitives.
- Avoid `window`/`document` in `features/`. Use `lib/` adapters that have separate web + native impl later.

### Splitting later
```
packages/api-client/
├── src/
│   ├── index.ts          # platform-agnostic
│   ├── storage.ts        # interface
│   ├── storage.web.ts    # localStorage
│   └── storage.native.ts # AsyncStorage  (Phase 4)
```

---

## 12. Testing Strategy

### Unit (Vitest)
- Pure functions in `lib/`, `features/*/lib/`, stores.
- Mock tRPC client.
- Fast. Pre-commit hook.

### Component (Vitest + Testing Library)
- Components with logic (forms, lists, conditional UI).
- No snapshot tests (brittle). Test behavior.

### E2E (Playwright)
- Critical flows only: signup → onboarding → post → match → chat.
- Run against staging in CI, locally against docker-compose stack.
- Page Object pattern for stable selectors.

### Visual regression (optional later)
- Percy or Chromatic on Storybook.

---

## 13. Build Order (Phases)

Mirrors backend. Each phase ships a working slice.

### Phase 0 — Scaffold (Week 1–2)
- Create `apps/web` in monorepo.
- Tailwind + shadcn init.
- tRPC + TanStack Query wired to `web-bff` health endpoint.
- Auth.js skeleton.
- Sentry + PostHog.
- Storybook setup.
- Playwright bootstrap.
- One end-to-end test passing: load `/`.

### Phase 1 — Auth + Profile (Week 3–4)
- Landing page.
- Phone OTP login + verify.
- Onboarding (name, city pick, avatar).
- Profile page (me + others).
- Edit profile.
- Logout.

### Phase 2 — City + Feed + Post Create (Week 5–6)
- City switcher (auto-detect + manual).
- Feed page: list posts in city, filter by category + radius.
- Post create form with map pin.
- Post detail page.
- Empty + loading + error states.

### Phase 3 — Interest + Chat (Week 7–9)
- "I'm in" button on post detail.
- Rooms list.
- Chat room with socket.io realtime.
- Typing indicators, read receipts (later).
- Notification page + bell badge.

### Phase 4 — Map View + Search (Week 10–11)
- Map view of feed with clustered pins.
- Search bar (tags, title).
- Filter chips.
- Save/bookmark posts.

### Phase 5 — Media + Polish (Week 12)
- Image upload in post form (via media-svc signed URLs).
- Avatar upload.
- Image lightbox in post + chat.
- PWA install prompt.
- Push notifications.

### Phase 6 — Trust + Safety UX (Week 13–14)
- Report flow.
- Block user.
- Verified badge UI.
- "Suspicious post" indicators.

### Phase 7 — Polish + Perf (Week 15–16)
- Lighthouse audit → fix LCP, CLS, TBT.
- Image strategy review.
- Bundle analyzer → split heavy chunks.
- A11y audit.
- Empty state illustrations.
- Skeleton loaders everywhere.

### Phase 8 — Mobile App (Week 17+)
- `apps/mobile` Expo init.
- Reuse `features/`, `packages/shared`, `packages/api-client`.
- Re-implement screens with React Native primitives.
- Expo Notifications wired to notification-svc.

---

## 14. Common Pitfalls (Avoid)

1. **Marking everything `"use client"`** → kills RSC benefits, bundle bloats. Default server, opt-in client.
2. **Fetching in `useEffect`** → waterfall, no SSR. Fetch in server component, pass props.
3. **State duplication** — server data in Zustand → desync. Always TanStack Query as source of truth.
4. **Storing access token in localStorage** → XSS risk. Memory + httpOnly refresh cookie.
5. **No loading + error states** → broken feel on slow networks. Every async UI needs both.
6. **Inline objects/arrays as props** → re-render storms. `useMemo` or move out.
7. **Skipping zod on URL params** → runtime crashes on bad input. Validate.
8. **Big monolith components** → impossible to test. Split when >150 lines or >2 responsibilities.
9. **Tailwind class soup** — `cn()` helper + extract to component when repeated 3+ times.
10. **No PWA manifest icons in right sizes** → install fails on some devices. Generate all sizes.
11. **Direct `fetch` calls bypassing tRPC** → loses types, caching, error handling. Always tRPC.
12. **Forgetting to revalidate after mutation** → stale UI. `queryClient.invalidateQueries` or use tRPC's auto-invalidate.

---

## 15. Definition of Done (per feature)

Feature ships when:
- [ ] Server component for initial paint, client only where needed.
- [ ] zod schema for any user input.
- [ ] Loading + error + empty states implemented.
- [ ] Mobile responsive (test 320px, 768px, 1280px).
- [ ] Keyboard navigable + axe-clean.
- [ ] Unit tests for `lib/` + `features/*/lib/`.
- [ ] Component tests for forms + lists.
- [ ] Sentry breadcrumbs in critical paths.
- [ ] PostHog event on key user action.
- [ ] Lighthouse: Perf ≥ 85, A11y ≥ 95.
- [ ] No console errors/warnings.
- [ ] Storybook story for reusable components.

---

## 16. Reference Commands

```bash
# Dev
pnpm --filter web dev

# Build
pnpm --filter web build

# Test
pnpm --filter web test
pnpm --filter web test:e2e

# Lint + typecheck
pnpm --filter web lint
pnpm --filter web typecheck

# Storybook
pnpm --filter web storybook

# Bundle analyze
pnpm --filter web build:analyze

# Generate tRPC types (after BFF change)
pnpm proto:gen && pnpm --filter web typecheck
```

---

## 17. Environment Variables

```env
# apps/web/.env.local
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_BFF_URL=http://localhost:4100   # public for client
BFF_URL=http://web-bff:4100                 # internal for server
NEXT_PUBLIC_CHAT_URL=http://localhost:4007
NEXT_PUBLIC_MAPBOX_TOKEN=...                # optional
NEXT_PUBLIC_POSTHOG_KEY=...
NEXT_PUBLIC_SENTRY_DSN=...
NEXT_PUBLIC_VAPID_PUBLIC_KEY=...
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=...                          # generate: openssl rand -base64 32
```

Validate via `lib/env.ts` zod schema at boot. Crash if missing.

---

Next: scaffold Phase 0 web app. Confirm + I generate boilerplate.
