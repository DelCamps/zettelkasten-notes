---
date: 2026-12-01
section: AI
importance: Med
kind: news
source: "Claude Code changelog"
url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
status: unread
id: 2026-12-01-claude-code-2-1-333
---
2026-12-01 07:16
Tags: #daily-knowledge #ai #update

---
# Claude Code 2.1.333 makes code-review follow a repo's REVIEW.md, lets Claude stop one work

Claude Code 2.1.333 adds REVIEW.md support to local /code-review, the ability to stop one running workflow agent while others continue, and a spend_limit_reached error code on gateway 429s. It also fixes several hangs (slow git status, token counting, silent MCP streams) and a Linux memory blow-up.

## Details

**Caveats**
Most additions are for mod authors; mod tests comparing next.origin exactly need the new fields.

**For your work**
Add a REVIEW.md to client repos to standardise Claude reviews, and handle spend_limit_reached in gateway-based deployments.

**Method**
- /code-review now follows the root REVIEW.md on the repository's default branch
- Claude can stop one agent of a workflow while the others continue
- Gateway: error.details.error_code: spend_limit_reached on a user's 429
- Large mod (plugin) API expansion: model streaming, JSON-schema completions, compare-and-set file and store writes, session load/branch/rewind events, OpenTelemetry plugin events

**Problem**
Teams want consistent review rules, finer control over multi-agent workflows, and fewer silent stalls in long or headless runs.

**Results**
- First prompt, subagents and -p no longer wait up to 10 minutes on a stalled git status; they continue after 30 seconds
- HTTP MCP tool calls no longer hang up to 5 minutes when a stream closes without an answer
- asyncRewake hooks stop after 8 consecutive wakes instead of looping forever
- Fixed gigabytes of memory growth and 100% CPU on Linux during builds that churn files

**Concepts:** [[Claude]] · [[Coding agents]]
**From:** [[2026-12-01]]

# My notes


---
# References
[Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
