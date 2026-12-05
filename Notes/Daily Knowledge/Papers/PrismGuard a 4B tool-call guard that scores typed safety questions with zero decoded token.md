---
date: 2026-12-05
section: AI
importance: Med
kind: paper
source: "arXiv 2612.06137"
url: https://arxiv.org/abs/2612.06137
status: unread
id: 2026-12-05-prismguard-runtime-guard
---
2026-12-05 07:16
Tags: #daily-knowledge #ai

---
# PrismGuard a 4B tool-call guard that scores typed safety questions with zero decoded token

Instead of a monitor that reads the whole transcript and writes a verdict, PrismGuard keeps a compact state (user intent and restrictions, plus source-tagged observations) and has a small classifier answer typed safety questions about each pending tool call in one forward pass; deterministic rules turn the signals into block/allow, so operators can tune strictness or add questions without retraining. Tested on: Qwen-based 4B guard, 4 offline action-safety benchmarks plus PrivacyLens, closed-loop AgentDojo and AgentDyn with 2 host agents (Qwen3.6-35B-A3B, Spark X2.6-4B); no repeated runs or intervals reported.

## Details

**Caveats**
No seeds or intervals; host agents are two small open models; adaptive attacks on the State Tracker untested; code only on acceptance.

**For your work**
The structured-state plus typed-questions design is a cheap pattern for your own tool-call guards; keep user restrictions in a separate pinned field rather than a truncated transcript.

**Method**
- State Tracker (Qwen3-4B-Instruct) incrementally summarises confirmed history into verdict-free Task Intent and Execution Environment fields, keeping pending tool arguments literal.
- Signal Guard (Qwen3.5-4B + LoRA) scores all answer options to typed safety questions in parallel.
- Deterministic rules combine signals; new domains get new questions, not retraining.

**Problem**
Runtime monitors for tool-using agents lose early user constraints when transcripts grow or get truncated, raise false alarms, and decode slow verdicts that hardcode one blocking policy.

**Results**
- Offline F1 up to 91.02% (TS-Bench); more than 10.6 F1 points ahead of ShadowMem and StepGuard on multi-step STAC attacks.
- State compression vs fixed truncation cut false positives by up to 22.95 points (STAC 26.23% to 3.28%).
- Closed loop: AgentDojo attack success 36.58% to 8.26% with 89.41% benign utility; AgentDyn 36.36% to 15.19%.
- Guard wait about 138.7 ms, but state compression adds 5.76-7.94 s per check.

**Concepts:** [[Agent security]] · [[Agents]]
**From:** [[2026-12-05]]

# My notes


---
# References
[arXiv 2612.06137](https://arxiv.org/abs/2612.06137)
