# Klui Ecosystem — Design System (`DESIGN.md`)

> Single source of truth for visual identity, layout, typography, components, and interaction feel across every application in the **Klui** ecosystem (`board.klui.fr`, `todo.klui.fr`, and future Klui tools).

---

## 1. Design Philosophy

Klui apps are **monochrome-first, desaturated, calm, and tactile**. The interface recedes so the user's work stands out.

- **Dark mode is the default** (`class="dark"` on `<html>`), with a crisp **Light mode** toggle persisted in `localStorage`.
- **No brand accent color** on chrome, links, or primary buttons. Hierarchy comes from surface elevation, 1px hairline borders, contrast, and typography.
- **Semantic color is earned and reserved for two places only:**
  1. **Critical / destructive actions** (Delete, Revoke, Remove, Error toasts) in clear **red** so dangerous actions stand out unmistakably.
  2. **User-chosen tag pills** using a curated, low-glare 9-color palette (optional; monochrome remains the default).
- **Unslop discipline:**
  - Sentence-case labels everywhere (`text-sm font-medium`). Avoid `uppercase tracking-wider` micro-labels.
  - No decorative gradients, no glassmorphism blur soup, no emoji UI icons (use `lucide-react` 16–18px stroke icons).
  - Shadows only on floating layers (popovers, modals, drag overlays, toasts).
  - Targeted transitions (`transition-[border-color,box-shadow]`, `transition-colors`) — never `transition-all`.
  - Strict 4px spacing grid (`gap-1`, `gap-2`, `gap-3`, `gap-4`, `p-3`, `p-4`, `p-6`).

---

## 2. Brand & Logos

The Klui wordmark is a custom geometric typographic logo located in `assets/logos/`:

| Asset | Color | Usage |
| --- | --- | --- |
| `klui-white.svg` / `klui-white.png` | `#FBFBFC` on transparent | **Dark mode** navbar, login, signup |
| `klui-dark.svg` / `klui-dark.png` | `#0C0C0C` on transparent | **Light mode** navbar, login, signup |
| `favicon.png` | White wordmark on rounded black square | Browser favicon & `apple-touch-icon` |

### Theme Switching Rule (Tailwind CSS v4)

Tailwind v4 defaults `dark:` to OS `prefers-color-scheme`. Every Klui app **must** include this line at the top of `src/styles/app.css` so logos and `dark:*` utilities follow the app's `html.dark` toggle:

```css
@import 'tailwindcss';
@custom-variant dark (&:where(.dark, .dark *));
```

Render the wordmark with automatic theme swap + subtle app suffix (`Board`, `Todo`, etc.):

```tsx
<span className="inline-flex items-center gap-2">
  <img src="/logos/klui-white.svg" alt="Klui" className="hidden h-5 w-auto dark:block" />
  <img src="/logos/klui-dark.svg" alt="Klui" className="block h-5 w-auto dark:hidden" />
  <span className="text-sm font-medium text-[var(--color-fg-muted)]">Board</span>
</span>
```

---

## 3. Color Tokens

Copy `assets/tokens.css` directly into `src/styles/app.css`.

| Token | Light Mode | Dark Mode (Default) | Purpose |
| --- | --- | --- | --- |
| `--color-bg` | `#fafafa` | `#09090b` | Page canvas |
| `--color-surface` | `#ffffff` | `#101013` | Cards, columns, top bar, modals |
| `--color-surface-raised` | `#f4f4f5` | `#18181b` | Inputs, raised chips, hover fills |
| `--color-border` | `#e4e4e7` | `#27272a` | 1px hairline borders |
| `--color-border-strong` | `#d4d4d8` | `#3f3f46` | Hover borders, active outlines |
| `--color-fg` | `#18181b` | `#fafafa` | Primary text & primary inverted buttons |
| `--color-fg-muted` | `#71717a` | `#a1a1aa` | Secondary labels, descriptions, metadata |
| `--color-muted` | `#a1a1aa` | `#71717a` | Placeholders, disabled text, subtle hints |
| `--color-overlay` | `rgb(0 0 0 / 0.04)` | `rgb(255 255 255 / 0.06)` | Subtle hover wash |
| `--color-ring` | `#d4d4d8` | `#3f3f46` | Focus outlines |

