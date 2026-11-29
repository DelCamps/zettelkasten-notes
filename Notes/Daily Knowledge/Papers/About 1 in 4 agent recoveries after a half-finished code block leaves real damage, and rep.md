---
date: 2026-11-29
section: AI
importance: Med
kind: paper
source: "arXiv 2611.31554"
url: https://arxiv.org/abs/2611.31554
status: unread
id: 2026-11-29-agent-recovery-harm
---
2026-11-29 07:16
Tags: #daily-knowledge #ai

---
# About 1 in 4 agent recoveries after a half-finished code block leaves real damage, and rep

Replaying real AppWorld runs where an agent's code block failed after some writes had gone through, the authors estimate 24.6% of recoveries cause a task violation; a third of the harm is deletions or wrong first writes that neither duplicate detectors nor model-supplied idempotency keys can catch. Tested on: 200 sampled episodes from 10 models on 1 benchmark, mostly its shopping app; idempotency pilot on 1 local model.

## Details

**Caveats**
One simulated benchmark; gpt-oss-20b supplies 77 of the 143 confirmed episodes and only 9 use 2026 models. Labels are LLM-made with one human reviewer, and the pilot is tiny.

**For your work**
For agents with write access, let the runtime own operation identity, stage a block's writes until it succeeds, and check the end state against the task; do not rely on monitors that only look for repeated calls.

**Method**
- Found blocks in 13,988 AppWorld runs that failed after at least one write; in 70.6% of them the agent re-issued writes.
- Database snapshots before the block, after it and at run end; two LLM annotators plus an author audit (κ=0.63) labelled duplication, destruction and wrong changes.
- Compared two repeat-based detectors and two sources of operation identity: model-supplied ids and ids derived from call content.

**Problem**
Code-executing agents issue several writes per block with no transaction. When a block throws partway, the agent rewrites and reruns it. Earlier work measured duplicates only under injected faults, not in natural failures.

**Results**
- 145 of 200 candidates were real partial executions; 30 of 143 determinable ones were followed by harmful recovery (weighted 24.6%, interval 15.6-34.4), and 49 of 51 harmful continuations were never repaired.
- The repeated-API detector had recall 0.75 on duplicates but 0.41 on all harm, and 0.15 on 2025-26 models.
- Model-supplied idempotency ids did not detectably reduce harm, because the model invents a new id for the same operation.
- Content-derived keys would have covered 14-18 of the 30 harmful recoveries but blocked 250-254 needed writes.

**Concepts:** [[Agents]] · [[Evals and benchmarks]] · [[Coding agents]]
**From:** [[2026-11-29]]

# My notes


---
# References
[arXiv 2611.31554](https://arxiv.org/abs/2611.31554)
