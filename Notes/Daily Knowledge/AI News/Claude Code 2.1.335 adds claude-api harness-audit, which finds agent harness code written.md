---
date: 2026-12-03
section: AI
importance: Med
kind: news
source: "Claude Code changelog"
url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
status: unread
id: 2026-12-03-claude-code-2-1-335
---
2026-12-03 07:16
Tags: #daily-knowledge #ai #update

---
# Claude Code 2.1.335 adds claude-api harness-audit, which finds agent harness code written

Claude Code 2.1.335 adds /claude-api harness-audit, which scans agent code for patterns written for older models (loop limits, sub-agents, context management, injected reminders, session-start code) and proposes fixes as a diff. It also adds 'claude mcp add --web' to register a remote MCP server as a claude.ai connector, and an Interrupt hook event.

## Details

**Caveats**
Changelog only; no data on how well harness-audit's suggestions work.

**For your work**
Run harness-audit on client agent code built on the Claude API before a model upgrade, and use mcp add --web to share a team MCP server with claude.ai users.

**Method**
- /claude-api harness-audit reviews loop limits, sub-agents, context management, injected reminders and session-start code, and outputs a diff
- claude mcp add --web adds a remote MCP server as a claude.ai connector on paid plans
- New Interrupt hook event says whether a person, another session or the system stopped a turn; Tab completion for /model, /effort, /mcp and other commands
- Cloud sessions can load plugins and mods from a repository's .claude/skills

**Problem**
Agent harnesses built around older models' limits often hold back newer models, and MCP servers set up in the terminal were not available in claude.ai.

**Results**
- Dozens of fixes, including MCP servers with five-minute OAuth tokens no longer refreshing before every request (tokens now used for half their lifetime)

**Concepts:** [[Claude]] · [[Coding agents]]
**From:** [[2026-12-03]]

# My notes


---
# References
[Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