---

## 4. Typography

- **UI Font:** `ui-sans-serif, system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif` (zero external font latency, crisp native rendering).
- **Monospace:** `ui-monospace, 'SF Mono', 'Cascadia Code', monospace` (API keys, code blocks, `MCP` badges, keyboard hints).
- **Scale:**
  - Page / Board title: `text-lg font-semibold text-[var(--color-fg)]`
  - Section / Column heading: `text-sm font-semibold text-[var(--color-fg)]`
  - Card title / Primary label: `text-sm font-medium text-[var(--color-fg)]`
  - Body / Description: `text-sm text-[var(--color-fg-muted)] leading-relaxed`
  - Metadata / Timestamps / Badges: `text-xs text-[var(--color-fg-muted)]`

---

## 5. Buttons & Controls

Keep all toolbar controls in a header at a uniform height (`h-9` = 36px, `rounded-lg`, `text-sm font-medium`).

| Variant | Classes | Usage |
| --- | --- | --- |
| **Primary** | `bg-[var(--color-fg)] text-[var(--color-bg)] hover:opacity-90` | Create, Save, Sign In, Sign Up |
| **Secondary / Toolbar** | `border border-[var(--color-border)] bg-[var(--color-surface)] text-[var(--color-fg)] hover:border-[var(--color-border-strong)] hover:bg-[var(--color-surface-raised)]` | Filter, Activity, Settings, Import JSON |
| **Ghost** | `text-[var(--color-fg-muted)] hover:bg-[var(--color-overlay)] hover:text-[var(--color-fg)]` | Cancel, Close, inline quick actions |
| **Destructive (Secondary)** | `border border-red-500/40 text-red-600 dark:text-red-400 hover:bg-red-600 hover:text-white hover:border-red-600` | Delete Card, Revoke Key, Remove Member |
| **Destructive (Confirm)** | `bg-red-600 text-white border border-red-600 hover:bg-red-700 dark:hover:bg-red-500` | Confirm Delete in `ConfirmDialog` |

---

## 6. Tag Pills (Monochrome + Optional 9-Color Palette)

Tags default to monochrome with 4 border patterns (`solid`, `dashed`, `dotted`, `outline`). Users may optionally assign one of 9 low-glare semantic colors:

| Preset | Dark Mode Pill | Light Mode Pill |
| --- | --- | --- |
| `null` (Monochrome) | `bg-[var(--color-surface-raised)] border-[var(--color-border-strong)] text-[var(--color-fg)]` | Same tokens |
| `red` | `bg-red-500/15 border-red-500/35 text-red-300` | `bg-red-50 border-red-200 text-red-700` |
| `orange` | `bg-orange-500/15 border-orange-500/35 text-orange-300` | `bg-orange-50 border-orange-200 text-orange-700` |
| `amber` | `bg-amber-500/15 border-amber-500/35 text-amber-300` | `bg-amber-50 border-amber-200 text-amber-800` |
| `emerald` | `bg-emerald-500/15 border-emerald-500/35 text-emerald-300` | `bg-emerald-50 border-emerald-200 text-emerald-700` |
| `teal` | `bg-teal-500/15 border-teal-500/35 text-teal-300` | `bg-teal-50 border-teal-200 text-teal-700` |
| `sky` | `bg-sky-500/15 border-sky-500/35 text-sky-300` | `bg-sky-50 border-sky-200 text-sky-700` |
| `indigo` | `bg-indigo-500/15 border-indigo-500/35 text-indigo-300` | `bg-indigo-50 border-indigo-200 text-indigo-700` |
| `violet` | `bg-violet-500/15 border-violet-500/35 text-violet-300` | `bg-violet-50 border-violet-200 text-violet-700` |
| `pink` | `bg-pink-500/15 border-pink-500/35 text-pink-300` | `bg-pink-50 border-pink-200 text-pink-700` |

---

## 7. Avatars (Winkfold + Custom PFP Override)

