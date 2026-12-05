---
date: 2026-12-05
section: AI
importance: Med
kind: news
source: "Claude Code changelog"
url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
status: unread
id: 2026-12-05-claude-code-2-1-337
---
2026-12-05 07:16
Tags: #daily-knowledge #ai #update

---
# Claude Code 2.1.337 runs skills in the background, installs plugins straight from a git ad

Claude Code 2.1.337 (published 4 December) lets a running skill move to the background in Desktop, cloud and Remote Control sessions, adds /plugin install from a git address, and passes a built_in flag for Claude Desktop's own MCP servers to hooks. It also fixes dozens of bugs, including /code-review skipping some REVIEW.md rules.

## Details

**Caveats**
Mostly a stability release; background skills are not available on Bedrock, Vertex or Foundry.

**For your work**
If you write security hooks for client Claude Code rollouts, use the new built_in flag to apply stricter rules to Desktop's command-running servers; upgrade if your team relies on large REVIEW.md files.

**Method**
- 'Run in background' for a running skill in Desktop, cloud and Remote Control sessions (not on third-party providers); background: false in a skill's frontmatter keeps it in the conversation
- /plugin install accepts git@, https:// or owner/repo addresses and makes the plugin usable right away
- Hooks now receive built_in in MCP server details; Desktop sets it on its own servers, some of which run commands or control the computer

**Problem**
Long skills blocked the conversation, installing plugins from a repository took extra steps, and security hooks could not tell Claude Desktop's own powerful MCP servers from third-party ones.

**Results**
- Fixes /code-review skipping REVIEW.md rules past 150,000 bytes or in folders with brackets
- Fixes refused messages after /login to an Enterprise Admin Console organization's Bedrock proxy, and launches failing on old tool names in --allowedTools (regression in 2.1.333)
- Fixes a case where Claude refused to send emails or invites through MCP tools that contained the user's email address and an SEC link

**Concepts:** [[Claude]] · [[Coding agents]]
**From:** [[2026-12-05]]

# My notes


---
# References
[Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
