# PROJECT_CONTEXT — GO Web Panel

Snapshot observed from repository files on 2026-12-18 (branch `main`, latest commit `38e4c07`).

This file supplements [`AGENTS.md`](AGENTS.md) and the documents in [`docs/`](docs/). Where docs and code disagree, the code is what this snapshot documents; disagreements are flagged below.

---

## 1. What this project is

- Web panel (`package.json` name: `webpanel`) for OPD staff, Kabid verifiers, and kabupaten supervisors to handle citizen reports ("Lapor Bunda" / Panel Aduan).
- **Thin client only**: there is no database access, no ORM, no migrations, and no PHP code in this repo (`composer.json` is absent).
- All business data comes through the Nawasara staff API. Referenced backend in `AGENTS.md`: the separate `nawasara-dev` repo under `D:\applications\Herd\nawasara-dev` (outside this repo; needs review if you need to inspect server rules).
- Login is Keycloak SSO via NextAuth/Auth.js. The panel is a Next.js App Router application with server-rendered pages and client components for interactive work.

Main capabilities implemented in the current tree:

| Area | Route | Purpose |
|---|---|---|
| Login | `/login` | Keycloak SSO sign-in and access-denied modal |
| Dashboard | `/dashboard` | Kabupaten SLA summary, maps, trends, attention list, period filter |
| Reports inbox | `/reports` | OPD report list with inline/side detail panel, filters, search, pagination |
| Verification | `/verification`, `/verification/[code]` | Kabid verification queue and detail/action page |
| Manage verifiers | `/team` | Admin OPD employee directory, assign/revoke verifier role |
| API/auth handlers | `/api/...` | NextAuth, backchannel logout, revoke access, evidence upload, photo proxy, districts, report detail, OPD employee search |

Out of scope according to `README.md`/`AGENTS.md`: policy configuration, category management, and admin monitoring (those live in Nawasara).

---

## 2. Tech stack and dependencies

From `package.json`, `next.config.ts`, `components.json`, `Dockerfile`, and config files:

- **Framework:** Next.js `^16.4.6` (App Router), React `19.2.9`, TypeScript `^5` (`strict: true` in `tsconfig.json`).
- **Next.js 16 specifics:** `src/proxy.ts` is the request gate, replacing `middleware.ts`. `next.config.ts` uses `output: "standalone"`.
- **Auth:** `next-auth` `^5.0.0-beta.32` with Keycloak provider.
- **Styling/UI:** Tailwind CSS `^4` (`@tailwindcss/postcss`), shadcn/ui config (`style: radix-nova`, Lucide icons), `radix-ui`, `class-variance-authority`, `clsx`, `tailwind-merge`, `tw-animate-css`, `vaul`.
- **UI utilities:** `@tanstack/react-table`, `recharts`, `leaflet` + `leaflet.markercluster`, `three` (login background), `next-themes`, `sonner`, `date-fns`, `react-day-picker`, `embla-carousel` packages.
- **Fonts:** `Source_Sans_3` (body) and `Lexend` (headings), loaded in `src/app/layout.tsx`.
- **Lint:** ESLint 9 + `eslint-config-next` (`eslint.config.mjs`).
- **Runtime used in CI/Docker:** Node 24 (`node:24-alpine` in `Dockerfile`, Node 24 in `.github/workflows/docker-push.yml`).
- **Tests:** no test script, test framework dependency, or `*.test.*` / `*.spec.*` files found (needs review if tests are expected to be added).

---

## 3. Repository layout and key logic