- **Default generated avatar:** `https://winkfold.akoder.xyz/api/avatar?name=<userId>&pack=<WINKFOLD_STYLE>` (default pack: `stamps`; valid packs: `all`, `doodles`, `blocks`, `profiles`, `bloom`, `stamps`, `pixels`, `blots`). Styled in monochrome (`grayscale`).
- **No editable `avatarSeed`:** Users do not edit their Winkfold seed manually.
- **Custom PFP upload:** Users may upload a custom photo (PNG/JPEG/WebP, client-resized to 256×256 square, server-validated by magic bytes, max 512 KB, stored in `user.image`) that overrides the Winkfold avatar without grayscale filtering, with a red **Remove photo** button to revert.
- **Fallback:** Clean monochrome initials circle if the image fails to load, resetting its error state whenever `image` or `userId` changes.

---

## 8. Feedback, Layout & Interaction Patterns

- **Toasts:** Bottom-right stack (max 4 visible, 3.5s auto-dismiss, slide-in animation). Monochrome (`surface-raised` + check icon) for normal actions (`Card renamed`, `Settings saved`); **red** border/tint/icon for destructive actions and errors (`Board deleted`, `API key revoked`).
- **Scrollbars:** Always 6px ultra-discreet translucent pills (`rgb(255 255 255 / 0.12)` in dark, `rgb(0 0 0 / 0.12)` in light, transparent track). Horizontal canvas scrollbars must be pinned to the bottom edge of the viewport (`h-screen flex flex-col overflow-hidden` + `flex-1 min-h-0 overflow-x-auto`).
- **Tactile Drag & Pan:**
  - `@dnd-kit` with `PointerSensor` (`distance: 6`), `SafeKeyboardSensor` (ignores inputs/textareas), `DragOverlay` (`scale-[1.02] rotate-[1.5deg]`, `dropAnimation={null}`), dashed ghost slot, and **synchronous** optimistic cache commit before `cancelQueries` so cards never snap back.
  - Trello-style click-and-drag horizontal panning on empty canvas (`cursor-grab` -> `cursor-grabbing`), with `data-no-pan="true"` on interactive cards/columns.
- **Collapsible Activity Sidebar:** Right-hand drawer (`w-80`/`w-96`, collapsed by default), roadmap/changelog vertical timeline grouped by day (`Today`, `Yesterday`, date), monochrome dots (red dots for deletions), actor avatar, and monospace `MCP` badge for agent actions.
- **Keyboard Accessibility:** Global `:focus-visible` ring, `Cmd/Ctrl+K` quick search, `Escape` closes top-most modal/popover or cancels drag (`onDragCancel`).

---

## 9. Standard Top Navbar & User Menu

Every Klui app ships the **same full-bleed, edge-to-edge, single-row top navbar** with a standard User Menu dropdown. Never omit it, never replace it with an ad-hoc icon rail, and never stack a second heavy header bar below it — app-specific controls belong in the Navbar's center slot.

### Layout diagram

```
┌────────────────────────────────────────────────────────────────────────────┐
│ [Klui Logo] Note  [↗ Klui App]       [ Search...  ⌘K ]         [☾] [👤 ⌄] │  ← h-14 (56px), sticky, blurred
├────────────────────────────────────────────────────────────────────────────┤  ← 1px hairline border-b
│                                                                            │
│                             App content                                    │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
   ◄── Left zone ──►          ◄─ Center zone (opt) ─►          ◄ Right zone ►
```

### Layout contract

| Zone | Content | Classes |
| --- | --- | --- |
| **Bar** | Sticky, full-bleed, blurred backdrop, hairline bottom border | `sticky top-0 z-40 shrink-0 border-b border-[var(--color-border)] bg-[var(--color-bg)]/80 backdrop-blur-md` |
| **Row** | Single flex row, `h-14` (56px), horizontal padding only | `flex h-14 items-center justify-between gap-4 px-4 sm:px-6` |
| **Left** | Klui logo + app suffix + optional `Klui App` link | `flex items-center gap-3 min-w-0 shrink-0` |
| **Center** | App-specific slot injected via `children` (optional) | `flex items-center justify-center flex-1 min-w-0` |
| **Right** | Theme toggle + User Menu dropdown | `flex items-center gap-2 shrink-0` |

**Tokens:** the bar uses `--color-bg` at 80% opacity with `backdrop-blur-md` and a `1px` `--color-border` bottom hairline — no shadow. Interactive elements rest at `--color-fg-muted`, hover to `--color-fg` with a `--color-surface-raised` fill. Dark/light values come from the standard token table (§3).

