---
date: 2026-11-30
section: AI
importance: Med
kind: paper
source: "arXiv 2611.33757"
url: https://arxiv.org/abs/2611.33757
status: unread
id: 2026-11-30-transharness-transfer
---
2026-11-30 07:16
Tags: #daily-knowledge #ai

---
# TransHarness harness rules evolved from 300 out-of-distribution trajectories lift three op

TransHarness evolves 'intervention policies' for coding-agent harnesses (a trigger on the execution context plus diagnostic guidance) from success-vs-failure contrasts on the same task, and keeps only policies that survive cross-task replay, so gains carry to new benchmarks instead of overfitting. Evolved on 300 SWE-bench Pro trajectories, it raised every model-harness pair, e.g. Qwen Code +7.9 points on DeepSWE v1.1 and DeepSeek Harness to 95.5% on Terminal-Bench 2.1, while Meta-Harness fell to 69.0 from a 73.2 base under the same transfer. Tested on: 3 open-weight models from 3 families (DeepSeek V4.1 Flash, GLM-5.3 Flash, Qwen3.8-Flash-Next), 2 lightweight and 3 native harnesses, DeepSWE v1.1 (113 tasks) and Terminal-Bench 2.1 (89 tasks), 3 runs each.

## Details

**Caveats**
- Only three runs; per-run gain on DeepSWE ranged 0.0 to 6.2 points.
- Open-weight models only; 'state-of-the-art' compares to public leaderboard entries run in other harnesses.

**For your work**
If you tune agent prompts/harnesses for a client, evolve on tasks distinct from your eval set and keep only selectively triggered rules; broad edits tend to break runs that already worked.

**Method**
- Contrast successful and failed runs of the same task to write policies: an execution-context trigger plus a check or correction to inject.
- Cross-task replay and an independent semantic selection step keep policies that intervene selectively and rely on current-task evidence.
- Evolve on a separate 300-trajectory set from SWE-bench Pro, then test on unseen benchmarks with model, tools and limits fixed.

**Problem**
Automatic harness optimization often tunes to the benchmark it evolves on, so gains vanish on new tasks.

**Results**
- DeepSWE v1.1: DeepSeek Mini-SWE 73.2 to 76.4; Qwen Code 55.8 to 63.7; GLM Mini-SWE 63.4 to 67.3.
- Terminal-Bench 2.1: DeepSeek Harness 89.9 to 95.5; GLM Terminus 2 77.5 to 82.0.
- Same transfer, DeepSeek Mini-SWE: Meta-Harness 69.0, Self-Harness 73.5, RRSI 73.5, TransHarness 76.4.

**Concepts:** [[Coding agents]] · [[Agents]] · [[Evals and benchmarks]]
**From:** [[2026-11-30]]

# My notes


---
# References
[arXiv 2611.33757](https://arxiv.org/abs/2611.33757)
