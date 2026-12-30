# Klui Ecosystem — Engineering & Agent Guide (`AGENT.md`)

> Drop this file into any new **Klui** application repository (`kluii/<app>`) so every AI agent and contributor builds on the exact same stack, architecture, security invariants, and conventions as **Klui Board**.

---

## 1. Standard Klui Stack

Every Klui application shares the same lean, self-hosted, zero-SaaS TypeScript stack:

| Layer | Library / Tool | Notes |
| --- | --- | --- |
| **Framework** | **TanStack Start** (`@tanstack/react-start`) + **React 19** | Full-stack SSR + file-based API routes |
| **Routing** | **TanStack Router** (`@tanstack/react-router`) | Human-readable slug URLs (`/items/<owner>/<slug>`) + UUID redirect fallback |
| **Client State** | **TanStack Query** (`@tanstack/react-query`) | Optimistic updates, SSE invalidation, `queryClient.clear()` on sign-out |
| **Styling** | **Tailwind CSS v4** (`@tailwindcss/vite`) + `lucide-react` | Monochrome tokens (`DESIGN.md`), `@custom-variant dark (&:where(.dark, .dark *))` |
| **Database** | **PostgreSQL 17** + **Drizzle ORM** (`drizzle-orm`, `postgres`, `drizzle-kit`) | Auto-migrated at container boot via `scripts/migrate.mjs` |
| **Auth & API Keys** | **Better Auth** (`better-auth`, `@better-auth/api-key`) | Standalone per-app auth, strong password middleware, first-user Server Admin, per-user API keys |
| **Native MCP Server** | **`@modelcontextprotocol/sdk`** (`WebStandardStreamableHTTPServerTransport`) | Stateless Streamable HTTP at `/api/mcp`, authenticated via `Authorization: Bearer <api_key>` |
| **Real-Time** | **PostgreSQL `LISTEN/NOTIFY` + SSE** | Zero Redis required; compact payloads (< 8,000 UTF-8 bytes via `Buffer.byteLength`) |
| **Validation** | **Zod v4** (`zod`) | Strict input validation on every REST route, MCP tool, and JSON import |
| **Drag & Drop** | **`@dnd-kit/core` + `@dnd-kit/sortable` + `@dnd-kit/utilities`** | When ordering/Kanban is needed; see DnD invariants below |
| **Markdown** | **`react-markdown`** | Safe by default (no `rehype-raw`, no `dangerouslySetInnerHTML`) |
| **Testing** | **Vitest** (`vitest`) | Unit + service + validation + helper tests |
| **Deployment** | **Multi-stage Docker (`node:22-alpine`) + `docker-compose.yml`** | Single app container + `postgres:17-alpine`, deployed behind **Pangolin** |

---

## 2. Core Architecture Patterns

### Unified Human & Agent Identity (No Ghost Agent Users)
- Every human user can create/revoke named API keys (`klui_...`) from **Settings** (session-cookie auth **only** — Bearer keys must receive HTTP 403 on `/api/keys` so an agent cannot mint or revoke keys).
- `resolveRequestUser(request)` resolves either a Better Auth session cookie **or** a case-insensitive `Authorization: Bearer <key>` header directly to the owning `user_id`.
- If a `Bearer` header is present and invalid, **reject immediately (return `null` / 401)** — never fall back to a browser session cookie.
- Agents act under their owner's exact `user_id` and inherit their exact resource permissions (`owner` / `member` / `viewer`). Pass `viaMcp: true` from MCP tool handlers to activity logs so agent actions display a subtle `MCP` badge.