### Left zone — brand

- **Logo:** `KluiLogo` at `height={22}` — the geometric wordmark swaps automatically between `klui-white.svg` (dark) and `klui-dark.svg` (light) via the `@custom-variant dark` rule (§2).
- **App suffix:** `text-sm font-medium text-[var(--color-fg-muted)] select-none` — e.g. `Board`, `Todo`, `Note`. Reads as `Klui Board`, `Klui Todo`, etc.
- **Optional `Klui App` link:** when `KLUI_APP_URL` is configured (exposed as `kluiAppUrl` via `GET /api/config`), render a subtle external-link chip next to the logo: `ExternalLink` icon (13px) + `Klui App` label, `flex items-center gap-1 rounded-lg px-2 py-1 text-xs font-medium text-[var(--color-fg-muted)] hover:bg-[var(--color-surface-raised)] hover:text-[var(--color-fg)] transition-colors`, with `target="_blank" rel="noopener noreferrer"`. Omit entirely when `kluiAppUrl` is null.

### Center zone — app-specific slot (optional)

Injected via React `children` so each app (and each breakpoint) places its own controls between the brand and the right zone. Common patterns:

- **Search trigger** (e.g. Klui Note): a `flex h-9 w-full max-w-sm items-center gap-2 rounded-lg border border-[var(--color-border)] bg-[var(--color-surface)] px-3 text-sm text-[var(--color-muted)]` button with `Search` icon (14px), `Search...` placeholder, and a `⌘K` kbd hint — opens the global `Cmd/Ctrl+K` palette.
- **View switcher / week navigation** (e.g. Klui Todo): prev/next arrows + date label.
- **Board controls** (e.g. Klui Board): filter chips, activity toggle.

If the center slot is empty, omit the wrapper entirely — the row's `justify-between` pins the left and right zones to the edges.

### Right zone — theme toggle + User Menu

**Theme toggle:** ghost icon button — `rounded-lg p-2 text-[var(--color-fg-muted)] hover:text-[var(--color-fg)] hover:bg-[var(--color-surface-raised)] transition-colors`, `Sun`/`Moon` from `lucide-react` at 18px, with an `aria-label` describing the switch direction.

**User Menu dropdown:**

```
┌─────────────────────────────┐
│  Display Name          (sm) │  ← header: name + email
│  user@email.com        (xs) │
├─────────────────────────────┤  ← divider (border-b)
│  ⚙  Settings                │  ← /settings
│  🗝  API Keys & MCP          │  ← /api-keys
├─────────────────────────────┤  ← divider (my-1 border-t)
│  ⎋  Sign out                │  ← SSO-aware, clears session
└─────────────────────────────┘
```

- **Trigger:** `Avatar` (28px) + `ChevronDown` (14px, rotates 180° when open), wrapped in `flex items-center gap-2 rounded-lg p-1.5 hover:bg-[var(--color-surface-raised)] transition-colors`, with `aria-expanded` + `aria-haspopup="menu"`.
- **Panel:** `absolute right-0 top-full mt-1 w-52 rounded-xl border border-[var(--color-border-strong)] bg-[var(--color-surface)] py-1.5 shadow-xl`, `role="menu"`.
- **Header block:** `border-b border-[var(--color-border)] px-4 py-2.5 mb-1` — display name (`text-sm font-medium text-[var(--color-fg)] truncate`) + email (`text-xs text-[var(--color-muted)] truncate`).
- **Menu items:** each row uses the shared class `flex items-center gap-2.5 px-4 py-2 text-sm text-[var(--color-fg-muted)] hover:bg-[var(--color-surface-raised)] hover:text-[var(--color-fg)] transition-colors` with a 15px `lucide-react` icon:

  | Item | Icon | Route | Notes |
  | --- | --- | --- | --- |
  | **Settings** | `Settings` | `/settings` | Profile, password, preferences |
  | **API Keys & MCP** | `Key` | `/api-keys` | Create/revoke `klui_...` keys, MCP config snippet |
  | **Sign out** | `LogOut` | — | SSO-aware (see below) |

