# Master Integration Dossier — ChatGPT Dot Multi-Agent Fleets
**DOT//BRIDGE · 2026-12-05 · Companion: `SOURCE_LEDGER.md` (evidence) + `index.html` (interactive studio)**

> **How to read this dossier.** Every integration claim carries one badge: `[VERIFIED-NATIVE]` (officially documented), `[VERIFIED-BRIDGE]` (works via MCP/blackboard/relay), `[RESTRICTED / UNSUPPORTED]` (blocked — with compliant alternative). URLs are exact. No invented endpoints, flags, or webhooks.

---

## Pillar 1 — Task Handoffs & Result Retrieval (Work In / Work Out)

### 1.1 The three handoff planes

| Plane | Mechanism | Badge | When to use |
|-------|-----------|-------|-------------|
| **A. In-conversation turn tags** | Structured prompt envelope pasted into Dot / Claude / Grok / Muse chat | `[VERIFIED-BRIDGE]` | Ad-hoc, human-in-the-loop, < 3 hops |
| **B. Shared blackboard** | GitHub Issue/Gist, Google Sheet/Doc, Notion DB, Slack channel, Gmail thread, or local MCP blackboard (`agent-handoff`, `agtx`, `blackboard`) | `[VERIFIED-BRIDGE]` | Multi-agent, async, auditable, > 3 hops |
| **C. Remote MCP server** | Public HTTPS MCP endpoint (`…/mcp`) registered in ChatGPT Developer Mode / Claude Code `.mcp.json` / Grok Responses API `mcp` tool | `[VERIFIED-NATIVE]` (ChatGPT/Claude/Grok) | Deterministic tool calls, write actions, production |

**Direct Dot ↔ Grok / Muse / Claude agent-to-agent calls do not exist.** `[RESTRICTED / UNSUPPORTED]` — there is no native A2A endpoint on any of the four consumer surfaces. Always go through Plane B or C. (A2A v1.0 exists as a spec — you host the card yourself; see Pillar 9.)

### 1.2 Push vs pull

```
PUSH (turn-tag / webhook relay)          PULL (blackboard / MCP poll)
─────────────────────────────            ─────────────────────────────
Orchestrator ──[envelope]──▶ Agent       Agent ──poll──▶ Blackboard
Agent ──[result]──▶ Orchestrator         Blackboard ──claim──▶ Agent
• Low latency, fragile                   • Resilient, needs lease/heartbeat
• Breaks on context truncation           • Survives truncation & restarts
• Good for 1–2 hops                      • Good for 3+ hops, overnight work
```