```text
.
├─ src/
│  ├─ app/
│  │  ├─ layout.tsx                 Root layout: fonts, ThemeProvider, SessionProvider, TokenDebug, Toaster
│  │  ├─ globals.css                Theme tokens / Tailwind CSS
│  │  ├─ (auth)/login/page.tsx      Login page (reads denied-identity cookie on server)
│  │  ├─ (panel)/
│  │  │  ├─ layout.tsx              Panel shell: auth + /me + GO access context + AppSidebar
│  │  │  ├─ page.tsx                "/" redirects to /dashboard
│  │  │  ├─ dashboard/page.tsx      Dashboard summary, maps, charts, period filter
│  │  │  ├─ reports/page.tsx        Report inbox; detail opens in side panel
│  │  │  ├─ verification/page.tsx   Verification queue
│  │  │  ├─ verification/[code]/    Verification detail/action page
│  │  │  └─ team/page.tsx           Kelola Pemeriksa (OPD admin)
│  │  ├─ api/
│  │  │  ├─ auth/[...nextauth]/     NextAuth handlers
│  │  │  ├─ auth/backchannel-logout Keycloak back-channel logout receiver
│  │  │  ├─ auth/revoke-access      Signs out panel session, redirects to /login?error=AccessDenied
│  │  │  ├─ opd/employees           Panel-side OPD employee search route (registry + jabatan filter)
│  │  │  ├─ photos                  Authenticated image proxy (SSRF guard, PHOTO_PROXY_HOSTS)
│  │  │  ├─ regions/districts       Public cached passthrough of district coordinates
│  │  │  ├─ reports/[code]          Panel-side report detail route (auth + byRole check)
│  │  │  └─ reports/[code]/evidence Panel-side evidence upload passthrough (keeps token server-side)
│  │  └─ theme-preview/             Standalone theme/component preview pages (excluded by proxy matcher)
│  ├─ components/                   App-level components (sidebar, login form, empty/error/loading, etc.)
│  │  └─ ui/                        shadcn-generated UI primitives (button, table, dialog, etc.)
│  ├─ features/
│  │  ├─ account/                   /me client, permission helpers, types, non-officer notice
│  │  ├─ dashboard/                 summary API, period utilities, districts, types, charts/map/cards
│  │  ├─ reports/                   report API, types, image prep, selection event, all report UI
│  │  └─ team/                      OPD member/employee API and verifier assignment UI
│  ├─ hooks/use-mobile.ts
│  ├─ lib/
│  │  ├─ api.ts                     Single HTTP client for browser/server modes; ApiError; api/registryApi
│  │  ├─ auth.ts                    NextAuth config, Keycloak, token refresh, signIn gate, JWT/session callbacks
│  │  ├─ go-access.ts               /me-based GO access evaluation
│  │  ├─ go-access-context.ts       Reads proxy-injected x-go-panel-* headers in server components
│  │  ├─ go-denied-identity.ts      Signed httpOnly cookies for denied identity/diagnostic
│  │  ├─ jabatan.ts                 Prefix matching for GO_ALLOWED_JABATAN (used by /api/opd/employees)
│  │  ├─ logout-blocklist.ts        In-memory sid blocklist for back-channel logout
│  │  ├─ photo-proxy-guard.ts       Allowlist + private-IP blocking for /api/photos
│  │  ├─ client-session.ts          withTokenRefresh (retry once on 401)
│  │  ├─ format.ts                  Indonesian date/number formatting, forced Asia/Jakarta timezone
│  │  └─ utils.ts                   cn() helper
│  ├─ types/next-auth.d.ts          Session/JWT type augmentation
│  └─ proxy.ts                      Next 16 gate; injects access context headers
├─ docs/                            PRD, PLAN, ARCHITECTURE, DEPLOY, fixtures, requirements notes
├─ .github/workflows/docker-push.yml  CI: verify (tsc + lint), build/push image on main
├─ Dockerfile, docker-compose.yml, docker-compose.prod.yml
└─ package.json, next.config.ts, tsconfig.json, eslint.config.mjs, components.json
```

Important naming/location conventions from `AGENTS.md` and observed code:

- Code identifiers and folder/file names are English; user-facing labels and comments are Indonesian.
- Routes use English path names (e.g. `/verification`, `/reports`, `/team`), while visible labels are Indonesian.
- Official institution/domain abbreviations (`OPD`, `SLA`, `NIP`, `Kabid` in labels) are kept as-is.
- Components use role/flow names where appropriate (e.g. `ValidatorSearch`, not `KabidSearch`).
- shadcn components live in `src/components/ui/`; app components live in `src/components/`.
- Server Components fetch data; `"use client"` is used for interaction/state/browser APIs.

---

## 4. Network and API client behavior

### `src/lib/api.ts`

- Exports `ApiError` (`status`, `message`, `body`), `api` client for prefix `/api/v1/staff/aspirations`, and `registryApi` client for prefix `/api/v1/staff/registry`.
- Runtime base URL:
  - Server: `process.env.API_BASE_URL ?? "http://localhost:8000"`.
  - Browser: empty string, so requests are relative paths through the Next.js rewrite.
