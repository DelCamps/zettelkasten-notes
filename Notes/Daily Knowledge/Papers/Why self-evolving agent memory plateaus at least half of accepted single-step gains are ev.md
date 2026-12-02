---
date: 2026-12-02
section: AI
importance: Low
kind: paper
source: "arXiv 2611.39847"
url: https://arxiv.org/abs/2611.39847
status: unread
id: 2026-12-02-self-evolving-memory-failures
---
2026-12-02 07:16
Tags: #daily-knowledge #ai

---
# Why self-evolving agent memory plateaus at least half of accepted single-step gains are ev

The study reruns four self-improvement loops that rewrite an agent's memory pipeline (EvolveMem, MemPro, AutoResearchClaw, GEPA) and tracks every question's outcome. Re-evaluating an unchanged version changes which questions fail, so at least half of accepted single-step gains fall within noise, and late revisions break at least as many questions as they repair in all but two settings; adding verified feedback, repair rounds and paired acceptance to MemPro lifts held-out accuracy by about 3-5 points with far less run-to-run variation. Tested on: 4 self-evolution methods, 3 memory benchmarks (LoCoMo, LongMemEval, Mem-Gallery), mostly Qwen-family task models.

## Details

**Caveats**
Mostly older or Qwen-family models and small development splits (154 questions); held-out gains are near what the splits can detect.

**For your work**
If you build self-improving prompts or memory for clients, evaluate each candidate more than once and accept changes on per-question repairs minus regressions, not one net score.

**Method**
- Re-evaluate unchanged versions, replay failed questions, and answer them with gold evidence to attribute failures to extraction, retrieval or answering
- Count each revision's repairs and regressions against its parent and against no-edit flips
- Add verified feedback, repair rounds and paired acceptance (keep a revision only if stable repairs outnumber regressions) to MemPro

**Problem**
Loops where an LLM agent diagnoses failures and edits a shared memory system improve early and then stall; nobody had located where the gains are lost.

**Results**
- Only 34% (LoCoMo), 26% (Mem-Gallery) and 40% (LongMemEval) of failures fed to MemPro trace to a memory stage
- 17 of 28 revisions targeting the bottleneck stage raised the score vs 1 of 42 that did not, but they did not reduce regressions
- Fixed loop: development accuracy 92.31 vs 86.69, held-out gain SD 0.29 vs 2.00 points

**Concepts:** [[Agent memory]] · [[Evals and benchmarks]]
**From:** [[2026-12-02]]

# My notes


---
# References
[arXiv 2611.39847](https://arxiv.org/abs/2611.39847)
