---
date: 2026-11-30
section: AI
importance: Low
kind: paper
source: "arXiv 2611.33639"
url: https://arxiv.org/abs/2611.33639
status: unread
id: 2026-11-30-claude-reviewer-effort
---
2026-11-30 07:16
Tags: #daily-knowledge #ai

---
# Claude 5.5 as a code-review gate (one model family) higher effort catches more wrong patch

Opus 5.5 (preregistered), Sonnet 5.5 and Haiku 5.5 reviewed 90 agent-written SWE-bench Verified patches at low, medium and high effort; 55 were wrong by stronger tests. High effort accepted fewer wrong patches than low (false success .45 vs .67 for Opus, .51 vs .78 for Haiku), Opus at medium was non-inferior to high at 20% less cost, and Haiku at high cost about 8% as much per review as Opus at medium. Tested on: 3 Claude 5.5 models (one family), 90 Django patches, 3 effort levels, one review prompt, about $50.69 of API spend.

## Details

**Caveats**
- Single family and repo; for 32 of 55 wrong patches the issue may not require what the failing test checks, and without them the accuracy hypotheses fail.

**For your work**
Do not sell an LLM reviewer as a merge gate on its own; use high effort and pair it with stronger tests.

**Method**
- Preregistered on OSF: H1 high beats low, H2 medium within 15 points of high, H3 medium at least 30% cheaper.
- Patches pass SWE-bench tests but are labelled with strengthened SWE-ABS tests (55 wrong, 35 correct).
- Fresh pinned containers, $4 cap and 60-minute timeout per review; 270 reviews per model.

**Problem**
Teams add AI reviewers to gate agent-written code; reasoning effort trades cost for diligence, but how much is needed?

**Results**
- False success high vs low: Opus .45 vs .67, Sonnet .49 vs .65, Haiku .51 vs .78 (supported for Opus and Haiku).
- Opus medium vs high difference .018, 95% CI [-.065, .108]; cost 20% lower, short of the preregistered 30%.
- Sonnet and Haiku medium were 39% and 51% cheaper than high but not shown non-inferior.

**Concepts:** [[Coding agents]] · [[Claude]] · [[Evals and benchmarks]]
**From:** [[2026-11-30]]

# My notes


---
# References
[arXiv 2611.33639](https://arxiv.org/abs/2611.33639)
