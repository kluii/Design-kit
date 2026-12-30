<div align="center">

[![Klui Design Kit](./assets/banner.png)](https://klui.fr)

### Shared design system and engineering kit for Klui.

**Design tokens, brand assets, and engineering invariants for every app in the Klui ecosystem.**

<br />

<img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT License" />
<img src="https://img.shields.io/badge/TanStack-Start-FF4154?logo=tanstack&logoColor=white" alt="TanStack Start" />
<img src="https://img.shields.io/badge/PostgreSQL-17-336791?logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/MCP-Native-6B46C1" alt="MCP Native" />
<img src="https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white" alt="Docker" />

<br />

</div>

---

## Overview

The Klui Design Kit is the shared foundation for every application in the Klui ecosystem. It provides the design tokens, brand assets, and engineering invariants that keep all Klui apps consistent in look, feel, and architecture.

---

## Key Features

- **Design tokens** — ready-to-paste Tailwind CSS v4 tokens (`assets/tokens.css`) with monochrome dark/light palettes
- **Brand logos** — Klui wordmark in SVG + PNG for dark and light modes, plus favicon (`assets/logos/`)
- **HTML showcases** — interactive Dark/Light previews of every component (`assets/html/`)
- **AGENT.md invariants** — stack, architecture patterns, security rules, and MCP conventions every app must follow
- **DESIGN.md rules** — typography, components, UX patterns, the standard Top Navbar & User Menu spec (§9), and the unified v1.5 app shell

---

## Quick Start

```bash
# Clone the kit
git clone git@github.com:kluii/Design-kit.git /tmp/klui-kit

# Copy specs and assets into your new app
mkdir -p path/to/new-app/src/styles path/to/new-app/public/logos
cp /tmp/klui-kit/AGENT.md  path/to/new-app/AGENT.md
cp /tmp/klui-kit/DESIGN.md path/to/new-app/DESIGN.md
cp /tmp/klui-kit/assets/tokens.css path/to/new-app/src/styles/app.css
cp -r /tmp/klui-kit/assets/logos/* path/to/new-app/public/logos/
```

---

## Documentation

| File | Description |
| --- | --- |
| [AGENT.md](./AGENT.md) | Engineering & agent guide — stack, architecture, security invariants, MCP rules |
| [DESIGN.md](./DESIGN.md) | Design system spec — tokens, logos, typography, components, UX patterns, standard Top Navbar & User Menu (§9) |
| [docs/usage.md](./docs/usage.md) | Detailed usage — read order, bootstrapping, asset structure, showcases |
| [docs/credits.md](./docs/credits.md) | Open-source tools, design inspirations, fonts, icons, and stack credits |

---

## License

MIT — see [LICENSE](./LICENSE).