### Authentication & Security Invariants
- **First user becomes Server Admin:** Wrap `POST /api/auth/sign-up/email` (normalizing trailing slashes: `pathname.replace(/\/+$/, '').endsWith('/sign-up/email')`) in a `try/finally` `withSignupLock(() => auth.handler(request))` (in-process async mutex + PostgreSQL `pg_advisory_lock`) so concurrent signups on an empty DB can never promote two admins or bypass `ALLOW_SIGNUP=false`.
- **Strong password policy:** Enforce min 10 chars, 1 uppercase, 1 lowercase, 1 digit, 1 symbol in Better Auth's `hooks.before` middleware (`createAuthMiddleware`) for `/sign-up/email`, `/change-password`, and `/reset-password` (never in `databaseHooks.user.create.before`, which does not receive `password`). Share the pure `validatePassword()` helper with the UI for a live checklist.
- **`ALLOW_SIGNUP` env var:** Defaults to `true`. When `false` and at least 1 user exists, reject signups with HTTP 403. Expose `GET /api/config` (`{ allowSignup, winkfoldStyle, hasUsers }`, returning `allowSignup: true` when `!hasUsers` so the first admin can always bootstrap).
- **Fail-closed secret in production:** Throw at startup when `NODE_ENV === 'production'` and `BETTER_AUTH_SECRET` is missing, < 32 chars, or matches a placeholder.
- **Custom PFP validation:** Validate `data:image/{png,jpeg,webp};base64,...` by MIME allowlist, decoded byte size <= 512 KB, and actual **magic bytes** (PNG/JPEG/WebP) in BOTH `POST /api/me/avatar` AND Better Auth's `databaseHooks.user.create.before` / `user.update.before` so `/api/auth/update-user` cannot bypass validation.
- **Password manager autofill:** Every auth form must use `<form method="post">` with explicit `id`, `name`, `type`, and `autoComplete` (`name`, `email` / `username`, `new-password` / `current-password`).

### Production Node Server (`scripts/serve.mjs`) & Docker
TanStack Start emits a fetch handler (`dist/server/server.js`), not a standalone HTTP listener. Always ship:
- `scripts/serve.mjs` + `scripts/lib/request-signal.mjs` + `scripts/lib/fetch-response.mjs`:
  - Serves `dist/client/` static assets with path-traversal protection and stream error handling (`res.destroy()` if headers already sent).
  - Honors `X-Forwarded-Proto` behind Pangolin / TLS reverse proxies.
  - Preserves multiple `Set-Cookie` headers via `response.headers.getSetCookie()` **before** `writeHead()`.
  - Only aborts `request.signal` on premature client disconnect (never on normal `IncomingMessage` `'close'`), and always calls `reader.cancel()` in `finally`.
- `Dockerfile`: **Must** copy `dist/`, `scripts/migrate.mjs`, `scripts/serve.mjs`, **`scripts/lib/`**, `drizzle/`, and `package.json` into the runner stage.
- `scripts/migrate.mjs`: Runs idempotent SQL migrations from `drizzle/` on boot using SHA-256 content hashes. Always keep `drizzle/meta/_journal.json` in sync when adding new `.sql` files.

### Native MCP Server (`/api/mcp`)
- Use stateless `WebStandardStreamableHTTPServerTransport`.
- **Never** close the MCP server/transport inside a synchronous `finally` block before the response stream drains — defer `server.close()` until the response body stream finishes or `request.signal` aborts.
- Wrap every `registerTool` callback in `safeToolHandler` so `ServiceError` messages surface cleanly while unexpected DB/internal errors are logged server-side and masked as `'Internal server error'`.

### Real-Time SSE (`LISTEN/NOTIFY`)
- Use a separate `cleanedUp` flag (never reuse `closed`), define `cancel()` on `ReadableStream`, and check `request.signal.aborted` both before and after `await subscribe...`.
- Compact `NOTIFY` payloads when `Buffer.byteLength(payload, 'utf8') > 6000` so multi-byte UTF-8 never exceeds PostgreSQL's 8,000-byte limit.
- Revoke open SSE streams immediately when a user is removed from a resource or the resource is deleted.

### Tactile Drag-and-Drop Invariants (when using `@dnd-kit`)
- Capture the dragged item's original container ID in a ref/state at `onDragStart` (never read mutated preview data in `onDragEnd`).
- In TanStack Query `onMutate`: start `const cancelPromise = queryClient.cancelQueries(...)`, apply `queryClient.setQueryData(...)` **synchronously**, then `await cancelPromise` and re-assert.
- Always wire `onDragCancel` to reset drag state on `Escape` / `pointercancel`.
- Use a `SafeKeyboardSensor` that ignores `INPUT`, `TEXTAREA`, `SELECT`, and `contentEditable` targets.
- Use ASCII rank comparison (`a < b ? -1 : a > b ? 1 : 0`), never `localeCompare`, and validate caller-supplied lexoranks against `/^[0-9a-z]*[1-9a-z]$/`.

### Unified App Shell (v1.5 — Navbar, Settings, PFP Dropdown, OG Image)
Every Klui app ships these four shell conventions out of the box. See `DESIGN.md` §9–11 for full visual specs.

