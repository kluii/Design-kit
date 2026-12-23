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
