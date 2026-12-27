# Credits

The Klui Design Kit stands on the shoulders of these open-source projects, design systems, and tools.

---

## Core Stack

Every Klui app is built on this lean, self-hosted, zero-SaaS TypeScript stack:

| Tool | Description | Link |
| --- | --- | --- |
| **TanStack Start** | Full-stack React framework with SSR and file-based API routes | [tanstack.com/start](https://tanstack.com/start) |
| **TanStack Router** | Type-safe router with human-readable slug URLs | [tanstack.com/router](https://tanstack.com/router) |
| **TanStack Query** | Async state management with optimistic updates | [tanstack.com/query](https://tanstack.com/query) |
| **React 19** | UI library | [react.dev](https://react.dev) |
| **Tailwind CSS v4** | Utility-first CSS framework with CSS-first config | [tailwindcss.com](https://tailwindcss.com) |
| **PostgreSQL 17** | Relational database with `LISTEN/NOTIFY` for real-time | [postgresql.org](https://www.postgresql.org) |
| **Drizzle ORM** | TypeScript-first ORM with SQL-like syntax | [orm.drizzle.team](https://orm.drizzle.team) |
| **Better Auth** | Authentication with per-user API keys | [better-auth.com](https://www.better-auth.com) |
| **Model Context Protocol SDK** | Native MCP server at `/api/mcp` | [modelcontextprotocol.io](https://modelcontextprotocol.io) |
| **Zod v4** | Schema validation for every route and tool | [zod.dev](https://zod.dev) |
| **dnd-kit** | Tactile drag-and-drop toolkit | [dndkit.com](https://dndkit.com) |
| **react-markdown** | Safe Markdown rendering (no `dangerouslySetInnerHTML`) | [github.com/remarkjs/react-markdown](https://github.com/remarkjs/react-markdown) |
| **Vitest** | Unit and integration testing | [vitest.dev](https://vitest.dev) |
| **Docker** | Multi-stage builds on `node:22-alpine` | [docker.com](https://www.docker.com) |
| **Pangolin** | Self-hosted reverse proxy with TLS | [pangolin.net](https://pangolin.net) |

---

## OG Image Generation

| Tool | Description | Link |
| --- | --- | --- |
| **satori** | HTML/CSS to SVG conversion | [github.com/vercel/satori](https://github.com/vercel/satori) |
| **@resvg/resvg-wasm** | SVG to PNG rendering (WASM) | [github.com/thx/resvg](https://github.com/thx/resvg) |
| **Inter** | Bundled TTF font for OG images (zero runtime fetches) | [rsms.me/inter](https://rsms.me/inter) |

---

## Icons

| Tool | Description | Link |
| --- | --- | --- |
| **Lucide** | Beautiful & consistent stroke icons (`lucide-react`) | [lucide.dev](https://lucide.dev) |

---

## Avatars

| Tool | Description | Link |
| --- | --- | --- |
| **Winkfold** | Generated monochrome avatar packs (`stamps`, `doodles`, `blocks`, etc.) | [winkfold.akoder.xyz](https://winkfold.akoder.xyz) |

---

## Design Inspirations

- **Linear** — calm, monochrome-first interface where the work stands out
- **Vercel / Geist** — desaturated palette, hairline borders, surface elevation hierarchy
- **Trello** — click-and-drag horizontal canvas panning pattern
- **Tailwind UI** — component structure and spacing discipline

---

## Typography

- **UI font:** System font stack (`ui-sans-serif, system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif`) — zero external font latency
- **Monospace:** `ui-monospace, 'SF Mono', 'Cascadia Code', monospace` — API keys, code blocks, badges
- **OG image font:** [Inter](https://rsms.me/inter) (bundled TTF)