- Sends `Accept: application/json`, adds `Authorization: Bearer <token>` when a token is passed, adds JSON `Content-Type` when a body is present.
- 30-second timeout using `AbortController`; combines with an optional external signal via `AbortSignal.any`.
- Error parsing reads both `{ error: { message } }` and `{ message }`, falling back to raw text or `Permintaan gagal (<status>)`.
- Handles `204` and empty/non-JSON success responses without throwing.
- Does **not** refresh tokens itself; refresh is done in auth callbacks, and client actions retry once via `withTokenRefresh` helper.

### Next.js rewrite (`next.config.ts`)

- Rewrites `/api/v1/staff/aspirations/:path*` to `${API_BASE_URL}/api/v1/staff/aspirations/:path*`.
- `API_BASE_URL` is validated as an absolute `http://` or `https://` URL and is baked into the build output; changing backend requires a rebuild. The server-side fetches read `API_BASE_URL` at runtime (documented in comments in `next.config.ts`, `docker-compose.prod.yml`, and `src/app/api/reports/[code]/evidence/route.ts`).

### Panel route handlers (internal API)

- `GET /api/reports/[code]`: requires session and `checkGoAccess` with `allowed && byRole`; fetches report detail through `fetchReportDetail`.
- `POST /api/reports/[code]/evidence`: requires session; forwards `photo`, optional `caption`, and `source` to the backend evidence endpoint with the session bearer token; returns backend JSON or `{ error: { code, message } }`.
- `GET /api/photos?url=...`: requires session; host must be in `PHOTO_PROXY_HOSTS` allowlist; redirects are checked manually up to 3 hops; private/loopback/link-local hosts are blocked; only `image/*` responses are forwarded.
- `GET /api/regions/districts`: no auth; server fetch to `${API_BASE_URL}/api/v1/aspirations/regions/districts`, returns filtered coordinates with public cache headers.
- `GET /api/opd/employees?q=&page=`: requires session; calls registry `/opd/employees` via `registryApi`; filters by `GO_ALLOWED_JABATAN` using prefix match (`matchesJabatan`), excludes the caller's own NIP, scans up to 5 pages, caps at 10 results; returns `meta.reason` values such as `not_linked_to_opd`, `jabatan_not_configured`, `no_match`.
- `GET /api/auth/backchannel-logout`: receives `logout_token` form field; decodes JWT payload without signature verification; validates `iss`, `aud`, `exp`, and backchannel-logout event; adds `sid` to in-memory blocklist; returns `204`.
- `GET /api/auth/revoke-access`: calls `signOut({ redirectTo: "/login?error=AccessDenied" })`.

---

## 5. Data types and API contract (observed in code)

There is no database schema in this repository. Types in `src/features/*/types.ts` mirror backend responses.

### Report types (`src/features/reports/types.ts`)

- `ReportStatus`: `"dispatched" | "in_progress" | "awaiting_verification" | "resolved" | "rejected"`; code also handles arbitrary string statuses by falling back to the raw value.
- `STATUS_LABEL`:
  - `dispatched` → `Diteruskan ke OPD`
  - `in_progress` → `Sedang Ditangani`
  - `awaiting_verification` → `Menunggu Pemeriksaan`
  - `resolved` → `Selesai`
  - `rejected` → `Belum Dapat Diproses`
- `ReportListItem`: `code`, `status`, `title`, `opd_name | null`, `category` (`code`, `name`, `is_sensitive`, optional `requires_evidence`), `location` (`latitude`, `longitude`, `address`, `accuracy_m`), `is_anonymous`, `reporter_name | null`, `sla`, `responded_by | null`, `verifier_name | null`, `verified_at | null`, `rating | null`, `support_count`.
- `ReportSla`: `received_at`, `response_due_at`, `first_responded_at`, `due_at`, `resolution_submitted_at`, `verification_due_at`, boolean flags `response_overdue`, `resolution_overdue`, `verification_overdue`, and `response_hours`, `solution_hours`.
- `ReportDetail`: list fields plus `description`, `reporter_phone?`, `photos: ReportPhoto[]`, `timeline: ReportTimelineEntry[]`.
- `ReportPhoto`: `kind`, `url | null`, `source`, `captured_at`, `suspect`, optional `caption`.
- `ReportTimelineEntry`: `status`, `body | null`, `by | null`, `at`, optional `internal`.
- `VerificationQueueItem`: `ReportListItem` with `reporter_name | null`.
- Pagination envelope: `{ data, links: { first, last, prev, next }, meta: { current_page, from, last_page, per_page, to, total } }`.

