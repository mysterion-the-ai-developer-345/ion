# Ion: Open Endpoints & REST API Survey

Source-level survey of the TJHSST Intranet (Ion) at commit `dedf971`. Everything here comes from reading the code; nothing was sent to the live `ion.tjhsst.edu`. Use of the API is governed by the AUP at `/docs/api-oauth-aup`.

## 1. How auth works

**DRF defaults** (`intranet/settings/__init__.py:669`)
- Authentication: OAuth2 bearer token (`django-oauth-toolkit` 3.0.1) **or** a Django session cookie. HTTP Basic auth is commented out ("Disabled for security").
- Default permissions:
  - `DenyRestrictedPermission`: logged in, and not `user`/`alum`/`service` type.
  - `OAuthTokenHasReadWriteScope`: OAuth tokens need the `read` scope for GET and `write` for anything else. Session requests skip this check.
- Pagination: `PageNumberPagination`, 50 per page (`?page=N`).
- `ObjectDoesNotExist` → 404 `{"details": [...]}`. Signup errors → 400 (`api/utils.py`).

**Per-user kill switch**: `user.oauth_and_api_access`. Most views check it, and `/api` returns 403 with an AUP notice when it is off.

**OAuth / OIDC** (`/oauth/`, `apps/oauth/`)
- Grant types allowed: **authorization code** and **client credentials**. Implicit, password and hybrid are disabled in `CSLApplication.GRANT_TYPES`.
  - `docs/source/developing/oauth.rst` still recommends "Implicit" for public clients. That advice is stale.
- PKCE is not required (`PKCE_REQUIRED: False`).
- OIDC is enabled with RS256 and RP-initiated logout.
- Scopes: `read`, `write`, `openid`, `profile`, `email`, `groups`.
- Custom claims (`oauth/validators.py`):
  - `profile` → given/family name, `preferred_username`
  - `email` → notification email, with `email_verified` always `true`
  - `groups` → group names and `is_sysadmin`
- Refresh tokens last 30 days. Apps marked `sanctioned` by tjCSL skip the consent screen.
- Standard DOT routes: `/oauth/authorize/`, `/oauth/token/`, `/oauth/revoke_token/`, `/oauth/introspect/`, `/oauth/userinfo/`, `/oauth/.well-known/openid-configuration`, `/oauth/.well-known/jwks.json`, `/oauth/logout/`, `/oauth/applications/…`.
  - Register/update/delete are Ion overrides gated on `oauth_and_api_access`.

## 2. REST API: `/api` (`apps/api/urls.py`)

Legend:
- **Public**: no authentication.
- **User**: a session or OAuth user token, not a restricted account, and API access on.
- **User or CC**: same as User, but a client-credentials token (no user attached) is also accepted.

| Method | Path | Auth | Notes |
|---|---|---|---|
| GET | `/api` | **Public** | Self-describing index (`api/views.py`) |
| GET | `/api/schedule` | **Public** | Future bell-schedule days; `?page_size=` max 7 |
| GET | `/api/schedule/<YYYY-MM-DD>` | **Public** | Unknown date → synthetic "NO SCHOOL" day with `id=-1` |
| GET | `/api/emerg` | **Public** | FCPS emergency/closure status |
| GET, POST | `/api/announcements` | User or CC | POST needs announcements admin. A CC token only sees announcements with no groups |
| GET, PUT, PATCH, DELETE | `/api/announcements/<pk>` | User or CC | Writes need announcements admin |
| GET | `/api/blocks` | User or CC | `?start_date=` / `?date=` (YYYY-MM-DD); page size up to 200 |
| GET | `/api/blocks/<pk>` | User or CC | Activities on a block |
| GET | `/api/activities`, `/api/activities/<pk>` | User or CC | Eighth-period activities |
| GET, POST | `/api/signups/user` | User or CC | List or create your own signups. POST body: `block`+`activity`, or `scheduled_activity`; optional `force` (admins only) |
| GET, POST | `/api/signups/user/<user_id>` | User or CC | GET returns `[]` unless the target has `show_eighth` on. POST needs eighth admin |
| GET, POST | `/api/signups/user/favorites` | User or CC | POST `{activity}` toggles a favorite |
| GET | `/api/signups/scheduled_activity/<id>` | User or CC | Roster is privacy-filtered, with minimal fields (id, name, username, url) |
| GET | `/api/profile`, `/api/profile/<pk>`, `/api/profile/<username>` | Any logged-in user | Removes middle name, absences, address, emails, phones, websites and admin flag. `student_id` stays only for teachers and eighth admins. Restricted users can read only their own profile |
| GET | `/api/profile/<pk or username>/picture[/<freshman…senior>]` | Logged in, not restricted | JPEG. Privacy is enforced in `Photo.binary`. Does **not** check `oauth_and_api_access` |
| GET | `/api/search/<query>` | User | User search (`/search?tips` for syntax). Returns only id, username, name, type and grade |
| GET | `/api/bus`, `/api/bus/<pk>` | User | Bus routes and status |

