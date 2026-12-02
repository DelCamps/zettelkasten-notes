---
date: 2026-12-02
section: AI
importance: Low
kind: news
source: "Claude Code changelog"
url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
status: unread
id: 2026-12-02-claude-code-2-1-334
---
2026-12-02 07:16
Tags: #daily-knowledge #ai #update

---
# Claude Code 2.1.334 adds folder-level REVIEW.md for code-review, model search in model and

Claude Code 2.1.334 lets local /code-review runs follow REVIEW.md files in parent folders, adds a search box to /model when more than 25 models are listed, and adds an Auto-compact window row to /config. It also adds cache-write pricing keys for gateway cost tracking and fixes Code Mode subagents stalling when a script runs over 10 minutes.

## Details

**Caveats**
Mostly fixes; released 1 December on npm.

**For your work**
Use per-folder REVIEW.md in monorepos to give each team its own review rules; update gateway pricing overrides for accurate cache-write cost reports.

**Method**
- /code-review: local reviews also follow REVIEW.md files in folders above a committed change
- /model search matching names and model IDs when the list has more than 25 models; /config shows and changes the auto-compact window size
- modelPricing gains cacheWrite5m, cacheWrite1h and, for Haiku 5.5, longPrompt; gateway pricing.overrides gains matching keys; 'claude gateway --check config' validates configs

**Problem**
Follow-up to 2.1.333's REVIEW.md support and Code Mode fixes.

**Results**
- Fixed subagents in Code Mode failing again in 2.1.333 with 'Agent stalled' after scripts ran more than 10 minutes
- Fixed resuming an unchanged worktree dropping an unpushed commit
- Fixed sessions behind gateways that rewrite API errors getting stuck
- /design-sync now publishes up to 4,080 files, up from 1,024

**Concepts:** [[Claude]] · [[Coding agents]]
**From:** [[2026-12-02]]

# My notes


---
# References
[Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
