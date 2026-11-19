# API Overview

Human-readable reference for the currently implemented TORRENT REST API. It is Markdown documentation, not an importable OpenAPI file. Examples use placeholders and reserved `example.test` addresses — never put real secrets, session values, or credentials here.

For local setup and run instructions, see the [repository README](https://github.com/OnTheHills/Torrent/blob/main/README.md).

---

## 1. Base URLs and conventions

| Environment | Base URL |
| --- | --- |
| Local Express backend | `http://localhost:5175/api` |
| Local Next.js frontend endpoints | `http://localhost:3000/api` |

The backend listener uses `PORT`. The frontend selects its backend through `BACKEND_API_URL` (server) and `NEXT_PUBLIC_API_URL` (browser).

- Send JSON with `Content-Type: application/json`, except multipart uploads.
- `{id}` / `{userId}` are normally 24-character MongoDB ObjectIds. Profile, user, TOR, and match IDs are different.
- Dates are JSON date strings. Admin date-only inputs such as `2026-11-09` are midnight Bangkok (`+07:00`).
- Successful reads/updates/deletes normally return `200`; creates return `201`. Deletes return the deleted document (not `204`).
- Most collection responses are plain arrays (no pagination). Admin list endpoints return the objects described below.
- No backend `PUT` routes are registered today; global write auth still covers PUT if one is added.
- Public TOR responses generally use `_id`; admin TOR presentation uses `id`.

---

## 2. Authentication and access

### Session cookie

Successful Google sign-in sets `torrent_session` (HttpOnly JWT) with `sub`, `role`, `email`, `iat`, and `exp`. The body returns user data; the JWT is not a body field.

| Setting | Behavior |
| --- | --- |
| `HttpOnly` | Yes |
| `SameSite` | `lax` |
| `Secure` | When `COOKIE_SECURE=true` |
| Path | `/` |
| Cookie max age | Seven days |
| JWT lifetime | `JWT_EXPIRES_IN` (default `7d`) |

Browser calls that need the session must use `credentials: "include"`. An `Authorization: Bearer …` header alone does not authenticate these routes. `CORS_ORIGIN` is a comma-separated allowlist with credentialed CORS.

### Writes

Every backend `POST` / `PUT` / `PATCH` / `DELETE` needs a valid session, except:

| Exception | Auth instead |
| --- | --- |
| `/api/auth/google` | Google ID-token verification (Origin/CSRF still apply) |
| `/api/line/webhook` | HMAC of the raw body via `x-line-signature` |

Logout requires a session. Missing session → `401 {"message":"Not signed in."}`. Invalid/expired → `401 {"message":"Session expired or invalid."}`.

GET / HEAD / OPTIONS are not forced to log in by the global write middleware; private GETs keep their own checks.

### Access labels

| Label | Meaning |
| --- | --- |
| Public | No local session |
| Session | Any valid session |
| Self/admin | Subject matches requested user, or `admin` |
| Owner/admin | Owns the profile/certificate, or `admin` |
| Vendor/admin | Role `vendor` or `admin` |
| Admin | Role `admin` |
| LINE signature | Valid `x-line-signature` |

### CSRF

Browser writes need an `Origin` exactly in `CORS_ORIGIN` and header `x-csrf-token` (includes Google login, logout, and uploads). Bad origin → `403` `INVALID_ORIGIN`. Bad/missing CSRF → `403` `INVALID_CSRF_TOKEN`. LINE webhooks skip Origin/CSRF.

1. `GET /api/auth/csrf` with `credentials: "include"` and `cache: "no-store"` → `200 {"csrfToken":"…"}` plus HttpOnly CSRF cookies.
2. Send that token in `x-csrf-token` on writes.
3. Refresh the token after login/logout. Keep it in memory only.

The shared frontend `api()` helper handles fetch, cache clear, and one stale-CSRF retry. Local HTTP uses `torrent_csrf` / `torrent_csrf_session`; HTTPS/`COOKIE_SECURE` (or production) uses `__Host-` Secure cookies. HMAC key: `CSRF_SECRET`, else `COOKIE_SECRET`, else `JWT_SECRET` — no hardcoded default.

---

## 3. Health

| Method | Full path | Access | Success |
| --- | --- | --- | --- |
| GET | `/` | Public | `200 {"message":"Backend is running"}` |
| GET | `/api/hello` | Public | `200 {"message":"Hello from Express!"}` |

These only prove the HTTP app is up — not DB or provider health.

---

## 4. Auth endpoints

Paths relative to Express `/api`.

| Method | Path | Access | Notes |
| --- | --- | --- | --- |
| GET | `/auth/csrf` | Public (trusted Origin) | `{csrfToken}` + CSRF cookies |
| POST | `/auth/google` | Public | `{credential, role?}` → user + session cookie |
| GET | `/auth/me` | Session | Current user (no `passwordHash`) |
| POST | `/auth/logout` | Session | `{ok:true}`, clears cookie |

Register with `role: "public"` or `"vendor"`. Login omits `role` (account must exist). Cannot register as `admin`. Registering an existing email → `409`.

---

## 5. Core resources

### Users

| Method | Path | Access |
| --- | --- | --- |
| POST / GET / DELETE | `/users`, `/users/{id}` | Admin (GET/PATCH `{id}` also Self/admin) |
| PATCH | `/users/{id}` | Self/admin |

Prefer `/auth/google` for end-user registration.

### Vendor profiles & certificates

| Method | Path | Access |
| --- | --- | --- |
| POST | `/vendor-profiles` | Session (owner = session) |
| GET | `/vendor-profiles`, `/vendor-profiles/{id}` | Public |
| GET | `/vendor-profiles/get/{userId}` | Self/admin |
| PATCH / DELETE | `/vendor-profiles/{id}` | Owner/admin |
| GET | `/vendor-profiles/certificates/{filename}` | Owner/admin → `image/png` |

Create/update may be JSON or multipart (`profile` JSON field + PNG fields `securityCertificates` / `aiCertificates` / `otherCertificates`). Max 5 images per category, 5 MiB each, PNG only. Omit a path array to keep it; `[]` clears that category.

### User bios

CRUD on `/user-bios` — reads Public; writes Session. Fields: unique `userId`, optional phone/email.

### TORs

| Method | Path | Access |
| --- | --- | --- |
| GET | `/tors`, `/tors/{id}`, aggregates below | Public |
| POST / PATCH / DELETE | `/tors`, `/tors/{id}` | Admin |

Aggregates: `/tors/budget-peers?category=…`, `/tors/top-departments-by-budget`, `/tors/category-distribution`.

Public list omits heavy OCR/requirements/history. Create/update may queue matching asynchronously.

### TOR matches

| Method | Path | Access |
| --- | --- | --- |
| GET | `/tor-matches`, `/tor-matches/{id}`, `/tor-matches/pending` | Public |
| GET / PATCH | `/tor-matches/mine`, `/tor-matches/mine/{id}` | Session |
| POST | `/tor-matches/ensure` | Session — `{torIds:[…]}` queues work |
| POST / PATCH / DELETE | `/tor-matches`… | Session |

Use `/mine` for dismiss/report (`{"dismissed":true}` / `{"badResult":true}`).

---

## 6. Admin operations

All `/admin/*` routes need an admin session. Writes usually require a `reason` (≥ 3 trimmed characters) and are audited.

| Area | Examples |
| --- | --- |
| Overview / sources | `GET /admin/overview`, `GET /admin/sources` |
| Review queue | `GET /admin/review`, `POST /admin/review/{id}`, `POST /admin/review/rescore` |
| TOR catalog | `GET/PATCH /admin/tors/{id}`, `POST /admin/tors/bulk`, `GET …/pdf` |
| Users | `GET/PATCH /admin/users/{id}` |
| Matches | `GET /admin/matches`, `POST /admin/matches/retry` |
| Settings | `GET /admin/settings`, `POST …/preview`, `POST …/apply` |
| Audit | `GET /admin/audit` |

Review decisions: `approve` | `fix` | `reject`. Bulk TOR actions: `hide` | `restore` | `review`.

---

## 7. Sync (admin POST)

No body required. Examples: `/sync`, `/sync/all`, `/sync/data-go-process5`, `/sync/bma-egp2`, `/sync/egp-rss`, `/sync/ocr`, `/sync/ocr/bma`. Response is typically `200 {"message":"…","data":…}`; matching may continue after the HTTP response. Provider keys stay on the server.

---

## 8. LINE

| Method | Path | Access |
| --- | --- | --- |
| GET | `/line/status` | Vendor/admin |
| POST | `/line/link/start`, `/line/unlink` | Vendor/admin |
| PATCH | `/line/digest` | Vendor/admin — `{enabled:boolean}` |
| POST | `/line/webhook` | LINE signature |

Linking uses a short-lived code sent to the Official Account. Webhook verifies `x-line-signature` over exact body bytes.

---

## 9. Next.js host endpoints

Separate from Express (local port 3000):

| Method | Path | Access |
| --- | --- | --- |
| GET | `/api/sources/health` | Public — live probe results |
| GET | `/api/admin/tors/{id}/pdf` | Admin — proxies PDF via backend session |

---

## 10. Calling the API

Browser write pattern:

```javascript
const tokenResponse = await fetch("http://localhost:5175/api/auth/csrf", {
  credentials: "include",
  cache: "no-store",
});
const { csrfToken } = await tokenResponse.json();

const response = await fetch("http://localhost:5175/api/line/digest", {
  method: "PATCH",
  credentials: "include",
  headers: {
    "Content-Type": "application/json",
    "x-csrf-token": csrfToken,
  },
  body: JSON.stringify({ enabled: true }),
});
```

Prefer the shared frontend `api()` helper in normal app code.

Public curl:

```bash
curl 'http://localhost:5175/api/tors/category-distribution'
```

Manual authenticated curl needs an allowed `Origin`, cookie jar, and `x-csrf-token` from `/auth/csrf`. After Google login, fetch CSRF again before the next write.

---

## 11. Errors

Most controller errors:

```json
{"message":"Description of the error"}
```

Google auth may also include a `code`.

| Status | Typical meaning |
| --- | --- |
| 400 | Validation / malformed input |
| 401 | Missing/invalid session, bad Google credential, bad LINE signature |
| 403 | Origin/CSRF, role/ownership, disabled account |
| 404 | Missing resource or unmatched route |
| 409 | Registration conflict or duplicate profile |
| 413 | Upload/request too large |
| 500 | Server / provider failure |
| 502 | Upstream PDF failure |

Do not treat error message text as a stable contract.

---

## 12. Code map

| Concern | Location |
| --- | --- |
| App + routers | `backend/src/app.js`, `backend/src/routes` |
| Write auth | `backend/src/middleware/requireMutationAuth.js` |
| CSRF | `backend/src/middleware/csrfProtection.js` |
| Session | `backend/src/middleware/requireAuth.js`, `backend/src/utils/session.js` |
| Controllers / models | `backend/src/controllers`, `backend/src/models` |
| Admin service | `backend/src/services/admin/adminService.js` |
| Browser client | `frontend/src/lib/api.ts` |
| Regression tests | `backend/tests/mutationAuth.test.js`, `frontend/tests/csrf-api.test.mjs` |

Keep this page aligned when routes, cookies, or CSRF behavior change.
