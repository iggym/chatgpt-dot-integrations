# chatgpt-dot-integrations

**DOT//BRIDGE — Multi-Agent Fleet & Handoff Studio** for ChatGPT Dot (OpenAI Dots) ↔ Grok Bot · Meta Muse · Claude Code/Cowork · Cloudflare Edge Agents.

## Live app (GitHub Pages)

Open **`index.html`** at the repo root — single-file, zero build, vanilla HTML/CSS/JS. Deploy by enabling GitHub Pages on `main` (root folder). Works offline after first load; data stays in your browser (`localStorage`).

| Module | What it does |
|--------|--------------|
| 01 Simulator | Animated SVG topology (Hub / Blackboard / Pipeline / Fan-Out) + failure injection (timeout, schema drift, rate limit, injection, loop) with retry / circuit-breaker / DLQ / HITL paths |
| 02 Compiler | Handoff envelope → JSON + Markdown turn-tag + blackboard row + per-agent prompts (copy-paste ready) |
| 03 Transpiler | One workflow → `AGENTS.md`, `SKILL.md`, `worker.js` (Cloudflare MCP/Relay), `policy.json` |
| 04 Traces | JSONL upload/paste + mock stream → latency waterfall, orphan/token-drain/loop flags, artifact lineage |
| 05 Dossier | Searchable 9-pillar matrix with `[VERIFIED-NATIVE]` / `[VERIFIED-BRIDGE]` / `[RESTRICTED]` filters + 1-click ZIP bundle (JSZip) |

## Docs

- **`DOSSIER.md`** — 9-pillar Master Integration Dossier (mechanics, payload schemas, sequence diagrams, decision matrices).
- **`SOURCE_LEDGER.md`** — Source & Verification Ledger: every claim traced to an exact URL/repo/doc section across official docs, GitHub, X, Reddit, and standards specs (MCP 2026-07-28, A2A v1.0).

## Stack

Zero build. CDN only: GSAP + ScrollTrigger, Anime.js, Three.js, JSZip, Google Fonts (Bebas Neue / IBM Plex Mono / Inter). Backend templates target Cloudflare Workers + D1/KV + Supabase.

## Quick start (< 15 min)

1. Open `index.html` → Module 02: fill the form → **Compile packet** → copy JSON + Markdown.
2. Module 03: **Transpile** → download the 4 files → deploy `worker.js` to Cloudflare Workers.
3. Register the Worker's `/mcp` URL in ChatGPT Developer Mode (Plugins → Add custom MCP server) and in Claude Code `.mcp.json`.
4. Module 01: run the simulator with your topology + failures. Module 05: **Download ZIP bundle** for your repo.