- **Sign out (SSO-aware):** call `authClient.signOut()` then `queryClient.clear()` so the next user never sees cached data. When Klui Auth SSO is enabled (`config.kluiAuthEnabled && config.kluiAuthIssuer`), redirect the browser to `buildEndSessionUrl(issuer, window.location.origin + '/login')` to also terminate the SSO session at the identity provider; otherwise `navigate({ to: '/login' })`.
- **Close behavior:** outside-click via `mousedown` listener on a `ref`, `Escape` closes, selecting an item closes.

> **Rule — no sidebar duplication:** the User Menu is strictly for **account, settings, API keys, and auth actions**. Never duplicate sidebar navigation items (Trash, Drive, Projects, folder trees, etc.) inside the User Menu dropdown. Sidebar navigation lives in the sidebar; the User Menu lives in the navbar.

### Reference markup

```tsx
// components/Navbar.tsx — standard Klui top navbar + user menu.
// Matches the Klui Note / Klui Board / Klui Todo implementations.

const menuItemCls =
  'flex items-center gap-2.5 px-4 py-2 text-sm text-[var(--color-fg-muted)] hover:bg-[var(--color-surface-raised)] hover:text-[var(--color-fg)] transition-colors'

<header className="sticky top-0 z-40 shrink-0 border-b border-[var(--color-border)] bg-[var(--color-bg)]/80 backdrop-blur-md">
  <div className="flex h-14 items-center justify-between gap-4 px-4 sm:px-6">

    {/* Left: logo + app suffix + optional Klui App link */}
    <div className="flex items-center gap-3 min-w-0 shrink-0">
      <Link to="/" className="flex items-center gap-2 hover:opacity-80 transition-opacity shrink-0">
        <KluiLogo height={22} showSuffix />
      </Link>
      {config?.kluiAppUrl && (
        <a
          href={config.kluiAppUrl}
          target="_blank"
          rel="noopener noreferrer"
          className="flex items-center gap-1 rounded-lg px-2 py-1 text-xs font-medium text-[var(--color-fg-muted)] hover:bg-[var(--color-surface-raised)] hover:text-[var(--color-fg)] transition-colors"
          title="Back to Klui App"
        >
          <ExternalLink size={13} />
          Klui App
        </a>
      )}
    </div>

    {/* Center: app-specific slot (optional) */}
    {children && (
      <div className="flex items-center justify-center flex-1 min-w-0">{children}</div>
    )}

    {/* Right: theme toggle + user menu */}
    <div className="flex items-center gap-2 shrink-0">
      <button
        type="button"
        onClick={toggleTheme}
        className="rounded-lg p-2 text-[var(--color-fg-muted)] hover:text-[var(--color-fg)] hover:bg-[var(--color-surface-raised)] transition-colors"
        aria-label={`Switch to ${theme === 'dark' ? 'light' : 'dark'} mode`}
      >
        {theme === 'dark' ? <Sun size={18} /> : <Moon size={18} />}
      </button>

      {user && (
        <div className="relative" ref={dropdownRef}>
          <button
            type="button"
            onClick={() => setDropdownOpen((o) => !o)}
            className="flex items-center gap-2 rounded-lg p-1.5 hover:bg-[var(--color-surface-raised)] transition-colors"
            aria-expanded={dropdownOpen}
            aria-haspopup="menu"
          >
            <Avatar userId={user.id} name={user.name} email={user.email} image={user.image} size={28} />
            <ChevronDown
              size={14}
              className={`text-[var(--color-muted)] transition-transform ${dropdownOpen ? 'rotate-180' : ''}`}
            />
          </button>

          {dropdownOpen && (
            <div
              role="menu"
              className="absolute right-0 top-full mt-1 w-52 rounded-xl border border-[var(--color-border-strong)] bg-[var(--color-surface)] py-1.5 shadow-xl"
            >
              <div className="border-b border-[var(--color-border)] px-4 py-2.5 mb-1">
                <p className="text-sm font-medium text-[var(--color-fg)] truncate">{user.name}</p>
                <p className="text-xs text-[var(--color-muted)] truncate">{user.email}</p>
              </div>
              <Link to="/settings" onClick={close} role="menuitem" className={menuItemCls}>
                <Settings size={15} />
                Settings
              </Link>
              <Link to="/api-keys" onClick={close} role="menuitem" className={menuItemCls}>
                <Key size={15} />
                API Keys & MCP
              </Link>
              <div className="my-1 border-t border-[var(--color-border)]" />
              <button type="button" onClick={handleSignOut} role="menuitem" className={`w-full ${menuItemCls}`}>
                <LogOut size={15} />
                Sign out
              </button>
            </div>
          )}
        </div>
      )}
    </div>
  </div>
</header>
```