### Account types (`src/features/account/types.ts`)

`StaffMe` from `GET /api/v1/staff/aspirations/me` includes `sub`, `nip | null`, `name | null`, `email | null`, `is_petugas`, `roles[]`, `permissions[]` (only `aspirations.*`), `opd: { id, name } | null`, `scope: "all" | "opd" | "none" | string`, `is_verifier`, and `simas` fields (`nama`, `jabatan`, `jenis_jabatan`, `jenis_kepegawaian`, `skpd`, `unit`, `synced_at`).

- `fetchMe(token)` is wrapped in React `cache()` and returns `null` on failure rather than throwing.
- Permission helpers in `src/features/account/api.ts`: `hasPermission`, `canVerifyReports` (`aspirations.report.verify`), `canManageVerifiers` (`aspirations.verifier.manage`).

### Dashboard types (`src/features/dashboard/types.ts`)

- `DashboardSummary`: `total`, optional `dispatched`, `in_progress`, optional `awaiting_verification`, `resolved`, `overdue`, `average_rating | null`, `total_change_pct | null`.
- `DashboardData`: `total`, `total_change_pct`, optional `dispatched`, `in_progress`, `overdue`, `resolved`, `average_rating`, `daily_trend: DailyTrendPoint[]`, `top_categories: CategoryIssue[]`, `map_points: DashboardMapPoint[]` (aggregate per district: `district_code`, `district_name | null`, `total`), `attention: AttentionItem[]` (`code`, `title | null`, `overdue_days`).
- `ReportMapPoint` (`code`, `latitude`, `longitude`) is used for the second map layer of the caller's own OPD reports.

### Verifier/team types

- `features/reports/api.ts`: `Verifier` (`id`, `name`, `email | null`, optional `nip`, `opd_name | null`, `membership`), `VerifierResult` (`data`, optional reason `no_match | no_verifier_in_opd | not_linked_to_opd`), `OpdEmployee`, `OpdEmployeeResult`.
- `features/team/api.ts`: `OpdMember` (`id`, `name`, `email`, `is_verifier`), `AssignVerifierResult`, `RevokeVerifierResult`, `OpdEmployee` with `officer_role`, `pending_role`, labels, `synced_at`.

---

## 6. Auth, access control, and workflows

### Authentication (`src/lib/auth.ts`)

- NextAuth with Keycloak provider, `session.strategy: "jwt"`.
- `pages`: `signIn: "/login"`, `error: "/login"`.
- `signIn` callback checks `account.access_token`; calls `checkGoAccess(access_token)`; denies login when access is not allowed. Denied identity/diagnostic data is stored in signed httpOnly cookies (`go_denied_identity`, `go_denied_diag`), not query parameters.
- `jwt` callback on first login stores `accessToken`, `refreshToken`, `expiresAt`, `kcUserId` (from access token `sub`), `preferredUsername`, and `sid` (from id token). It checks the logout blocklist, refreshes tokens via Keycloak token endpoint when expired or when `trigger === "update"` requests `refreshAccessToken: true`, and coalesces concurrent refreshes by refresh token. Refresh failure sets `error = "RefreshAccessTokenError"`.
- `session` callback exposes `accessToken`, `error`, `user.id`, `user.preferredUsername`.
- `TokenDebug` logs the access token only when `NODE_ENV !== "production"`; it returns `null` in production.
- Back-channel logout blocklist is in-memory (`Map<string, number>`) with hourly cleanup; comments flag multi-instance limitation and that logout token signature verification is still a TODO.

### Request gate (`src/proxy.ts` + `src/lib/go-access.ts`)

- `proxy.ts` uses `auth(...)` and matcher `["/((?!api|theme-preview|_next/static|_next/image|favicon.ico).*)"]`.
  - `/api` routes are outside the proxy matcher and must enforce auth themselves.
  - `/theme-preview` is currently excluded from the auth gate.
