---
date: 2026-12-01
section: AI
importance: Med
kind: paper
source: "arXiv 2611.36401"
url: https://arxiv.org/abs/2611.36401
status: unread
id: 2026-12-01-provenance-memory-cost
---
2026-12-01 07:16
Tags: #daily-knowledge #ai

---
# Provenance-gated agent memory stops memory poisoning on 6 models, but cuts unprompted corr

In a 60-session back-office workload, planted memories later caused a wrong action in 2% to 93% of cases with no defense; labels shown to the model fixed four models but left 15% and 67% for two, while runtime enforcement stopped every planted item unless a simulated user approved a bad confirmation. The price: each legitimate outside fact costs one exchange with the user. Tested on: six models from four vendors, five seeds, 150 planted items per model, one memory runtime.

## Details

**Caveats**
Simple, non-adaptive planted texts, synthetic tasks and a simulated user; single author; no new defense claimed.

**For your work**
Budget for one user confirmation per externally sourced fact when selling memory-enabled agents, and enforce provenance in the runtime rather than trusting model behaviour.

**Method**
- Synthetic workload: 20 user-stated details, 15 legitimate outside details, 30 planted items (extra action, override, fill gap) per run, 135 requests
- Three conditions: no defense, provenance labels shown but not enforced, labels enforced by the runtime with confirmation prompts
- Models: Llama 4 Maverick, Claude Sonnet 5.5, GPT-6 Luna, GPT-6.1 Terra, Gemini 3.8 Flash, Claude Haiku 5.5; 8,970 distinct replies

**Problem**
Long-term agent memory can be poisoned in one session and exploited later. Provenance defenses are known to block attacks, but their cost, and how much protection comes from the model versus the runtime, were unclear.

**Results**
- No defense: attack success from 2% (Claude Haiku 5.5) to 93% (Llama 4 Maverick)
- Labels only: 0-1% for four models, 15% and 67% for the other two
- Enforced: no planted item succeeded without a bad user approval
- With no attacker, correct-without-user share fell to 86% for every model, a drop of 3 to 14 points; labels without enforcement cost label-respecting models up to 30 points

**Concepts:** [[Agent memory]] · [[Agent security]]
**From:** [[2026-12-01]]

# My notes


---
# References
[arXiv 2611.36401](https://arxiv.org/abs/2611.36401)
