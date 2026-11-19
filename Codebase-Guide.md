# Codebase Guide

Starting point for reading TORRENT. It maps runtime services, backend layers, frontend routes, and the main data paths. Names in the code match the terms used here.

Related wiki pages: [API Overview](API-Overview) · [Software Design Document (SDD)](Software-Design-Document) · [Software Requirements Specification](Software-Requirements-Specification)

How to run the stack: [repository README](https://github.com/OnTheHills/Torrent/blob/main/README.md)

---

## 1. The application in one picture

```text
Official feeds (data.go / Process5, optional BMA / RSS / …)
        │
        ▼
  Sync job + OCR + classify     Vertex AI (classify / match)
        │                              │
        └──────────► MongoDB ◄─────────┘
                       │
         Express /api/*│  (session cookie + CSRF on writes)
                       │
              Next.js App Router
         public / vendor / admin UI
```

**Auth path**

```text
Google Identity → login/register UI → POST /api/auth/google
  → verify ID token → HttpOnly torrent_session cookie
  → SessionProvider GET /api/auth/me → UI reads role
```

**Matching path**

```text
Eligible TOR created/updated (sync or admin)
  → TorMatchJob queued → matchTors worker
  → matchWithVertex (profile + certificates) → TORMatch documents
  → vendor /app/matches (+ optional email / LINE digest)
```

---

## 2. Repository layout

```text
.
├── frontend/          Next.js 16 + React 19 + TypeScript UI
├── backend/           Express 5 + Mongoose REST API + workers
├── docker-compose.yml Frontend, backend, MongoDB (+ secrets-init profile)
├── process.sh         Regenerates Compose secrets and rebuilds services
├── README.md          Runbook (install, Docker, first admin, troubleshooting)
└── .github/           CI workflows
```

Three runtime services in Compose: **frontend** (`:3000`), **backend** (`:5175`), **mongo** (`:27017`).

---

## 3. Read the project in this order

1. `docker-compose.yml` — three services, secret mounts, upload volume.
2. `backend/src/server.js` — DB connect, listen, then schedulers (match, sync, LINE digest, email).
3. `backend/src/app.js` — CORS, cookies, mutation auth, CSRF, routers.
4. `backend/src/jobs/syncAPI.js` — active ingestion source(s), OCR, merge, enqueue matching.
5. `frontend/src/lib/api.ts` — URL selection, CSRF, shared `api()` client, TOR helpers.
6. `frontend/src/app/layout.tsx` — fonts, Google script, Query / Locale / Session / Saved providers.
7. One route group layout: `(public)`, `(vendor)/app`, or `(admin)/admin` — shells + `requireSession`.

---

## 4. Backend

Stack: **Express 5**, **Mongoose**, **node-cron**, **Vertex (`@google/genai`)**, path alias `@` → `src` via `module-alias`.

### 4.1 Startup and request path

| Area | Role |
| --- | --- |
| `src/server.js` | Load secrets/env, connect DB, `app.listen`, start schedulers |
| `src/config/secrets.js` | Validates required secrets (file-based when `SECRETS_ONLY=true`) |
| `src/app.js` | CORS + cookies → CSRF issue route → `requireMutationAuth` → CSRF protect → JSON → mount `/api/*` |
| `src/utils/connectDatabase.js` | Mongo connect; wait for indexes before continuing |
| `src/routes/*` | HTTP method + path only; hand off to controllers |
| `src/controllers/*` | Map HTTP ↔ service calls; pick status/body |
| `src/services/*` | Domain logic (auth, TOR, admin, LINE, email, AI, sync adapters) |
| `src/repositories/*` | All Mongoose queries |
| `src/models/*` | Schemas / collections |
| `src/middleware/*` | Session, roles, ownership, CSRF, certificate upload |
| `src/jobs/*` | Sync coordinator + match worker |
| `src/scheduler/*` | Cron / resume hooks around jobs |

Middleware order for writes: **cookie parse → mutation auth → Origin/CSRF → body parse → route**. LINE webhook keeps raw body for HMAC and skips browser CSRF.

### 4.2 API routers

| Mount | Router | Responsibility |
| --- | --- | --- |
| `/api/auth` | `authRoute.js` | CSRF token already issued on app; Google login, me, logout |
| `/api/users` | `userRoute.js` | User CRUD (mostly admin / self) |
| `/api/vendor-profiles` | `vendorProfileRoute.js` | Profiles + certificate PNG upload/serve |
| `/api/user-bios` | `userBioRoute.js` | Lightweight contact bios |
| `/api/tors` | `torRoute.js` | Public catalog, aggregates; admin create/update/delete |
| `/api/tor-matches` | `torMatchRoute.js` | Matches, `/mine`, ensure/queue |
| `/api/sync` | `syncRoute.js` | Admin-triggered ingestion / OCR pipelines |
| `/api/admin` | `adminRoute.js` | Overview, review, catalog, users, audit, settings, matches |
| `/api/line` | `lineRoute.js` | Link status, digest, webhook |
| `/api/email-alerts` | `emailAlertRoute.js` | Email alert preferences / delivery hooks |

Endpoint contracts: [API Overview](API-Overview).

### 4.3 Models (MongoDB)

| Model | Collection role |
| --- | --- |
| `user/User` | Accounts (email, Google subject, role, disabled) |
| `user/UserBio` | Optional phone/email bio |
| `vendor/VendorProfile` | Capabilities, past projects, certificate paths |
| `tor/TOR` | Procurement records (source, stage, budget, OCR, review flags) |
| `tor/TORMatch` | Vendor↔TOR score, reasons, dismiss/report |
| `tor/TorMatchJob` | Durable matching queue / leases |
| `sync/SyncRun` | Sync run history for admin sources UI |
| `admin/AdminSettings` | Keywords + classification thresholds |
| `admin/AuditLog` | Admin action audit trail |
| `email/EmailAlert` | Email alert state / preferences |

### 4.4 Ingestion and sync

`jobs/syncAPI.js` loads per-source `fetch` + `adapter` under `services/tor/api/<name>/`.

| Source key | Role today |
| --- | --- |
| **`dataGoProcess5`** | **Active** scheduled/default sync — data.go discovery + Process5 documents |
| `process3Process5` | Manual / comparison pipeline |
| `dataGo` | Manual data.go path |
| `bmaEgp2` | Manual BMA e-GP2 (+ plan PDF hydrate/OCR) |
| `egpRss` | Manual e-GP RSS |

Flow per source: **fetch → adapt → saveChanged → optional OCR → merge duplicates → classify/score → enqueue matches**.

Schedulers:

| Scheduler | Behavior |
| --- | --- |
| `syncScheduler` | Optional `FETCH_ON_STARTUP=true`; daily **00:00 Asia/Bangkok** |
| `matchScheduler` | Resumes unfinished `TorMatchJob`s on boot (`matchTors.kick`) |
| `lineDigestScheduler` | Monday **09:00 Asia/Bangkok** weekly digest |
| `emailAlertScheduler` | Cron from `emailAlertConstants` |

OCR lives under `services/tor/ocr/` (`ocrEgp`, `ocrBmaPlans`, PDF text helpers). Classification / review scoring under `services/admin/`. Vertex client: `services/ai/vertexClient.js`; matching: `services/tor/matchWithVertex.js`.

### 4.5 Scripts

Under `backend/scripts/`:

| Script | Purpose |
| --- | --- |
| `promote-admin.js` | First admin bootstrap (`npm run promote-admin -- email`) |
| `sync-docker-secrets.js` | Materialize Compose secrets from `.env` |
| `probe-sources.js` / `probe-vertex.js` | Connectivity probes |
| `enrich-sme-announcements.js` / `reconcile-tor-merges.js` | Maintenance |

Tests: `backend/tests/*.test.js` (run with `npm test` / node `--test` + module-alias).

---

## 5. Frontend

Stack: **Next.js 16 App Router**, **React 19**, **TypeScript**, **Tailwind 4**, **TanStack Query**, **Radix/shadcn-style UI**, **Hugeicons**.

### 5.1 App Router audiences

| Group | URL prefix | Gate | Shell |
| --- | --- | --- | --- |
| `(public)` | `/`, `/monitor`, `/tors`, `/dashboard`, … | None (public) | Public layout |
| `(auth)` | `/login`, `/register` | Guest flows | Auth layout |
| `(vendor)/app` | `/app/*` | `requireSession(["vendor","admin"])` | Vendor `AppShell` |
| `(admin)/admin` | `/admin/*` | `requireSession(["admin"])` | Admin `AppShell` |

`requireSession` (server) reads `torrent_session`, calls backend `/auth/me`, redirects if missing/wrong role.

Route constants: `src/config/routes.ts`. Nav: `src/config/navigation.ts`. Agency metadata/logos: `src/config/agencies.ts` + `public/agency_logos/`.

### 5.2 Main pages

**Public**

| Path | Purpose |
| --- | --- |
| `/` | Landing |
| `/monitor` | Public TOR monitor |
| `/tors`, `/tors/[id]` | Listings + detail |
| `/dashboard` | Budget / distribution charts |

**Vendor (`/app`)**

| Path | Purpose |
| --- | --- |
| `/app`, `/app/landing` | Vendor home |
| `/app/tors`, `/app/tors/[id]` | Listings + detail (fit / watch) |
| `/app/matches` | Match inbox |
| `/app/saved` | Watchlist |
| `/app/alerts` | Notification / alert settings |
| `/app/profile` | Capability profile + certificates + past work |
| `/app/dashboard` | Vendor dashboard |

**Admin (`/admin`)**

| Path | Purpose |
| --- | --- |
| `/admin` | Overview |
| `/admin/sources` | Feed health / sync runs |
| `/admin/review`, `/admin/review/[id]` | Classification queue |
| `/admin/tors`, `/admin/tors/[id]` | Catalog ops + PDF |
| `/admin/users`, `/admin/users/[id]` | Accounts |
| `/admin/matches` | Matching job board |
| `/admin/settings` | Keywords / thresholds |
| `/admin/audit` | Audit log |

### 5.3 Next.js API routes (frontend host)

| Path | Role |
| --- | --- |
| `app/api/sources/health` | Live source probes (`lib/sources/probe.ts`) |
| `app/api/admin/tors/[id]/pdf` | Proxies admin PDF via backend session |

These do **not** go through Express mutation/CSRF middleware.

### 5.4 `src/lib` and providers

| Module | Role |
| --- | --- |
| `lib/api.ts` | Backend base URL (server vs browser), CSRF, `api()`, TOR/dashboard fetch helpers |
| `lib/auth.ts` | `googleLogin` / `getMe` / `logout` |
| `lib/require-session.ts` | Server layout gate |
| `lib/i18n/*` | EN/TH copy |
| `lib/tors-query.ts`, `budget*.ts`, `listing-stage.ts`, … | Listing/dashboard helpers |
| `types/tor.ts` | Frontend TOR shape |

Providers (root layout): **QueryProvider** → **LocaleProvider** → **SessionProvider** → **SavedProvider**. Audience layouts wrap **AudienceProvider** + **AppShell**.

Components are grouped by feature: `components/home`, `monitor`, `tor`, `dashboard`, `admin`, `profile`, `layout`, `ui`, …

Brand mark: `public/torrent_logo.png` via `components/layout/brand-lockup.tsx`. Banner asset: `public/torrent_banner.png` (docs/wiki).

### 5.5 Frontend tests

`frontend/tests/*.test.mjs` — CSRF client, dashboard contracts, chart helpers, ingestion helpers (`node --test`).

---

## 6. Cross-cutting flows

### 6.1 Session and CSRF

1. Browser loads Google GIS script (root layout).
2. Credential posted to `/api/auth/google` with CSRF + allowed Origin.
3. Backend sets `torrent_session`; client refreshes CSRF (token bound to JWT).
4. Later writes use `api()` → CSRF header + cookies.
5. Server components pass the cookie to `/auth/me` for layout gates.

### 6.2 Vendor profile and matching

1. Vendor edits `/app/profile` (JSON or multipart certificates).
2. Stored under `VendorProfile` (+ `upload/` PNGs on the backend volume).
3. Profile save does **not** by itself bulk-enqueue all TORs; matching runs when eligible TORs are created/updated (sync/admin) or via `/tor-matches/ensure`.
4. Worker uses Vertex; results appear in `/app/matches`.

### 6.3 Admin review loop

1. Sync/OCR/classify produces confidence bands.
2. Low-confidence items → `/admin/review`.
3. Approve / fix / reject → audit log; visibility updates.
4. Catalog ops and PDF under `/admin/tors`.

---

## 7. Environment and secrets (where they live)

| Concern | Where |
| --- | --- |
| Local npm | `backend/.env` (never commit) |
| Compose | `env_file` + Docker secrets via `process.sh` / `scripts/sync-docker-secrets.js` |
| Frontend → API | `BACKEND_API_URL` (SSR), `NEXT_PUBLIC_API_URL` (browser) |
| CORS | `CORS_ORIGIN` allowlist (exact origins) |

Do not put secret values in the wiki or frontend code. See README for first-admin promotion and Compose tips.

---

## 8. What not to confuse

| Topic | Clarification |
| --- | --- |
| Active sync vs manuals | Default automated path is **`dataGoProcess5`**; other adapters are manual/admin |
| Express vs Next `/api` | Catalog/auth/admin JSON are Express `:5175`; only health + PDF proxy are Next `:3000` |
| `mock.ts` | Residual/demo data helpers — live screens prefer the API |
| Matching vs profile save | TOR changes queue jobs; profile updates wait for the next TOR processing |
| Wiki vs README | Narrative docs → wiki; install/run → README |

---

## 9. Keeping this guide honest

When you change routers, schedulers, route groups, or the active sync source, update this page in the same PR / wiki edit. Prefer linking [API Overview](API-Overview) for request/response detail instead of duplicating every endpoint here.