- For logged-in panel requests, it calls `checkGoAccess(token)` on every request.
- `checkGoAccess`:
  - If both `GO_ALLOWED_ROLES` and `GO_ALLOWED_JABATAN` are empty, returns `{ allowed: false, detail: "allowlist_empty" }`.
  - Fetches `GET /me` via `api.get("/me", { token, cache: "no-store" })`.
  - `evaluateGoAccess` extracts identity (`nip`, `nama`, `opd`) from `nip`, `name`/`simas.nama`, `opd.name`/`simas.skpd`.
  - Role match is **exact** (trimmed, lowercase list membership) against `GO_ALLOWED_ROLES`; if matched → `reason: "role"`, `byRole: true`.
  - Otherwise jabatan match is **exact** against `GO_ALLOWED_JABATAN` in this function (note: `/api/opd/employees` uses prefix matching via `src/lib/jabatan.ts`); if matched → `reason: "jabatan"`, `byRole: false`.
  - `canVerify` is true when `permissions` contains `aspirations.report.verify`.
- Proxy behavior:
  - Unauthenticated non-login request → redirect `/login`.
  - Logged-in `/login` → redirect `/dashboard`.
  - `RefreshAccessTokenError` → redirect `/login`.
  - Failed/denied GO access → redirect to `/api/auth/revoke-access` with signed denied cookies.
  - `/reports` or `/reports/...` requires `byRole`, else redirect `/dashboard`.
  - `/verification` or `/verification/...` requires `reason === "jabatan"`, else redirect `/dashboard`.
  - On allowed panel requests, injects upstream request headers: `x-go-panel-access-reason`, `x-go-panel-by-role`, `x-go-panel-can-verify`, `x-go-panel-opd` (URI-encoded OPD name).
- `src/lib/go-access-context.ts` reads those headers inside server components. Missing/invalid reason defaults to `"denied"`.

### Panel layout (`src/app/(panel)/layout.tsx`)

- Reads `auth()`, `readGoAccessContext()`, and calls `fetchMe(token)`.
- `showReports = goAccess.byRole`; `showVerification = goAccess.reason === "jabatan"`.
- If `me?.is_petugas === false`, renders `NotOfficerNotice` (comment notes this is not the security gate).
- OPD name logic: if `/me` failed and proxy supplied one, use that; if `me.scope === "all"`, display `"Semua Perangkat Daerah"`; otherwise `me.opd?.name ?? null`.
- Sidebar gets `pendingCount`, `opdName`, `jabatan`, `showReports`, `showVerification`, `canManageVerifiers`; pending verification count is fetched only when verification is shown and failures are swallowed.
- `AppSidebar` visible nav items:
  - `Dashboard` (`/dashboard`) always.
  - `Laporan Warga` (`/reports`) only when `showReports`.
  - `Verifikasi` (`/verification`) only when `showVerification`.
  - `Kelola Pemeriksa` (`/team`) unless `canManageVerifiers === false` (unknown keeps it visible).

### Report workflow and UI rules

- Report identity is `code` (e.g. `LB-2026-08-...`), not `id`.
- `/reports` defaults to status `dispatched`, page 1, 10 items per page; search uses query param `search` in the page, passed to backend as `q`. Filters/tabs update URL query; selecting a row opens the side detail panel (`ReportViewWrapper`), not a separate `/reports/[code]` route.
- Verification queue `/verification` fetches 20 items per page; links open `/verification/[code]`.
- Report actions in `src/features/reports/api.ts`:
  - `startReport` → `POST /reports/{code}/start` with a public `body` message (`START_MESSAGE`).
  - `submitReport` → `POST /reports/{code}/submit` with `body`, plus verifier fields (`verifier_id`, `verifier_nip` and compatibility aliases). Requires at least one verifier identifier; has a fallback that resolves an ID from `/verifiers?search=<nip>&report=<code>` only when server rejects missing verifier.
  - `addInternalNote` → `POST /reports/{code}/notes` (`body`), internal only.
  - `rerouteReport` → `POST /reports/{code}/reroute` (`opd_id`, `reason`); `fetchOpds` → `GET /opds` (code comment says deprecated endpoint).
  - `approveReport` → `POST /reports/{code}/approve` (`note` optional).
  - `rejectReport` → `POST /reports/{code}/reject` (`reason`).
