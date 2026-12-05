# Source & Verification Ledger — ChatGPT Dot Multi-Agent Integrations
**Date:** 2026-12-05 · **Scope:** ChatGPT Dot (OpenAI Dots) ↔ Grok Bot · Meta Muse · Claude Code/Cowork · Custom Edge Agents  
**Method:** 5-channel research (official docs, GitHub, X/field reports, Reddit, standards specs). Every claim in `DOSSIER.md` and `index.html` carries a badge: `[VERIFIED-NATIVE]` / `[VERIFIED-BRIDGE]` / `[RESTRICTED / UNSUPPORTED]`.

> **Naming note (important):** "ChatGPT Dot" = **OpenAI Dots** — the always-on personal agent launched 2026-09-29, powered by GPT-6 Astra (later GPT-6.1 Terra), each with its own cloud computer + browser, 4,000+ plugins, Custom Rules, and Activity View. Rolled out to ChatGPT Plus on 2026-12-02. Sources: [OpenAI — Introducing dots](https://openai.com/index/introducing-dots/) · [TechCrunch 2026-12-02](https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus/). This dossier uses "Dot" for that product. Where the brief says "Dot as orchestrator/specialist," we map it to Dots + ChatGPT Developer Mode MCP + Codex delegation.

---

## 1. Official Product Docs & Changelogs

| # | Claim | Badge | Source |
|---|-------|-------|--------|
| 1.1 | Dots: own cloud computer, 4,000+ plugins (Slack, Drive, Gmail, Figma…), Custom Rules (allow / require approval / block), Activity View, 24/7, conversations don't count toward ChatGPT limits; Codex/Work tasks do | `[VERIFIED-NATIVE]` | https://openai.com/index/introducing-dots/ |
| 1.2 | Dots rollout: Pro + Business Premium at launch (2026-09-29); Plus + EEA/UK/CH on 2026-12-02; Enterprise/Edu beta via admin; texting Dots limited to some Pro US/CA/MX | `[VERIFIED-NATIVE]` | https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus/ |
| 1.3 | ChatGPT full MCP: Developer Mode (beta) — remote MCP servers over SSE / Streamable HTTP, OAuth / No-auth, read/write tools, write confirmation by default, `readOnlyHint` gating, per-conversation approval memory, "powerful but dangerous" warning | `[VERIFIED-NATIVE]` | https://help.openai.com/en/articles/12584461-developer-mode-apps-and-full-mcp-connectors-in-chatgpt-beta · https://www.infoq.com/news/2025/10/chat-gpt-mcp/ |
| 1.4 | ChatGPT MCP plan split: Help Center says full MCP = Business + Enterprise/Edu; Pro = read/fetch only; developer docs say Plus/Pro also get Developer Mode. Treat as **plan-dependent** — verify in your workspace | `[VERIFIED-NATIVE]` (with plan caveat) | https://coworker.ai/blog/chatgpt-mcp · https://fastero.com/blog/chatgpt-mcp |
| 1.5 | ChatGPT connects **only to remote** MCP servers (public HTTPS `…/mcp`); private/local servers need **Secure MCP Tunnel** (`openai/tunnel-client`); no mobile add-server flow; frozen tool snapshot until admin refresh | `[VERIFIED-NATIVE]` | https://help.openai.com/en/articles/12584461-developer-mode-apps-and-full-mcp-connectors-in-chatgpt-beta |
| 1.6 | Responses API: `mcp` tool with `server_url` (e.g. `https://api.githubcopilot.com/mcp/`) or `connector_id` (Gmail, Drive, Calendar, SharePoint…) | `[VERIFIED-NATIVE]` | https://coworker.ai/blog/chatgpt-mcp |
| 1.7 | Claude Code: Skills (`SKILL.md` + YAML frontmatter, `/skill-name`, auto-load by description, `disable-model-invocation`, `context: fork`), Hooks (deterministic lifecycle: PreToolUse exit 2 = block), MCP (`claude mcp add`, `.mcp.json`), subagents, plugins, Channels (push events into session) | `[VERIFIED-NATIVE]` | https://code.claude.com/docs/en/skills · https://code.claude.com/docs/en/hooks.md · https://code.claude.com/docs/en/mcp.md · https://code.claude.com/llms.txt |
| 1.8 | Claude Code reads `AGENTS.md` as project instructions **only when no `CLAUDE.md` present** (v2.1.277+); setting `claude-md-and-agents-md` loads both; `@path` imports expand | `[VERIFIED-NATIVE]` | https://code.claude.com/docs/en/memory |
| 1.9 | Claude Cowork = Claude Code's agentic engine for knowledge work (no terminal); merged into unified Claude 2026-09-16 (Pro/Max/Ultra first, Enterprise 2026-10-23, Team 2026-11-12); cloud sessions, scheduled tasks, connectors, folder-scoped file access, permission Auto/Manual | `[VERIFIED-NATIVE]` | https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork · https://claude.com/resources/articles/cowork-is-now-claude |
| 1.10 | Grok 4.20 Multi-Agent (`grok-4.20-multi-agent`): leader + 4 or 16 sub-agents, Responses API only (no Chat Completions), server-side tools (`web_search`, `x_search`, `code_execution`), all leader+sub-agent tokens billed, only leader output exposed by default | `[VERIFIED-NATIVE]` | https://docs.grok.com/developers/model-capabilities/text/multi-agent |
| 1.11 | Meta Muse (2026-09-08): personal agent on Muse Spark, per-user **Muse Secure VM** + separate **Sentinel** approver (read/write scoping, allow-once/always/deny), browser-visible agent, own email address, Mac app (direct DMG, not App Store), free 100M tokens/week → Power $20 / Maximum $100 | `[VERIFIED-NATIVE]` | https://en.wikipedia.org/wiki/Muse_(AI_agent) · https://techcrunch.com/2026/09/08/meta-debuts-its-muse-ai-agent-will-consumers-trust-it/ |
| 1.12 | Muse boundaries: Amazon blocked Muse 2026-09-21 ("unauthorized AI agent violates Conditions of Use"); shared-chat discovery issue Oct 2026 (feature suspended); Reuters Nov 2026 cross-account leakage reports | `[RESTRICTED / UNSUPPORTED]` (evidence for §7) | https://en.wikipedia.org/wiki/Muse_(AI_agent) |
| 1.13 | Cloudflare: `McpAgent` (Agents SDK) serves Streamable HTTP at `/mcp`, Durable Object per session; `workers-mcp` CLI alternative (stdio proxy, free tier); Agents SDK `addMcpServer` (HTTP or DO-RPC), `keepAlive()`, OAuth 2.1; MCP 2026-07-28 stateless support on `/mcp` | `[VERIFIED-NATIVE]` | https://developers.cloudflare.com/agents/concepts/agent-class/ · https://developers.cloudflare.com/changelog/product/workers/4/ · https://mcpplaygroundonline.com/blog/build-mcp-server-cloudflare-workers-guide |

## 2. GitHub Repositories & Issues

| # | Claim | Badge | Source |
|---|-------|-------|--------|
| 2.1 | `yumingtao/agent-handoff` — local-first blackboard: latest-wins conclusions + supersede chains, hidden-baseline independent review (anti-anchoring), MCP server + SQLite event stream + trace store | `[VERIFIED-BRIDGE]` | https://github.com/yumingtao/agent-handoff |
| 2.2 | `fynnfluegge/agtx` — kanban blackboard for coding agents (Claude Code, Codex, Cursor, OpenCode, Grok), MCP server (`agtx serve`), orchestrator agent, `/agtx:oneshot` | `[VERIFIED-BRIDGE]` | https://github.com/fynnfluegge/agtx |
| 2.3 | `hivemind-ai-core/blackboard` — SQLite blackboard CLI/MCP (`bb post/status/log`, `identify/set_status/post_message/register_artifact`) | `[VERIFIED-BRIDGE]` | https://github.com/hivemind-ai-core/blackboard |
| 2.4 | `pants-the-person/cc-mcp` — Cloudflare Workers + DO (WS hibernation + SQLite) + D1/R2 MCP bridge pattern (`/mcp`, `/ws`, CF Access, `enqueue_task`/`get_task_output`) | `[VERIFIED-BRIDGE]` | https://github.com/pants-the-person/cc-mcp |
| 2.5 | `openai/tunnel-client` — Secure MCP Tunnel client for private MCP servers | `[VERIFIED-NATIVE]` | Referenced in OpenAI Help Center (1.5) |
| 2.6 | Zapier AI Actions sunset 2026-05-29 → migrate to `mcp.zapier.com` (MCP). Legacy GPT Actions webhook path is deprecated | `[RESTRICTED / UNSUPPORTED]` (legacy) / `[VERIFIED-BRIDGE]` (MCP path) | https://actions.zapier.com/docs/platform/gpt/ |

## 3. X (Twitter) / Field Reports

| # | Claim | Badge | Source |
|---|-------|-------|--------|
| 3.1 | Dots mobile experience + Codex pinning (Tibo / @thsottiaux, 2026-11-19) — Dot gets own tab; Codex tasks pinnable alongside | `[VERIFIED-BRIDGE]` (UX pattern) | https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus/ (quoting X) |
| 3.2 | Muse launch velocity: 5M US downloads in 22 days vs ChatGPT 56 days (Apptopia via press) — demand signal for Muse handoffs | Context only | https://gmelius.com/blog/meta-muse-wonder-ai |

## 4. Reddit / Community Failure Modes

| # | Claim | Badge | Source |
|---|-------|-------|--------|
| 4.1 | GPT Actions → Zapier/Make/Pipedream webhooks: silent 500s from GPT `web` tool, no logs at receiver; works via curl/Postman. Root cause: OpenAI network/TLS restrictions on JSON-only POSTs, not receiver fault | `[RESTRICTED / UNSUPPORTED]` (direct webhook from GPT) → use MCP bridge instead | https://www.reddit.com/r/zapier/comments/19ejd1y/zapier_webhooks_for_gpts_actions_used_to_work_now/ |
| 4.2 | Community pattern: MCP `readOnlyHint` + write-confirmation discipline; frozen snapshot drift after server tool changes (calls fail until admin refresh) | `[VERIFIED-NATIVE]` behavior, `[VERIFIED-BRIDGE]` mitigation | https://help.openai.com/en/articles/12584461-developer-mode-apps-and-full-mcp-connectors-in-chatgpt-beta |

## 5. Standards Specs

| # | Claim | Badge | Source |
|---|-------|-------|--------|
| 5.1 | MCP 2026-07-28: **stateless core** — no `initialize` handshake, no `Mcp-Session-Id`; version/client/capabilities in `_meta` per request; `server/discover` optional; `Mcp-Method`/`Mcp-Name` headers required; MRTR (`input_required` + `inputResponses`); `ttlMs`/`cacheScope` on list results; auth hardening (RFC 9207 `iss`, CIMD over DCR); Tasks → extension; Roots/Sampling/Logging deprecated (≥12mo) | `[VERIFIED-NATIVE]` | https://blog.modelcontextprotocol.io/posts/2026-07-28/ · https://modelcontextprotocol.io/specification/2026-07-28/basic/index |
| 5.2 | MCP donated to Agentic AI Foundation (AAIF, Linux Foundation) Dec 2025, co-founded Anthropic/Block/OpenAI | `[VERIFIED-NATIVE]` | https://en.wikipedia.org/wiki/Model_Context_Protocol |
| 5.3 | A2A v1.0 (2026-03-12): Agent Card at `/.well-known/agent-card.json` (8 required fields, `supportedInterfaces[]` ordered, JWS-signed per RFC 7515/8785); bindings JSONRPC/gRPC/HTTP+JSON; Task/Message/Part/Artifact state machine; joined AAIF Aug 2026 (150+ orgs) | `[VERIFIED-NATIVE]` | https://agent2agent.info/docs/concepts/agentcard/ · https://www.ultralytics.com/glossary/agent2agent-protocol |
| 5.4 | MCP Apps (SEP-1865): servers ship sandboxed HTML UI via JSON-RPC audit path; Extensions framework (reverse-DNS IDs, independent versioning) | `[VERIFIED-NATIVE]` | https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/ |
| 5.5 | `llms.txt` / `AGENTS.md` / `SKILL.md` portability: Claude Code + Codex + Cursor all read `AGENTS.md`; Skills follow Agent Skills open standard | `[VERIFIED-BRIDGE]` | https://code.claude.com/docs/en/skills · https://code.claude.com/docs/en/memory |

---

## Verification Badge Definitions

- **`[VERIFIED-NATIVE]`** — Officially documented + natively supported by the platform. No workaround needed.
- **`[VERIFIED-BRIDGE]`** — Confirmed working via shared state/middleware (MCP, Gmail/Slack/Drive/GitHub blackboard, Cloudflare Worker relay, Shortcuts/Zapier MCP, webhook relay). Requires setup; document the bridge.
- **`[RESTRICTED / UNSUPPORTED]`** — Blocked by sandbox, auth wall, or ToS. Document *why* + the compliant alternative. Never fabricate endpoints/flags/webhooks.

## What Was *Not* Found (honesty log)

- No public OpenAI doc describes a "ChatGPT Dot" API endpoint, CLI flag, or webhook. Dots integration surface = ChatGPT UI + Plugins/Developer Mode MCP + Responses API `mcp` tool + Codex delegation. Any "Dot API" claim without a doc link should be treated as `[RESTRICTED / UNSUPPORTED]`.
- No native Dot ↔ Grok Bot or Dot ↔ Muse direct agent-to-agent protocol exists. All cross-vendor handoffs are `[VERIFIED-BRIDGE]` via MCP/blackboard/email/GitHub.
- A2A is **not** natively implemented by ChatGPT, Claude Code, Grok, or Muse as of 2026-12-05. A2A cards must be hosted by *your* bridge (Cloudflare Worker) — see Pillar 9.

---

## 6. Commonly Ignored Issues (added 2026-12-05)

| Risk and scope | Source |
|---|---|
| MCP tool poisoning, changed tool definitions, untrusted tool output, scoped credentials and limits of pattern scanning | https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html |
| Session IDs are not authentication; request authorization and exact command review | https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices |
| Tool misuse, privilege, egress, approvals and agent budgets | https://genai.owasp.org/agentic-applications-2026/asi02-tool-misuse-and-exploitation/ |
| Indirect prompt injection, approval boundaries and limits of regex filtering | https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html |
| Anthropic's research system reported approximately 15× chat token use in its data; not a general prediction | https://www.anthropic.com/engineering/multi-agent-research-system |
