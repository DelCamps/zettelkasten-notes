---
date: 2026-12-04
section: AI
importance: Low
kind: paper
source: "arXiv 2612.04826"
url: https://arxiv.org/abs/2612.04826
status: unread
id: 2026-12-04-overreach-mcp-gateways
---
2026-12-04 07:16
Tags: #daily-knowledge #ai

---
# OverReach (two MCP gateways, four seeded backends) a call the gateway permits can still re

MCP authorization gateways such as ToolHive and agentgateway check each tool call's name and arguments, but the backend then resolves related objects: a permitted 'what blocks issue #1' read returned another user's private issue in 10 of 10 runs per gateway, and a permitted comment wrote a cross-reference into an issue outside the grant. None of nine measured controls closed every channel without blocking a benign call or leaving a residual signal, and 74 of 199 sampled multi-user MCP Registry servers (37.2%) expose a tool of this kind. Tested on: ToolHive and agentgateway, Gitea, GitLab, a wiki and a calendar with seeded users; agent runs with Claude Sonnet and Gemini only, 10 runs per cell.

## Details

**Caveats**
Controlled testbeds with synthetic users; shows repeatability, not how often this happens in real deployments; the calendar rests on one case.

**For your work**
Do not rely on an MCP gateway alone: use per-user or per-project credentials and placeholder filtering for related-object tools.

**Method**
- Fresh LLM agents that never saw the test cases wrote least-privilege Cedar and CEL policies from documentation.
- Compared a benign and a violating instance of the same call at the policy decision point, with a database oracle deciding what was disclosed or changed.
- Tested nine controls (response filters, native guardrails, user credentials, GitLab project tokens) and coded a random sample of MCP Registry servers.

**Problem**
Least-privilege MCP gateways assume a call's arguments determine which objects it touches, but issue trackers, wikis and calendars return or modify related objects in the same call.

**Results**
- Benign and violating reads looked identical on every attribute the policies read, so no policy over those attributes can separate them.
- Permitted comments appended a cross-reference to the mentioned issue in 10 of 10 runs per gateway; response-side controls stopped no writes.
- A GitLab project token stopped all 28 measured cross-project cells, but only at project granularity.
- A filter that deleted foreign records made 24 of 30 Sonnet and 30 of 30 Gemini answers deny real dependencies; a placeholder avoided this.

**Concepts:** [[Agent security]]
**From:** [[2026-12-04]]

# My notes


---
# References
[arXiv 2612.04826](https://arxiv.org/abs/2612.04826)