- Evidence flow:
  - `submitWithEvidence()` uploads evidence first, then calls `submitReport()`; upload failure aborts submission. File preparation is in `src/features/reports/image.ts`: max upload 2 MB (`MAX_UPLOAD_BYTES`), client compresses when over 1.2 MB down to max edge 1600px JPEG quality 0.82.
  - `uploadEvidence()` calls panel route `/api/reports/{code}/evidence` with `FormData` fields `photo`, optional `caption`, and `source: "gallery"`; it does not send the token from the browser.
  - Detail UI enforces `category.requires_evidence` for physical categories before submitting and prevents selecting self as verifier.
- Verifier selection:
  - `ValidatorSearch` calls `fetchVerifiers()` which currently fetches `/opd/members` and filters `is_verifier === true`, with client-side filtering by name/email. It returns reasons `no_match`, `no_verifier_in_opd`, or `not_linked_to_opd`.
  - Detail view allows verify controls when `canVerify` is true from `/me` or when the viewer matches `report.verifier_name` (`isAssignedVerifier`).
  - Team page `/team` uses `features/team/api.ts`: `assignVerifier`/`revokeVerifier` target `POST|DELETE /opd/members/{target}/verifier`, where target may be a user ID or 18-digit NIP according to comments/backend notes. `fetchOpdMembers` gates the page; `fetchOpdEmployees` lists SIMAS employees via `/opd/employees` (separate from the report module's `fetchOpdEmployees`, which calls panel route `/api/opd/employees`). The directory component defines role constants `lapor-opd-kabid` and `lapor-opd-operator`.

### Dashboard workflow

- `fetchDashboard(token, period)` calls `GET /dashboard/summary?period=<period>`.
- Period is `"all"` (default) or `YYYY-MM`; `period.ts` provides parsing, labels, previous-period calculation, and 13-month option list.
- Supplemental client-of-server scans in `features/dashboard/api.ts`:
  - `fetchStatusCount` counts `dispatched`, `in_progress`, `awaiting_verification`; for `"all"` it uses `meta.total`, otherwise scans up to 20 pages of `GET /reports?status=...` and filters `sla.received_at` by `YYYY-MM`.
  - `fetchOverdueVerificationCount` scans `awaiting_verification` for `sla.verification_overdue`.
  - `fetchOverdueRejectedCount` scans `rejected` for `sla.response_overdue || sla.resolution_overdue`.
  - `fetchOwnReportPoints` scans up to 5 pages × 100 of `GET /reports`, keeps valid coordinates for the caller's reports within the selected period, and returns an `opdName` legend label.
- Dashboard page combines `fetchDashboard` with those supplemental calls in parallel; individual map/point and status failures are swallowed so the dashboard still renders when possible. Map uses aggregate `map_points` from summary plus own-OPD `reportPoints` layer; district coordinates come from `/api/regions/districts`.

### Photo handling

- `photo-frame.tsx` rebuilds photo URLs onto `NEXT_PUBLIC_API_BASE_URL` when configured, preserving path/query/signature.
- On HTTPS, `http://` photo URLs that are not localhost are considered mixed content and routed through `/api/photos?url=...`.
- `PhotoFrame` displays an explicit unavailable state when an image fails, distinguishing blocked/mixed content vs unreachable/expired.

---

## 7. Environment variables (names only)

From `.env.example`, `.env.docker.example`, `docker-compose*.yml`, and `src/`:

- Auth.js/Keycloak: `AUTH_SECRET`, `AUTH_KEYCLOAK_ID`, `AUTH_KEYCLOAK_SECRET`, `AUTH_KEYCLOAK_ISSUER`, `AUTH_URL`, `AUTH_TRUST_HOST`
- Backend: `API_BASE_URL`, `NEXT_PUBLIC_API_BASE_URL` (build-time public value used by photo URL client code)
- Access gates: `GO_ALLOWED_ROLES`, `GO_ALLOWED_JABATAN`
- Photo proxy: `PHOTO_PROXY_HOSTS`
- Other references in docs/env templates: `PORT`, `KABID_ROLES` (see discrepancy note below)

Do not commit real `.env` values or secrets. `.env.example`/`.env.docker.example` contain template values only.

---

## 8. Common commands and deployment

```bash
npm install
cp .env.example .env.local    # then fill locally; PowerShell: Copy-Item .env.example .env.local
npm run dev                   # http://localhost:3000
npm run lint                  # eslint
npx tsc --noEmit              # typecheck; AGENTS.md requires clean
npm run build                 # Next.js production build (standalone output)
npm run start                 # run production server locally after build
```

- Local Docker according to `README.md`: `docker compose up --build` (uses `docker-compose.yml`; requires `.env`, see `.env.docker.example`).
- Production: GitHub Actions workflow `.github/workflows/docker-push.yml` runs on pushes to `main` (and manual dispatch): job `verify` runs `npm ci`, `npx tsc --noEmit`, `npm run lint`; job `build` validates `vars.API_BASE_URL`, builds linux/amd64 and pushes to GHCR (`ghcr.io/<repo>:main` and `sha-*`).
- Production compose `docker-compose.prod.yml` pulls the GHCR image, binds only `127.0.0.1:8300:3000`, relies on Cloudflare Tunnel/Cloudflare edge, and passes runtime environment values including `API_BASE_URL`, `AUTH_URL`, `PHOTO_PROXY_HOSTS`, `GO_ALLOWED_ROLES`, `GO_ALLOWED_JABATAN`.
- Full deployment details: `docs/DEPLOY.md`.

Quality checklist from `AGENTS.md` / `docs/PRD.md`:

1. `npm run lint`, `npx tsc --noEmit`, `npm run build` clean.
2. Every data-fetching page handles loading, empty, error (with retry button), and success states.
3. Check dark mode and 1280 px / 1920 px widths.
4. Check as an OPD operator, not only admin.
5. Do not show controls that the server will reject.

---

## 9. Current git status and recent commits

Observed in the workspace:

- Branch: `main`.
- Recent commits:
  - `38e4c07 halaman dashboard` (2026-12-17)
  - `20aed0e halaman dashboard` (2026-12-17)
  - `5712af6 Kelola Pemeriksa` (2026-12-17)
  - `b8abfaa rollback` (2026-12-15)
  - `3f0c693 fix: add reroute, timeline and internal notes to the report side panel` (2026-12-11)
- Working tree has uncommitted changes:
  - Modified: `opencode.json`
  - Untracked: `opencode.json.tui-migration.bak`, `tui.json`

These are tool/config workspace files, not application source; do not include them in unrelated changes unless intended.

---

## 10. Observed discrepancies and items needing review

These were found by comparing docs/comments with the current source tree. Treat the source as authoritative until confirmed:

- `AGENTS.md` and `docs/ARCHITECTURE.md` mention `src/lib/roles.ts` / `canVerifyReports()` being in that file and mention `KABID_ROLES`; `src/lib/roles.ts` does **not** exist in the current tree. `canVerifyReports` is implemented in `src/features/account/api.ts` using `me.permissions` (`aspirations.report.verify`). A search of `src/` found no usage of `KABID_ROLES`; it appears only in env templates/docs/comments. **Needs review** whether `KABID_ROLES` is obsolete or handled outside this repo.
- `AGENTS.md` describes `GO_ALLOWED_JABATAN` as prefix matching generally; `src/lib/go-access.ts` currently does exact list matching for `simas.jabatan`, while `src/lib/jabatan.ts` (used by `/api/opd/employees`) does prefix matching. **Needs review** which behavior is intended for the access gate.
- `docs/ARCHITECTURE.md`/`docs/PLAN.md` describe dashboard aggregation by scanning all report pages; current `src/features/dashboard/api.ts` uses `GET /dashboard/summary` and only scans reports for supplemental status/overdue counts and own-OPD map points. Docs are historical/partially stale.
- `docs/PRD.md` and comments refer to a `/reports/{code}` detail route; current app routes have `/reports` (side-panel detail) and `/verification/[code]`. A panel API route `GET /api/reports/[code]` exists for the drawer.
- `docs/PRD.md` mentions verifier search via `/staff/aspirations/verifiers`; current `fetchVerifiers()` in `src/features/reports/api.ts` actually calls `/opd/members` and filters `is_verifier === true`. `/verifiers` is used only by the `lookupVerifierId` fallback inside `submitReport`.
- Several source comments reference paths under `docs/teknis/...` that are not present in this repo (`docs/` contains only the files listed earlier). **Needs review** / historical references.
- `theme-preview` is excluded from `proxy.ts` matcher; confirm whether that route is intended to be publicly reachable in deployment.
- No automated tests or test command are present; confirm whether tests should be added.
