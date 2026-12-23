# Pete-Builds

I build tools that let AI agents safely work with real systems through dry-run previews, human approvals, and verifiable audit trails.

I work on AI tooling for higher education. Outside of work, I use Claude Code to build and maintain open-source projects.

I define the requirements, guardrails, and tests. Claude writes much of the implementation. My focus is making sure the result is safe, reliable, and ready for production.

---

### Tools I Use

<p align="center">
  <a href="https://modelcontextprotocol.io"><img src="https://img.shields.io/badge/MCP-Model_Context_Protocol-1f6feb?style=for-the-badge&logoColor=white" alt="MCP" /></a>
  <a href="https://claude.com/claude-code"><img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code" /></a>
</p>

<p align="center">
  <a href="https://python.org"><img src="https://skillicons.dev/icons?i=python" alt="Python" /></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript"><img src="https://skillicons.dev/icons?i=js" alt="JavaScript" /></a>
  <a href="https://typescriptlang.org"><img src="https://skillicons.dev/icons?i=ts" alt="TypeScript" /></a>
  <a href="https://astro.build"><img src="https://skillicons.dev/icons?i=astro" alt="Astro" /></a>
  <a href="https://docker.com"><img src="https://skillicons.dev/icons?i=docker" alt="Docker" /></a>
  <a href="https://nixos.org"><img src="https://skillicons.dev/icons?i=nix" alt="NixOS" /></a>
  <a href="https://nginx.org"><img src="https://skillicons.dev/icons?i=nginx" alt="Nginx" /></a>
  <a href="https://git-scm.com"><img src="https://skillicons.dev/icons?i=git" alt="Git" /></a>
  <a href="https://gnu.org/software/bash/"><img src="https://skillicons.dev/icons?i=bash" alt="Bash" /></a>
  <a href="https://sqlite.org"><img src="https://skillicons.dev/icons?i=sqlite" alt="SQLite" /></a>
</p>

---

## Projects

### 🛡️ Safe Agent Access

| Project | What it does |
|---|---|
| [mcp-unifi](https://github.com/pete-builds/mcp-unifi) | Safety-first MCP for self-hosted UniFi Network, Protect, and Access. Dry-run previews, JSONL audit log, composite rollback |
| [writ-protocol](https://github.com/pete-builds/writ-protocol) | Writ: a minimal protocol for cross-vendor agent delegation. Pass narrowable authority between agents and get back a signed account of what was done under it |
| [mcp-threatintel](https://github.com/pete-builds/mcp-threatintel) | Threat intel MCP for Claude Code: IOC lookups, CVE checks, breach data, dark web search, OTX pulses |
| [mcp-nixreview](https://github.com/pete-builds/mcp-nixreview) | Advisory review gate for NixOS changes. Grades risky config diffs, checks closures against the CISA KEV catalog, waits for a human |

### 🔌 MCP Servers and Building Blocks

| Project | What it does |
|---|---|
| [strava-mcp-vault](https://github.com/pete-builds/strava-mcp-vault) | Strava MCP server with SQLite caching, token refresh, and rate-limit awareness |
| [mcp-searxng](https://github.com/pete-builds/mcp-searxng) | Web search, news, and deep multi-page search through your own SearXNG |
| [mcp-threads](https://github.com/pete-builds/mcp-threads) | Meta's Threads API, built for unattended operation |
| [mcp-fleaflicker](https://github.com/pete-builds/mcp-fleaflicker) | Fleaflicker fantasy leagues, scored with each league's own published rules |
| [mcp-server-youtube-transcript-scraper](https://github.com/pete-builds/mcp-server-youtube-transcript-scraper) | YouTube transcripts as research-ready Markdown |
| [pete-mcp-core](https://github.com/pete-builds/pete-mcp-core) | The shared library under my MCP servers: logging, health checks, transport, bearer-token auth |
| [pete-mcp-template](https://github.com/pete-builds/pete-mcp-template) | Scaffold a new MCP server with CI, Dockerfile, and a working tool stub in one command |

### ⌨️ Claude Code Tools

| Project | What it does |
|---|---|
| [claude-code-statusline-pill](https://github.com/pete-builds/claude-code-statusline-pill) | A one-line, themeable status bar: model, context, git, PR and CI, plan limits |
| [claude-remote](https://github.com/pete-builds/claude-remote) | Keep Claude Code alive in tmux on an always-on host, so closing your laptop cannot kill a long run |
| [claude-md](https://github.com/pete-builds/claude-md) | The CLAUDE.md that governs my agents, with the history of how it got there |
| [claude-code-selfupdate-nixos](https://github.com/pete-builds/claude-code-selfupdate-nixos) | Self-updating Claude Code for NixOS, with a pinned reproducible fallback |

### 📱 Apps

| Project | What it does |
|---|---|
| [open-model-arena](https://github.com/pete-builds/open-model-arena) | Blind, cost-aware model comparison for any OpenAI-compatible endpoint. Self-hosted, ELO leaderboard, live streaming. One Docker container, one YAML file |
| [dewfront-showcase](https://github.com/pete-builds/dewfront-showcase) | Case study for [DewFront](https://dewfront.com), a live decision-first weather app built around dew point. React 19, Fastify, SQLite, 1,778 tests. Production source private |
| [DualSIM-Monitor](https://github.com/pete-builds/DualSIM-Monitor) | Private, no-root Android app that shows which SIM is carrying mobile data |

### 🎸 Live Music

| Project | What it does |
|---|---|
| [open-setlist-stash](https://github.com/pete-builds/open-setlist-stash) | Self-hostable setlist-prediction game. Pluggable band data via MCP (Phish + Umphrey's built in), FastAPI + Postgres, mypy-strict |
| [mcp-phish](https://github.com/pete-builds/mcp-phish) | Phish shows, songs, and setlists over MCP, from Phish.net and Phish.in |
| [mcp-umphreys](https://github.com/pete-builds/mcp-umphreys) | Umphrey's McGee setlist data over MCP |
| [umphreys-vault](https://github.com/pete-builds/umphreys-vault) | The Postgres vault and ETL behind mcp-umphreys |

### 📚 Guides and Research

| Project | What it does |
|---|---|
| [ai-upskill-playbook](https://github.com/pete-builds/ai-upskill-playbook) | How I learned to build and run AI systems on my own hardware, in the order I would do it again |
| [homelab-website-playbook](https://github.com/pete-builds/homelab-website-playbook) | From a spare computer to your own website: hardened Linux, nginx, Cloudflare Tunnel |
| [rattle-workshop](https://github.com/pete-builds/rattle-workshop) | A tested container recipe for building Anthropic's open-source Rattle compiler |
| [research](https://github.com/pete-builds/research) | Sourced long-form research reports |

---

### 📈 Contribution Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pete-builds/pete-builds/output/profile-night-green.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/pete-builds/pete-builds/output/profile-green-animate.svg" />
  <img alt="3D contribution skyline" src="https://raw.githubusercontent.com/pete-builds/pete-builds/output/profile-green-animate.svg" width="100%" />
</picture>
