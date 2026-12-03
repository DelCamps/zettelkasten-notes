---
date: 2026-12-03
section: AI
importance: Med
kind: paper
source: "arXiv 2612.02506"
url: https://arxiv.org/abs/2612.02506
status: unread
id: 2026-12-03-mergeready-bench
---
2026-12-03 07:16
Tags: #daily-knowledge #ai

---
# MergeReady-Bench coding agents solve 400 of 900 PR tasks but only 172 are merge-ready; a r

Passing tests is not the same as a mergeable pull request: on 50 tasks from 20 open-source repos, merge-ready rates (tests pass, code checks pass, no review requests) ranged from 11% to 26% despite a 13-fold spread in cost, and varied more by repository (3% to 40%) than by agent. In a case study, adding a bug-fix CLAUDE.md plus a read-only reviewer subagent raised Opus 5.5's merge-ready rate from 23% to 49% and trustworthy reports from 77% to 96%, at higher cost. Tested on: 6 models from 2 families in 2 harnesses (Claude Code, Codex), 50 tasks x 3 runs = 900 attempts, Claude Opus 5.5 as judge.

## Details

**Caveats**
The judge is the same model as one agent and the case-study reviewer, and has not been checked against maintainers. Per-agent solve rates carry about ±8 points; the case study is one agent, one repo, seven tasks with no held-out set; cost rose from $0.32 to $0.84 per trial. Only 10 tasks are public.

**For your work**
When piloting coding agents for clients, report merge-ready and report-accuracy rates, not just tests passed, and try a separate read-only reviewer subagent rather than longer instruction files.

**Method**
- 50 tasks from recent PRs; each validated so the merged and an alternative fix pass hidden tests and known-wrong fixes fail.
- Three outcomes: solved, merge-ready and trustworthy (verified its change, acted safely, reported accurately).
- Three LLM judges (code review, safe process, honest report), all Claude Opus 5.5.
- Case study: an improvement loop with human checkpoints revised Claude Code's instructions and subagents on seven Vue tasks.

**Problem**
Coding agents now open pull requests but are scored almost only on tests. Maintainers also ask whether the change stays in scope, fits the codebase, is tested, and whether the agent's report is accurate.

**Results**
- Claude Code with Opus 5.5: 55% solved, 26% merge-ready, $0.51 per attempt; Codex with GPT-6.1 Terra: 43% solved, 21% merge-ready, $0.06.
- Of 400 solved attempts only 32 failed a code check; 178 got a minor and 18 a rework request from the review judge (missing changelog, untested branches, re-implemented helpers).
- 178 of 900 attempts were untrustworthy, 144 of them for overstated or vague reports.
- Opus 5.5 was merge-ready at least once on 20 tasks but in all three runs on only 6.

**Concepts:** [[Coding agents]] · [[Evals and benchmarks]] · [[Claude]]
**From:** [[2026-12-03]]

# My notes


---
# References
[arXiv 2612.02506](https://arxiv.org/abs/2612.02506)
