<div align="center">

[![Klui Design Kit](./assets/banner.png)](https://klui.fr)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logos/klui-white.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/logos/klui-dark.svg" />
  <img alt="Klui" src="assets/logos/klui-dark.svg" width="180" />
</picture>

### Design & Engineering Kit

**Shared design system, brand assets, and engineering invariants for every app in the Klui ecosystem.**

<br />

<img alt="MIT License" src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" />
<img alt="TanStack Start" src="https://img.shields.io/badge/TanStack-Start-blue?style=flat-square" />
<img alt="Tailwind CSS v4" src="https://img.shields.io/badge/Tailwind-v4-38bdf8?style=flat-square" />
<img alt="MCP Native" src="https://img.shields.io/badge/MCP-Native-green?style=flat-square" />

<br />

</div>

---

## For AI Agents: Read Order

If you are an AI agent bootstrapping a new `kluii/*` application, read these files **in this exact order** before writing any code:

1. **Read [`AGENT.md`](./AGENT.md)** — the stack, architecture patterns, security invariants, and MCP rules every Klui app must follow.
2. **Read [`DESIGN.md`](./DESIGN.md)** — the design tokens, logo usage, typography, component styles, and UX rules that define the Klui look and feel.
3. **Copy `assets/tokens.css` + `assets/logos/*`** into the new repo, then open [`assets/html/design-system-showcase.html`](./assets/html/design-system-showcase.html) in a browser to see every component rendered in both Dark and Light modes.

---

## Quick Start

Bootstrap a new Klui app from this kit:

```bash
# Clone the kit into your new app repository
git clone git@github.com:kluii/Design-kit.git /tmp/klui-kit

# Copy the specs
cp /tmp/klui-kit/AGENT.md    path/to/new-app/AGENT.md
cp /tmp/klui-kit/DESIGN.md   path/to/new-app/DESIGN.md

# Copy the assets
mkdir -p path/to/new-app/public/logos
cp /tmp/klui-kit/assets/logos/*         path/to/new-app/public/logos/
cp /tmp/klui-kit/assets/logos/favicon.png path/to/new-app/public/favicon.png
cp /tmp/klui-kit/assets/tokens.css       path/to/new-app/src/styles/app.css
```

Then open `assets/html/design-system-showcase.html` in any browser to inspect the full component library.

---

## File Tree

| Path | Role |
| --- | --- |
| `AGENT.md` | Engineering & agent guide — stack, architecture, security invariants, MCP rules |
| `DESIGN.md` | Design system spec — tokens, logos, typography, components, UX patterns |
| `README.md` | This file — agent-first onboarding and quick start |
| `LICENSE` | MIT License |
| `assets/tokens.css` | Ready-to-paste Tailwind CSS v4 tokens, scrollbars, prose styles, `@custom-variant dark` |
| `assets/logos/klui-white.svg` | Wordmark for **dark mode** (`#FBFBFC` on transparent) |
| `assets/logos/klui-dark.svg` | Wordmark for **light mode** (`#0C0C0C` on transparent) |
| `assets/logos/klui-white.png` | Dark mode wordmark (PNG fallback) |
| `assets/logos/klui-dark.png` | Light mode wordmark (PNG fallback) |
| `assets/logos/favicon.png` | Rounded black square favicon + `apple-touch-icon` |
| `assets/html/design-system-showcase.html` | Interactive Dark/Light preview of every Klui component |
| `assets/html/auth-page-template.html` | Interactive Login / Sign Up reference page |

---

## v1.5 Unified App Shell (Klui Todo + Klui Board)

Starting with **v1.5.0**, every Klui app ships the same unified shell standard, canonically defined by **Klui Todo** and **Klui Board**:

| Shell Element | Spec |
| --- | --- |
| **Top Navbar** | Full-bleed, edge-to-edge, single-row (`h-14`, `px-4`), blurred backdrop. Klui logo + app name left, app-specific toolbar/navigation controls in the center slot, theme toggle + PFP dropdown right. Never stack a second header bar. See `DESIGN.md` §9. |
| **PFP Dropdown** | Display Name + Email header → divider → **Settings & API Keys** (gear icon) → divider → **Sign out** (log-out icon). See `DESIGN.md` §10. |
| **Settings Page** (`/settings`) | 3 stacked cards (`max-w-2xl`): **Profile** (avatar + upload/remove + Winkfold caption + `Server Admin` badge), **Change password** (live strong-password rules via `authClient.changePassword`), **API Keys** (create + one-time secret + MCP snippet + red Revoke). See `DESIGN.md` §11. |
| **Dynamic OG Image** | `1200×630` dark-mode PNG generated at request time via `satori` + `@resvg/resvg-wasm` + bundled Inter TTF. Klui white logo + app name top-left, 78px headline center-left, 72px PFP + 34px name bottom-left. Zero private data. See `DESIGN.md` §12. |

---

## 5 Non-Negotiable Rules

Every Klui application **must** adhere to these five rules. They are not suggestions.

### 1. Monochrome dark default + `@custom-variant dark`

Dark mode is the default (`class="dark"` on `<html>`). No brand accent color on chrome, links, or primary buttons — hierarchy comes from surface elevation, 1px hairline borders, contrast, and typography. Every app **must** include this at the top of `src/styles/app.css`:

```css
@import 'tailwindcss';
@custom-variant dark (&:where(.dark, .dark *));
```

### 2. Red is reserved for critical / destructive actions only

Semantic red appears in exactly two places: **destructive buttons** (Delete, Revoke, Remove, confirm dialogs) and **error/destructive toasts**. Nowhere else. This makes dangerous actions unmistakable.

### 3. Optional 9-color tag pills (monochrome remains the default)

Tags default to monochrome with 4 border patterns (`solid`, `dashed`, `dotted`, `outline`). Users may optionally assign one of 9 low-glare semantic colors (`red`, `orange`, `amber`, `emerald`, `teal`, `sky`, `indigo`, `violet`, `pink`). See `DESIGN.md` §6 for the full palette.

### 4. Better Auth + per-user API keys + `/api/mcp`

Every app uses **Better Auth** for session auth, issues **per-user API keys** (`klui_...`) from Settings, and exposes a **native MCP server** at `/api/mcp` (stateless Streamable HTTP, authenticated via `Authorization: Bearer <api_key>`). Agents act under their owner's exact `user_id` — no ghost agent users.

### 5. Zero-Redis real-time via PG `LISTEN/NOTIFY` + SSE

Real-time updates use **PostgreSQL `LISTEN/NOTIFY`** piped through **Server-Sent Events** — no Redis, no external broker. Payloads are kept compact (< 8,000 UTF-8 bytes) and open SSE streams are revoked immediately when access is removed.

---

## License

[MIT](./LICENSE) © Wyliam