**Rules:**
- **Full-bleed:** the bar spans the entire viewport width — no `max-w-*` container inside the header.
- **Single row:** all controls live in one `h-14` row. If a control does not fit, move it into the center slot or a popover — never wrap to a second bar.
- **Center slot is injected** via React `children` so desktop and mobile layouts place different content between brand and controls.

---

## 10. Canonical Settings Page (`/settings`)

Every Klui app exposes a `/settings` route with **3 stacked cards** in a `max-w-2xl` (or `max-w-3xl`) centered column, `space-y-10` between sections, each card `rounded-xl border border-[var(--color-border)] bg-[var(--color-surface)] p-6`:

### Card 1 — Profile
- **Left column:** Avatar (80px) with hover camera-overlay upload trigger, **Upload photo** button (`Upload` icon, secondary style), red **Remove photo** button (only when custom image exists), and a caption below: `Winkfold: <style>` or `Custom photo` (`text-xs text-[var(--color-muted)]`).
- **Right column:** Display Name (`text-sm font-medium`), Email (`text-sm text-[var(--color-fg-muted)]`), and role badge — `Server Admin` or `User` (`text-xs text-[var(--color-muted)]`).
- **Upload contract:** client-resize to 256×256 square cover-crop via canvas → WebP (quality 0.85, PNG fallback) → `POST /api/me/avatar`. Accept `image/png,image/jpeg,image/webp`.

### Card 2 — Change password
- `Current password` input (`autoComplete="current-password"`).
- `New password` input (`autoComplete="new-password"`) with **live strong-password rules checklist** below it — each rule shows a circular check indicator that fills when passed (min 10 chars, 1 uppercase, 1 lowercase, 1 digit, 1 symbol).
- `Change password` primary button, disabled until all rules pass and current password is non-empty.
- Calls `authClient.changePassword({ currentPassword, newPassword, revokeOtherSessions: true })`.

### Card 3 — API Keys
- Header row: title + description ("Keys for MCP clients and automation agents.") on the left, `Key` icon (20px, muted) on the right.
- **Create row:** text input for key name + `+ Create` primary button (Enter key also submits).
- **One-time secret reveal:** after creation, show the `klui_...` key in a monospace block with a **Copy** button and a warning ("Copy this key now. It will not be shown again."), plus a ready-to-paste **MCP config snippet** (`mcpServers` JSON with `url` + `Authorization: Bearer <key>` headers).
- **Key list:** each row shows name, truncated key prefix (`klui_abc…`), created/last-used dates, and a red **Revoke** trash button (with `ConfirmDialog`).
- **Empty state:** "No API keys yet. Create one above to connect an agent."

---

## 11. Dynamic OG Image (`1200×630` Dark-Mode PNG)

Every Klui app generates its social share card **dynamically at request time** — no static PNG committed to the repo.

**Visual spec (always dark-mode, always monochrome):**

| Element | Position | Style |
| --- | --- | --- |
| Klui white logo + app name | Top-left | `klui-white.svg` at ~28px height + app suffix in `#a1a1aa` |
| Headline | Center-left | 78px, weight 700, white (`#fafafa`), max 2 lines |
| PFP + Display Name | Bottom-left | 72px round avatar + 34px display name in `#a1a1aa` |
| Background | Full bleed | `#09090b` (dark-mode `--color-bg`) |

**Rules:**
- **Zero private data:** the OG image must never leak emails, API keys, task titles, board names, or any user content. Only the app brand, a generic headline, and the user's public display name + avatar.
- **Stack:** `satori` (HTML→SVG) + `@resvg/resvg-wasm` (SVG→PNG) + bundled **Inter TTF** (no external font fetch at runtime).
- **Route:** served from an API route (e.g. `/api/og`) with `Content-Type: image/png` and aggressive `Cache-Control`.
- **Size:** exactly `1200×630` (the Open Graph standard).