- **Standard Top Navbar & User Menu (full-bleed single-row):** One `sticky top-0 z-40 border-b bg-[var(--color-bg)]/80 backdrop-blur-md` bar, `h-14`, `px-4 sm:px-6`. Left: Klui logo + app suffix + optional `Klui App` link (when `KLUI_APP_URL` is set). Center: app-specific controls injected via React `children` (never a second header bar). Right: theme toggle + User Menu dropdown. The center slot accepts different content for desktop vs mobile.
- **User Menu dropdown:** Avatar + chevron trigger → panel with Display Name + Email header, divider, `Settings` (gear icon, `/settings`), `API Keys & MCP` (key icon, `/api-keys`), divider, `Sign out` (log-out icon, SSO-aware). Sign-out must call `queryClient.clear()` after `authClient.signOut()`. **Never duplicate sidebar navigation items (Trash, Drive, Projects, etc.) inside the User Menu** — it is strictly for account, settings, API keys, and auth actions.
- **Canonical Settings Page (`/settings`):** Three stacked cards in a `max-w-2xl` column — **Profile** (avatar upload/remove + display name + email + `Server Admin` badge), **Change password** (current + new password with live strength checklist), **API Keys** (create input + one-time secret reveal + MCP config snippet + red Revoke).
- **Change password convention:** Call `authClient.changePassword({ currentPassword, newPassword, revokeOtherSessions: true })` from Better Auth's client. Share the pure `validatePassword()` helper between the server middleware (`hooks.before` on `/change-password`) and the UI live checklist so rules never drift. Use `<form method="post">` with explicit `id`, `name`, `type`, `autoComplete="current-password"` / `autoComplete="new-password"`.
- **Dynamic OG Image:** Generate the `1200×630` social card at request time from an API route (e.g. `/api/og`) using **`satori`** (HTML→SVG) + **`@resvg/resvg-wasm`** (SVG→PNG) + a **bundled Inter TTF** (zero runtime font fetches). Always dark-mode (`#09090b` background), Klui white logo + app name top-left, 78px white headline center-left, 72px PFP + 34px display name bottom-left. **Zero private data** — never render emails, API keys, or user content into the OG image.

### Mandatory Shell Checklist — Top Navbar & User Menu

Every agent scaffolding a new Klui app **must** implement the standard Top Navbar & User Menu (full spec: `DESIGN.md` §9). This is not optional. Before considering any app shell done, verify each item:

- [ ] **Navbar exists** as a single `sticky top-0 z-40` full-bleed bar (`h-14`, `border-b`, `bg-[var(--color-bg)]/80 backdrop-blur-md`) — never omitted, never replaced by an ad-hoc icon rail or sidebar-only navigation.
- [ ] **Left zone:** `KluiLogo` (`height={22}`) + app name suffix (e.g. `Board`, `Todo`). Optional `Klui App` external link when `KLUI_APP_URL` is configured.
- [ ] **Center zone:** app-specific controls injected via React `children` (e.g. search trigger, view switcher) — never a second header bar stacked below the navbar.
- [ ] **Right zone:** theme toggle (`Sun`/`Moon` ghost icon button) + User Menu dropdown.
- [ ] **User Menu trigger:** `Avatar` (28px) + `ChevronDown` (14px, rotates when open).
- [ ] **User Menu panel:** Display Name + Email header, divider, **Settings** (`/settings`), **API Keys & MCP** (`/api-keys`), divider, **Sign out** (SSO-aware: `queryClient.clear()` + `buildEndSessionUrl` redirect when Klui Auth SSO is enabled).
- [ ] **No sidebar duplication:** the User Menu contains only account/settings/API-keys/auth actions — never Trash, Drive, Projects, or other sidebar navigation items.
- [ ] **Sign-out side effect:** `queryClient.clear()` is called after `authClient.signOut()` so the next user never sees cached data.

---

## 3. Repository & Git Conventions

- **Branches:** `main` (production, merge only with explicit approval) and `dev` (integration). Work on `feat/<name>`, `fix/<name>`, or `docs/<name>` branched from `dev`.
- **Commits:** Small, logical conventional commits (`feat:`, `fix:`, `doc:`, `refactor:`, `test:`). Never bundle mega-commits.
- **Authorship:** Configure `git config user.name "Wyliam" && git config user.email "82271052+WyliGr@users.noreply.github.com"`. Zero `Co-authored-by:` trailers or AI attribution.
- **Verification gate before pushing:** `npm run typecheck`, `npm test`, and `npm run build` must all pass cleanly. Verify live served HTML, API routes, and static assets on `0.0.0.0`.
- **UI copy language:** English (open-source standard). Documentation ships in both `README.md` (English) and `LISEZMOI.md` (French), cross-linked at the top.