## 3. Non-API endpoints reachable without login

| Path | What it returns | Gate |
|---|---|---|
| `/`, `/login`, `/logout`, `/about`, `/reset_password` | Login and info pages | none |
| `/schedule/view`, `/schedule/embed` | Bell-schedule HTML. `embed` is iframe-able (`xframe_options_exempt`) | none |
| `/docs/{accounts,privacy,terminology,api-oauth-aup,…}` | Static policy pages | none |
| `/notifications/android/setup` (POST, CSRF-exempt) | Binds a GCM token to a one-time `android_gcm_rand` | Token must match |
| `/notifications/chrome/getdata` (CSRF-exempt) | Last push payload for the current user. Anonymous callers get a generic or schedule message | none |
| `/signage/display/<id>`, `/signage/eighth` | Signage pages, including the eighth roster view | Not restricted, or IP in `TJ_IPS` |
| `/signage/prometheus-metrics` | Online status per sign | IP in `ALLOWED_METRIC_SCRAPE_IPS`, or superuser |
| `/eighth/prometheus-metrics` | Signup counts and duplicate-signup metrics | IP allow-list, or eighth admin |
| `/prometheus/metrics` | `django-prometheus` | `PrometheusAccessMiddleware`: IP allow-list, or superuser |
| WebSocket `bus/` | Live bus board. Bus admins can push updates | Logged in and not restricted, or IP in `INTERNAL_IPS` |
| WebSocket `signage/display/<name>` | Sign heartbeat | Logged in, or IP in `INTERNAL_IPS` |
| `/static/*`, `/robots.txt`, `/manifest.json`, `/serviceworker.js` | Static files | none |

Everything else (eighth, announcements, polls, files, printing, profiles, courses, admin, etc.) uses `login_required` or a stricter decorator.

## 4. Observations worth a look

1. **The IP allow-lists trust the `X-Real-IP` header.** Six places use it (`middleware/monitoring.py:16`, `signage/views.py:32,148`, `eighth/views/monitoring.py:9`, `bus/consumers.py:19`, `signage/consumers.py:12`). They prefer that header over `REMOTE_ADDR`. If the production reverse proxy does not overwrite `X-Real-IP` with the real client address, anyone can spoof an allowed IP to read the Prometheus metrics, signage pages and bus websocket. This is safe only if nginx always sets the header. The nginx config is not in this repo, so this needs checking against the deploy.
2. **The signage websocket skips the restricted-user check.** `SignageConsumer` lets any logged-in user connect, including restricted ones. The HTTP view `check_internal_ip` rejects restricted users. The effect is limited to sending heartbeats that mark a sign as online.
3. **Client-credentials tokens crash user-centric eighth endpoints.** `IsAuthenticatedOrClientCredentials` accepts tokens with no user (`request.auth` is truthy). Views then call `request.user.id` or `request.user.is_eighth_admin` on `None` (`eighth/views/api.py:115,144,186`). The result is a 500 "Unknown error", not a data leak, but these routes should return 403 for CC tokens.
4. **Privacy fails closed for OAuth requests.** Privacy checks read `request.user` from thread-locals, set by Django middleware before DRF authenticates the bearer token. For OAuth calls the model therefore sees `AnonymousUser`. Teacher/admin overrides and "view my own hidden photo" don't apply over OAuth, though they do over a session.
5. **The picture endpoint is inconsistent with the rest.** `ProfilePictureDetail` doesn't check `oauth_and_api_access`, while profile, search and bus do. Model-level privacy still holds.
6. **The OAuth docs are stale.** `oauth.rst` recommends the Implicit grant, which the model has disabled. PKCE is optional, so public clients get no PKCE protection unless they opt in.
