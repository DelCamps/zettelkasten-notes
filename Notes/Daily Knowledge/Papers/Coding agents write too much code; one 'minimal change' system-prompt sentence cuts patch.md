---
date: 2026-12-04
section: AI
importance: Med
kind: paper
source: "arXiv 2612.04613"
url: https://arxiv.org/abs/2612.04613
status: unread
id: 2026-12-04-over-engineering-prompt
---
2026-12-04 07:16
Tags: #daily-knowledge #ai

---
# Coding agents write too much code; one 'minimal change' system-prompt sentence cuts patch

Amazon researchers measured how much bigger agent patches are than the human fix on SWE-bench Verified: median 0.67x to 8.20x depending on the agent, and patches near the reference size (1-1.5x) resolved at 59.6% vs 34.8% for those above 10x. A short constraint telling the agent to make the minimal change and not add tests, docs, type annotations, error handling or refactoring cut over-engineering by 40% and input tokens by up to 42%, with no significant change in pooled resolution. Tested on: 14 models from 7 providers, SWE-bench Verified, Multilingual and Pro, one six-tool scaffold (plus SWE-agent with one model), one run per cell.

## Details

**Caveats**
OES measures distance from one reference fix, not whether a reviewer would merge the patch; the main scaffold has no shell and a 20-call budget; single runs at temperature 0; only issue-fixing tasks.

**For your work**
Add the minimality sentence to client coding-agent prompts where review cost matters, and check per model that resolution does not drop.

**Method**
- Defined an Over-Engineering Score (OES): agent patch size and location versus the reference fix.
- Analyzed 6,790 agent-task pairs from 14 public SWE-bench Verified agents.
- Added a three-sentence 'CRITICAL BEHAVIORAL CONSTRAINT: Make the MINIMAL change...' to the system prompt and compared paired runs on all 500 Verified tasks, plus Multilingual and Pro, with a sentence ablation.

**Problem**
Pass/fail scores treat a two-line fix and a 17-line fix with unrequested docs and tests the same, yet every extra line must be reviewed and maintained.

**Results**
- Mean OES fell 40% (95% CI 29-50%) for 13 of 14 models; median per-model drop 43%.
- Most of the cut is unrequested test code: excluding test files the drop is 14%.
- Input tokens per task fell for 13 of 14 models, by up to 42%.
- Pooled resolution changed by 0.6 points (not significant); GPT-5.4 regressed and Sonnet 4.6 improved; on SWE-agent one model rose from 50.0% to 62.6%.

**Concepts:** [[Coding agents]] · [[Evals and benchmarks]]
**From:** [[2026-12-04]]

# My notes


---
# References
[arXiv 2612.04613](https://arxiv.org/abs/2612.04613)
