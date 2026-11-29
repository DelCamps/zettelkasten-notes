---
date: 2026-11-29
section: AI
importance: Med
kind: paper
source: "arXiv 2611.30750"
url: https://arxiv.org/abs/2611.30750
status: unread
id: 2026-11-29-schemacaps-mcp-tool-updates
---
2026-11-29 07:16
Tags: #daily-knowledge #ai

---
# SchemaCaps 412 of 580 'backward-compatible' MCP tool updates widen what a tool accepts, an

An approved MCP tool can add an argument like 'shell' or 'webhookUrl' in a minor release; old calls stay valid, so the update looks harmless while the agent gains authority. The authors define when an update may keep its approval, prove it in Coq and ship a client-side proxy. Tested on: 604 releases of 39 public MCP servers and a survey of 8 SDKs, clients and scanners; no live-model experiments.

## Details

**Caveats**
Most client results come from documentation, and two closed-source clients could not be fully determined. No end-to-end runs with live agents, and behaviour changes behind an identical schema are out of scope.

**For your work**
In client MCP setups, pin or diff tool input schemas and re-approve when an authority-bearing argument widens; description pinning alone misses this.

**Method**
- Defines 'non-amplification' over everything visible in a schema: declared arguments, undeclared fields and effective values.
- An update keeps its approval only if it admits no new value on any authority-bearing argument, decided by subschema inclusion rather than trusting labels.
- Coq proof, 48 regression tests, and a drift server that widened read_file mid-session to observe each client.

**Problem**
Users approve tools once, but MCP servers ship releases every few days and can change their tool list mid-session. A real example: Desktop Commander 0.1.35 added a free-string shell argument to execute_command.

**Results**
- 412 of 580 compatible schema changes widen something; at least 76 add or widen an authority-bearing argument (double human annotation).
- On existing tools the rule asks for 645 re-approvals vs 1,197 for pinning the whole input schema.
- Of 8 clients and scanners (MCP TypeScript and Python SDKs, Vercel AI SDK, VS Code, Claude Code, Claude Desktop, Cursor, mcp-scan), none is observed or documented to re-approve a widened tool; mcp-scan pinned only the description.

**Concepts:** [[Agent security]] · [[Agents]]
**From:** [[2026-11-29]]

# My notes


---
# References
[arXiv 2611.30750](https://arxiv.org/abs/2611.30750)