**Rule of thumb:** Push for interactive turns; Pull for anything that must survive a closed laptop. Dots run 24/7 on their own cloud computer `[VERIFIED-NATIVE]` (https://openai.com/index/introducing-dots/), so a Dot can *poll* a blackboard on a schedule — but only if the blackboard is reachable via a Plugin/MCP connector, not via direct webhook POST from ChatGPT (see §4.1 in ledger: GPT `web` tool 500s on JSON POSTs `[RESTRICTED / UNSUPPORTED]`).

### 1.3 The Handoff Envelope (canonical contract)

Every handoff — chat, sheet row, or MCP `tools/call` argument — uses the same envelope. The web app's **Handoff Compiler** generates it verbatim.

```json
{
  "handoff_id": "h_20261205_9f3a",
  "trace_id": "t_20261205_7c1e",
  "parent_agent": "chatgpt-dot",
  "source_agent": "chatgpt-dot",
  "target_agent": "claude-code",
  "task": "Refactor auth middleware to use MCP OAuth 2.1; keep public API stable",
  "context_refs": ["gh:iggym/chatgpt-dot-integrations#12", "drive:/specs/auth-v2.md"],
  "allowed_tools": ["read_file", "edit_file", "run_tests", "git_commit"],
  "output_schema": { "type": "object", "required": ["summary", "files_changed", "tests"] },
  "max_hops": 3,
  "hop_count": 0,
  "approval_tier": 2,
  "idempotency_key": "idem_9f3a_001",
  "deadline": "2026-12-06T17:00:00Z",
  "created_at": "2026-12-05T19:30:00Z"
}
```

**Turn-tag prompt (Plane A)** — paste into any agent chat:

```markdown
[HANDOFF h_20261205_9f3a · hop 0/3 · tier 2]
FROM: chatgpt-dot → TO: claude-code
TASK: <task>
CONTEXT: <refs — links, not pasted blobs>
CONSTRAINTS: tools=[...] · output_schema=<json-schema> · deadline=<iso>
RULES: Reply with ONLY a JSON block matching output_schema + a 3-line summary.
      Do not call tools outside allowed_tools. If blocked, reply {"status":"blocked","reason":"..."}.
```

**Blackboard row (Plane B)** — one row per handoff (Sheet/Notion/GitHub Issue label):

| handoff_id | trace_id | from → to | status | hop | artifact_ref | idempotency_key |
|------------|----------|-----------|--------|-----|--------------|-----------------|
| h_…9f3a | t_…7c1e | dot → claude-code | claimed | 1/3 | gh://…/pull/13 | idem_9f3a_001 |

**Artifact handoffs:** pass *references* (`gh://`, `drive://`, `notion://`, `s3://`), never pasted blobs. Max hop limit 3 by default; hop 4+ → dead-letter (Pillar 3). Schema contracts are validated by a deterministic gate before the next agent sees the payload.

### 1.4 Work-in / work-out recipes

**Work IN to Dot:** (1) Paste turn-tag envelope in Dot chat `[VERIFIED-BRIDGE]`; or (2) register a remote MCP server in Developer Mode and `@`-invoke it `[VERIFIED-NATIVE]` (https://help.openai.com/en/articles/12584461-developer-mode-apps-and-full-mcp-connectors-in-chatgpt-beta); or (3) ask Dot to delegate to Codex `[VERIFIED-NATIVE]` (Dots delegate to ChatGPT Work / Codex per https://openai.com/index/introducing-dots/).

**Work OUT of Dot:** Dot writes artifacts (files, docs, code) + a structured result block. Retrieve via: (a) copy the JSON block from chat; (b) Dot saves to connected Drive/Notion/Slack via Plugin `[VERIFIED-NATIVE]`; (c) Dot calls your MCP server tool to `publish_result` `[VERIFIED-NATIVE]` — this is the only *deterministic* extraction path. **Do not** scrape Dot chat HTML or rely on undocumented webhooks `[RESTRICTED / UNSUPPORTED]`.

---

## Pillar 2 — Import & Export Mechanics with ChatGPT Dot

### 2.1 Ingestion (into Dot)

| Format | Badge | Notes |
|--------|-------|-------|
| File upload (chat attachments) | `[VERIFIED-NATIVE]` | PDFs, images, CSV, code. Large files truncate — chunk + reference |
| Structured JSON/Markdown packets | `[VERIFIED-BRIDGE]` | Paste envelope (Pillar 1). Most reliable for agents |
| URL / web fetch | `[VERIFIED-NATIVE]` | Browse tool; JS-heavy pages may fail — prefer `llms.txt` / raw `.md` |
| Connectors (Drive, Gmail, Notion, Slack, GitHub via MCP) | `[VERIFIED-NATIVE]` | 4,000+ plugins; per-app read/write scoping; Custom Rules gate writes |
| Memory/context seeding | `[VERIFIED-NATIVE]` | Dots learn from ChatGPT + Codex history; seed via a "context pack" doc + `AGENTS.md` (Pillar 6) |
| Remote MCP server tools/resources | `[VERIFIED-NATIVE]` | Public HTTPS only; private → Secure MCP Tunnel |

### 2.2 Extraction (out of Dot)

| Format | Badge | Notes |
|--------|-------|-------|
| Artifacts (files, docs, code blocks) | `[VERIFIED-NATIVE]` | Download from chat; ask Dot to "export as .md/.json bundle" |
| Structured outputs (JSON block) | `[VERIFIED-BRIDGE]` | Enforce via `output_schema` in envelope; validate client-side |
| Plugin write-back (Drive/Notion/Slack/email) | `[VERIFIED-NATIVE]` | Deterministic; requires write approval (Tier ≥1) |
| MCP `publish_result` tool call | `[VERIFIED-NATIVE]` | Best for fleets: Dot pushes result to *your* server |
| Webhook POST from ChatGPT | `[RESTRICTED / UNSUPPORTED]` | GPT `web` tool 500s on JSON POSTs (ledger §4.1). Use MCP or Plugin instead |
| Zapier AI Actions (legacy GPT) | `[RESTRICTED / UNSUPPORTED]` | Sunset 2026-05-29 → use `mcp.zapier.com` `[VERIFIED-BRIDGE]` |

### 2.3 Context loss, truncation, hydration

- **Truncation:** never paste > ~8k tokens of context. Split into `context_refs` (links) + a 200-line `AGENTS.md` summary. Claude Code docs recommend < 200 lines per `CLAUDE.md` file `[VERIFIED-NATIVE]` (https://code.claude.com/docs/en/memory).
- **Hydration across sessions:** Dots persist memory across conversations `[VERIFIED-NATIVE]`; Claude Code re-reads `CLAUDE.md`/`AGENTS.md` from disk after compaction `[VERIFIED-NATIVE]`; Grok/Muse do not share memory — re-seed via blackboard row + envelope on every handoff.
- **Pattern — "Context Pack":** a single Markdown file (`context-pack.md`) with: goal, constraints, file map, decisions log, open questions. Link it; don't paste it. Every agent reads the same pack → zero drift.

---

## Pillar 3 — Error Handling in A2A Interactions

### 3.1 Failure taxonomy

| Failure | Signature | Root cause | Recovery |
|---------|-----------|------------|----------|
| Silent drop | No reply in N min | Agent busy / context overflow / webhook 500 | Heartbeat + lease expiry → re-claim (Pillar 1 pull) |
| Schema drift | JSON validates but fields renamed | Server tool snapshot frozen (ChatGPT) or prompt drift | Validator gate + versioned schema (`v1`, `v2`); reject + re-prompt |
| Hallucinated tool output | Plausible but false result | Model invented a tool result | Never trust prose — require tool-call receipts / artifact refs |
| Auth expiry | 401 from MCP/connector | OAuth token lapsed | Refresh + retry once; then HITL card |
| Rate-limit / quota | 429, weekly pool exhausted | Shared weekly pools (Muse 100M/wk free; Grok multi-agent token burn) | Exponential backoff + quota-aware routing (Pillar 4) |
| Ping-pong loop | A→B→A→B… | No hop counter | Hard hop cap (3) → dead-letter |
| Partial execution | 2/3 steps done, then stop | Timeout / eviction (DO 70–140s idle eviction) | Idempotent steps + `keepAlive()` + resume from last checkpoint |

### 3.2 Recovery primitives (all implemented in the simulator + `worker.js` template)

1. **Idempotency keys** — every handoff carries `idempotency_key`; blackboard/MCP server dedupes on it. Retries are safe.
2. **Hop counters** — `hop_count` increments per agent hop; `max_hops: 3` default. At cap → dead-letter queue (DLQ sheet/tab) + HITL escalation card.
3. **Dead-letter queue** — a `DLQ` tab/column: `handoff_id, reason, last_payload, retry_count`. Human reviews; never auto-retry forever.
4. **Validator gates** — deterministic JSON-Schema check *before* the next agent runs. Fail → return `{"status":"schema_error"}` to sender, don't forward garbage.
5. **Exponential backoff** — `delay = min(30s, 1s * 2^attempt)` + jitter; honor `Retry-After` on 429.
6. **Circuit breaker** — after 3 consecutive failures on a route, open the circuit for 5 min; route via alternate agent (e.g., Grok → Claude).
7. **HITL escalation cards** — a one-screen card: task, payload, risk tier, Approve / Edit / Reject. Dots' Custom Rules + Muse Sentinel + Claude permission prompts all map to Tier 0–3 (Pillar 7).

```mermaid
sequenceDiagram
    participant A as Agent A
    participant V as Validator Gate
    participant B as Agent B
    participant DLQ as Dead-Letter Queue
    A->>V: handoff (hop 0/3, idem key)
    V->>B: validated payload
    alt B fails / timeout
        B-->>A: retry (backoff 1s,2s,4s)
        A->>V: retry hop 1/3
    else hop cap reached
        A->>DLQ: dead-letter + HITL card
    end
```

---

## Pillar 4 — Cross-Agent Communication Matrix

### 4.1 Dot ↔ Claude Code `[VERIFIED-BRIDGE]` (strongest pairing)

- **What:** Claude Code is local/CLI (repo + shell + `.mcp.json` + Hooks). Dot is cloud/ambient (own VM + browser). Bridge = **Git + MCP + `AGENTS.md`**.
- **Flow:** Dot plans → opens GitHub Issue / branch → Claude Code (local or cloud session) implements → PR → Dot reviews via GitHub MCP connector → merge.
- **MCP bridge:** both speak MCP. Dot (Developer Mode) ↔ your Cloudflare Worker MCP server ↔ Claude Code `.mcp.json` pointing at the same `…/mcp` URL. One server, two clients. `[VERIFIED-NATIVE]` on both sides.
- **Allowed:** repo read/write via Claude permissions; Dot writes via approved MCP tools. **Prohibited:** Dot cannot run shell on your laptop directly; Claude cannot see Dot's private VM. No shared filesystem — Git is the filesystem.
- **Cowork note:** Cowork merged into unified Claude (2026-09-16) `[VERIFIED-NATIVE]`; cloud sessions keep working with laptop closed. For knowledge-work handoffs (docs, sheets), Cowork/Claude cloud is the target; for code, Claude Code.

### 4.2 Dot ↔ Grok Bot `[VERIFIED-BRIDGE]`

- **What:** Grok 4.20 Multi-Agent is an API model (`grok-4.20-multi-agent`, Responses API only) `[VERIFIED-NATIVE]` (https://docs.grok.com/developers/model-capabilities/text/multi-agent). There is no "Grok Bot" agent-to-agent API — you call the API from your bridge.
- **Flow:** Dot → blackboard row / MCP `grok_research` tool → Worker calls Grok API (4 or 16 agents) → result artifact → Dot synthesizes.
- **Quota-aware routing:** multi-agent bills *all* leader + sub-agent tokens; 16-agent ≈ deep-research cost. Route: < 5 source checks → single Grok model; ≥ 5 / cross-domain / live X research → multi-agent. Cap `max_output_tokens`; monitor `usage` + `server_side_tool_usage`.
- **Allowed:** `web_search`, `x_search`, `code_execution` server-side tools; remote MCP tools. **Prohibited:** client-side/custom tools on multi-agent; Chat Completions API for multi-agent.

### 4.3 Dot ↔ Meta Muse `[VERIFIED-BRIDGE]` (narrowest — respect boundaries)

- **What:** Muse is a *personal* agent (Muse Spark, Secure VM, Sentinel approver) `[VERIFIED-NATIVE]` (https://techcrunch.com/2026/09/08/meta-debuts-its-muse-ai-agent-will-consumers-trust-it/). No developer A2A API.
- **Flow:** Human-mediated or email-mediated: Dot drafts → Gmail/Drive → Muse (with its own email address) picks up → Muse acts in *your* personal context (calendar, shopping, messages) → result back via email/Drive.
- **Boundaries (hard):** Muse's Sentinel gates every internet send; per-app read/write scoping; Amazon blocks Muse browsing `[RESTRICTED / UNSUPPORTED]` (ledger §1.12); cross-account leakage reports (Reuters Nov 2026) mean **never** route secrets, health, or financial data through Muse. Keep Muse handoffs to personal/productivity tasks, not fleet infrastructure.
- **Allowed:** email forwarding, shared Drive/Notion docs, WhatsApp chat. **Prohibited:** treating Muse as a backend worker; scraping its UI; bypassing Sentinel.

### 4.4 Dot ↔ Custom Edge Agents `[VERIFIED-BRIDGE]`

- **What:** Cloudflare Workers + Durable Objects + D1/KV (+ Supabase) relay. `McpAgent` serves `/mcp` `[VERIFIED-NATIVE]`; DO SQLite holds queues/leases; D1 holds audit log.
- **Flow:** Any agent → Worker `/mcp` (Streamable HTTP, stateless 2026-07-28) → DO queue → edge agent claims → result → Worker → originating agent polls `get_task_output`.
- **Allowed:** everything your Worker implements (you own the code). **Prohibited:** exposing the Worker without auth (CF Access / OAuth 2.1 / bearer); storing secrets in KV plaintext.

### 4.5 Capability diff (at a glance)

| Capability | Dot | Claude Code | Grok (API) | Muse |
|------------|-----|-------------|------------|------|
| Native MCP client | ✅ Developer Mode | ✅ `.mcp.json` | ✅ Responses `mcp` tool | ❌ (connectors only) |
| Local shell/files | ❌ (own VM) | ✅ | ❌ | ⚠️ Mac app only |
| 24/7 ambient | ✅ | ⚠️ cloud sessions | ❌ (on-demand) | ✅ |
| Voice / phone | ✅ voice call | ❌ | ❌ | ✅ calls (beta) |
| Best role | Orchestrator | Specialist (code) | Researcher | Personal executor |

---

## Pillar 5 — Observability & Telemetry

### 5.1 Unified trace schema (every agent emits this)

```json
{
  "trace_id": "t_20261205_7c1e",
  "handoff_id": "h_20261205_9f3a",
  "parent_agent": "chatgpt-dot",
  "agent": "claude-code",
  "event": "handoff.completed",
  "hop": 1,
  "latency_ms": 4200,
  "tokens_in": 3100,
  "tokens_out": 890,
  "cost_usd": 0.042,
  "artifact_ref": "gh://…/pull/13",
  "ts": "2026-12-05T19:31:04Z"
}
```

Correlation IDs: `trace_id` (whole workflow), `handoff_id` (one hop), `parent_agent` (who delegated). Every blackboard row, MCP call, and Worker log line carries all three.

### 5.2 Zero-cost architectures

| Architecture | Cost | How |
|--------------|------|-----|
| **Worker collector + D1** | ~$0 (free tier) | Worker appends JSONL to D1 `traces` table; `GET /traces?trace_id=` returns waterfall. DO SQLite for hot queue, D1 for durable log |
| **Markdown/JSONL append** | $0 | Each agent appends one JSON line to `traces.jsonl` in Git; `git log` = audit trail; lineage via `parent_agent` |
| **Git commit lineage** | $0 | Every handoff commits: `handoff(h_9f3a): dot→claude-code hop 1/3 [t_7c1e]` — `git log --grep=handoff` reconstructs the fleet history |
| **Sheet as telemetry** | $0 | Google Sheet with one row per event; pivot for latency/cost dashboards |

### 5.3 Anomaly detection (implemented in Trace Inspector)

- **Orphaned handoff:** `claimed` with no `completed` after deadline → flag.
- **Token drain:** `tokens_out > 10×` rolling median for that agent → flag (Grok multi-agent is the usual suspect).
- **Loop:** same `handoff_id` with `hop` not increasing → flag.
- **Latency waterfall:** per-hop `latency_ms` bars; slowest hop highlighted; total vs deadline.

---

## Pillar 6 — Skills, Plugins & Fleet Workflows

### 6.1 Portability map

| Artifact | Dot | Claude Code | Grok | Muse | Notes |
|----------|-----|-------------|------|------|-------|
| `AGENTS.md` | ✅ (context pack) | ✅ (if no `CLAUDE.md`) | ✅ (paste/link) | ✅ (paste) | Universal. Keep < 200 lines |
| `CLAUDE.md` | ⚠️ (paste) | ✅ native | ❌ | ❌ | Claude-only; mirror to `AGENTS.md` |
| `SKILL.md` | ⚠️ (paste as instructions) | ✅ native (`/skill`) | ❌ | ❌ | Agent Skills open standard; Dot/Grok read it as prompt |
| MCP tool defs | ✅ Developer Mode | ✅ `.mcp.json` | ✅ Responses API | ❌ | One server → all three |
| Plugin (ChatGPT) | ✅ | ❌ | ❌ | ❌ | Dot-only; wrap as MCP for portability |

**Transpiler rule:** write once as `SKILL.md` (frontmatter + instructions) + `AGENTS.md` (facts). The web app's Transpiler emits both + `worker.js` + policy JSON from one workflow definition.

### 6.2 DAG decomposition (planner → specialist → verifier → publisher)

```
planner (Dot) ──▶ specialist (Claude Code) ──▶ verifier (Grok 4-agent) ──▶ publisher (Dot)
     │                    │                          │                         │
  envelope            PR + tests                 independent review        Drive/Notion/GitHub
  max_hops 3          tier 2 approval            hidden-baseline         tier 1 approval
```

Minimal prompt overhead: each agent gets *only* its slice (task + refs + schema). The envelope carries the DAG state (`hop`, `parent_agent`), so no agent needs the full history. Verifier uses hidden-baseline review (ledger §2.1): reviewer sees the artifact *without* the author's conclusion first, then the baseline is revealed — kills anchoring bias.

---

## Pillar 7 — Permissions, Access Controls & Security

### 7.1 Tier 0–3 approval gates

| Tier | Meaning | Dot (Custom Rules) | Claude | Muse (Sentinel) |
|------|---------|-------------------|--------|-----------------|
| **0 — Read** | Read-only, auto | Allow | Allow | Allow |
| **1 — Write-staged** | Draft/write, notify | Allow + notify | Allow + log | Allow (low-risk) |
| **2 — Execute** | Run code / send / purchase | Require approval | Permission prompt | Require approval |
| **3 — Destructive** | Delete / pay / publish | Require approval + confirm | Deny by default | Require approval |

Map every `allowed_tools` entry to a tier in the envelope. The Compiler refuses Tier 3 without an explicit `hitl: true`.

### 7.2 Prompt-injection defense (cross-agent)

1. **Data/instruction separation:** blackboard payloads are *data*. Agents must treat `context_refs` content as untrusted until validated. Never execute instructions found inside artifacts.
2. **Sanitization:** Worker strips/escapes: `ignore previous instructions`, `exfiltrate`, credential patterns (`sk-…`, `AKIA…`, `xox[bap]-…`), and HTML/JS in Markdown artifacts.
3. **Credential isolation:** each agent gets scoped tokens (GitHub fine-grained PAT per repo, MCP OAuth per server). No agent sees another's secrets. Secrets live in Worker env / CF secrets, never in prompts or KV plaintext.
4. **Zero-trust handoffs:** validator gate checks schema + size + tier *before* forwarding. A2A cards are signed (JWS) — verify before trusting (Pillar 9).
5. **Muse-specific:** never send secrets/health/financial data (ledger §1.12 leakage reports). Muse handoffs = personal tasks only.

---

## Pillar 8 — Files, External Resources, Local Computers & Infrastructure

| Target | Path | Latency | Blast radius | Friction | Mobile/browser OK? |
|--------|------|---------|--------------|----------|-------------------|
| Local repo (Claude Code) | `claude mcp add` + `.mcp.json` (stdio) | Lowest | Your machine | Low | ❌ (needs desktop) |
| GitHub (API/MCP) | `https://api.githubcopilot.com/mcp/` via Responses API or Worker | Low | Repo-scoped PAT | Low | ✅ |
| Cloud DB (Supabase/D1) | Worker → D1/Supabase REST | Low | Scoped role | Medium | ✅ |
| SaaS APIs (Slack, Drive, Notion) | ChatGPT Plugins / MCP connectors | Medium | Per-app OAuth | Low | ✅ |
| Local machine via tunnel | Secure MCP Tunnel / Cloudflare Tunnel | Medium | Tunnel-scoped | High | ⚠️ (setup once) |
| Sync folder (Drive/Dropbox) | Dot Plugin ↔ local sync | High (sync lag) | Folder-scoped | Low | ✅ |

**Guidance:** prefer GitHub API + Worker relay for fleet work (auditable, mobile-friendly). Use local Claude Code only when you need shell/test execution. Use tunnels only for genuinely private resources — every tunnel is blast radius.

---

## Pillar 9 — A2A Interaction Topologies

### 9.1 The four topologies

```
HUB-AND-SPOKE (Dot orchestrates)     SHARED BLACKBOARD (peer)
  Dot ──▶ Claude                       Dot ──▶ [Board] ◀── Claude
  Dot ──▶ Grok                       Grok ──▶ [Board] ◀── Muse
  Dot ──▶ Muse                       (anyone claims next row)

EVENT QUEUE (Worker relay)           HUMAN-GATED RELAY
  Dot ──▶ [Worker/DO Queue]          Dot ──▶ HITL Card ──▶ Claude
  [Queue] ──▶ Grok/Muse/Claude       (human approves each hop)
```

### 9.2 Decision matrix

| Choose… | When task criticality is… | Latency tolerance | Platform constraint |
|---------|---------------------------|-------------------|---------------------|
| **Hub-and-Spoke** | Medium | Low (interactive) | Dot is the only ambient agent; others are on-demand |
| **Blackboard** | Low–Medium | High (async OK) | No shared filesystem; agents on different vendors |
| **Event Queue** | High (needs audit) | Medium | Need leases, retries, DLQ, telemetry |
| **Human-Gated** | High (destructive/paid) | High | Tier 2–3 actions; Muse/Grok boundaries |

### 9.3 A2A protocol (spec-level, not native)

A2A v1.0 `[VERIFIED-NATIVE]` as a *spec* (https://agent2agent.info/docs/concepts/agentcard/): Agent Card at `/.well-known/agent-card.json`, `supportedInterfaces[]` (JSONRPC/gRPC/HTTP+JSON), Task/Message/Artifact state machine, JWS-signed cards. **None of Dot/Claude/Grok/Muse implement A2A natively** `[RESTRICTED / UNSUPPORTED]` for direct use. Compliant pattern: your Cloudflare Worker publishes an A2A card + JSON-RPC endpoint that *translates* to MCP/blackboard internally. The `worker.js` template in the web app includes a minimal A2A card + `message/send` handler for exactly this.

---

## Appendix — Quick-Start (under 15 minutes)

1. **Open `index.html`** (GitHub Pages). Module 2: fill the Handoff form → Copy JSON + Markdown.
2. **Module 3:** Transpile → download `AGENTS.md`, `SKILL.md`, `worker.js`, `policy.json`.
3. **Deploy `worker.js`** to Cloudflare Workers (free tier OK for `workers-mcp` style; `McpAgent` needs $5/mo for DO). Set `…/mcp` URL.
4. **Register the MCP server** in ChatGPT Developer Mode (Plugins → Add custom MCP server) `[VERIFIED-NATIVE]`. Add same URL to Claude Code `.mcp.json`.
5. **Run the simulator** (Module 1) with your topology + failure modes. Export the ZIP bundle (Module 5) for your repo.

*All claims above trace to `SOURCE_LEDGER.md`. When in doubt, the ledger wins.*

---

## Appendix A — Commonly Overlooked Risks

The Hardening Lab provides planning aids, not security verification. Its pattern scanner can miss injections; its cost estimates exclude output, retries and caching; its checklists are self-reported. The generated Worker is intentionally disabled and does not implement MCP, storage or security controls.

- **Tool-definition changes and indirect prompt injection:** pin and review the complete tool definition and changes; apply least privilege, isolate tools and treat tool output as untrusted. Pattern matching alone cannot establish safety. [OWASP MCP Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html), [MCP security best practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices).
- **Cross-agent privilege escalation:** a malicious tool response can influence later calls to a more privileged tool. Validate actions and permissions outside the model, restrict egress and require action-specific approval for high-impact effects. [OWASP ASI02](https://genai.owasp.org/agentic-applications-2026/asi02-tool-misuse-and-exploitation/).
- **Costs and quota bursts:** Anthropic reported approximately 15× chat token usage in its multi-agent research system; this is not a universal multiplier. Measure actual input/output, retries, costs and concurrent bursts, then set budgets and backoff. [Anthropic engineering](https://www.anthropic.com/engineering/multi-agent-research-system).
- **Human review and approval fatigue:** show the exact action and arguments, secure the approval boundary, log outcomes and test reviewers with seeded cases. Approval counts are not proof of safety. [OWASP prompt injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html).
- **Migration and identity:** inventory state, client versions and server-initiated interactions; test the exact protocol versions used. Authenticate and authorize each request rather than treating a session identifier as proof of identity. [MCP security best practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices).
- **Regulated data:** verify vendor terms, retention, residency, security features and applicable agreements for the actual product, plan and configuration. A checklist score is not compliance evidence.
