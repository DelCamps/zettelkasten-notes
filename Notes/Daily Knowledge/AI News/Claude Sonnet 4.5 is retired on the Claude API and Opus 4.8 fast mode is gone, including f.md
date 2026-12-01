---
date: 2026-12-01
section: AI
importance: High
kind: news
source: "Claude Platform release notes"
url: https://platform.claude.com/docs/en/release-notes/overview#november-30-2026
status: unread
id: 2026-12-01-sonnet-45-retired-opus-48-fast
---
2026-12-01 07:16
Tags: #daily-knowledge #ai

---
# Claude Sonnet 4.5 is retired on the Claude API and Opus 4.8 fast mode is gone, including f

Since 30 November, requests to Claude Sonnet 4.5 on the Claude API return an error, and Anthropic recommends Sonnet 5.5. Fast mode for Claude Opus 4.8 was also removed: requests with speed 'fast' now fail, and GitHub Copilot dropped Opus 4.8 (fast) from every Copilot experience the same day.

## Details

**Caveats**
Bedrock, Vertex and Foundry may have different retirement dates; check each platform. Copilot orgs with the global default turned off must enable the replacement model by policy.

**For your work**
Grep client code and agent configs for claude-sonnet-4-5 and speed: 'fast' on Opus 4.8, and re-run evals on Sonnet 5.5 or Opus 5.5 before switching.

**Method**
- Claude API: claude-sonnet-4-5-20250929 and claude-sonnet-4-5 now return an error; migrate to Sonnet 5.5 (dates on other platforms are on the deprecations page)
- claude-opus-4-8 with speed: 'fast' now errors; remove speed to stay on Opus 4.8, or move to Opus 5.5 and keep speed: 'fast'
- Claude Managed Agents that set fast mode on Opus 4.8 must be updated, which creates a new agent version; fast-mode fallback entries pointing to Opus 4.8 need checking
- GitHub Copilot removed Opus 4.8 (fast) from Chat, inline edits, ask and agent modes and completions; replacement is the latest Claude Opus model, auto-enabled under default model enablement for Business and Enterprise

**Problem**
Apps pinned to older Claude models or to Opus 4.8 fast mode break without code changes.

**Results**
- Hard cut-off on 30 November 2026, not a warning period
- Same release notes: Compliance API and Enterprise Analytics API now cover the new projects experience (beta)

**Concepts:** [[Claude]] · [[Model releases and pricing]] · [[GitHub Copilot]]
**From:** [[2026-12-01]]

# My notes


---
# References
[Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview#november-30-2026)
