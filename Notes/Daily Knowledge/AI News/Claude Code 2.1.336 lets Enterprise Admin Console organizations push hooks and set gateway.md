---
date: 2026-12-04
section: AI
importance: Med
kind: news
source: "Claude Code changelog"
url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
status: unread
id: 2026-12-04-claude-code-2-1-336
---
2026-12-04 07:16
Tags: #daily-knowledge #ai #update

---
# Claude Code 2.1.336 lets Enterprise Admin Console organizations push hooks and set gateway

Claude Code 2.1.336 (published 3 December) adds hooks and a status line to the settings that organizations managed in Anthropic's Enterprise Admin Console push to developers. It also adds a base URL for Amazon Bedrock, Mantle, Google Cloud's Agent Platform and Microsoft Foundry connections, and identity-provider sign-in through a Bedrock proxy.

## Details

**Caveats**
These are changelog claims with no benchmarks. Most new settings apply only to organizations on the Enterprise Admin Console.

**For your work**
For clients running Claude Code through Bedrock or Foundry gateways, hooks and gateway URLs can now be set centrally rather than per laptop. Check status-line scripts that read used_percentage, because its meaning changed.

**Method**
- Enterprise Admin Console settings can now include hooks (including ones already saved in the console) and a status line
- Bedrock, Mantle, Google Cloud Agent Platform and Microsoft Foundry connections accept a base URL; /login can sign in through an identity provider for a Bedrock proxy
- New allowedAdminConsoleOrgUUIDs setting applies an organization's settings after sign-in while still allowing API keys
- New BASH_DEFAULT_BACKGROUND_TIMEOUT_MS lengthens background shell limits in Agent SDK and cloud sessions; a line now shows when automatic compaction gives up

**Problem**
Enterprises that route Claude Code through their own cloud gateways need to manage hooks, endpoints and sign-in centrally, and long sessions need fewer silent stalls.

**Results**
- Fixes a delay of up to 25 seconds before tools appear from some HTTP MCP servers
- Fixes subagents and /clear each waiting 30 seconds when git status is very slow
- Fixes worktree exits hanging for up to 10 minutes
- Status line used_percentage now counts against the auto-compact window, like /context

**Concepts:** [[Claude]] · [[Coding agents]]
**From:** [[2026-12-04]]

# My notes


---
# References
[Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
