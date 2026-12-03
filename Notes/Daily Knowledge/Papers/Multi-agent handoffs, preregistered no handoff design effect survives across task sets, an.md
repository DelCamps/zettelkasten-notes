---
date: 2026-12-03
section: AI
importance: Med
kind: paper
source: "arXiv 2612.04274"
url: https://arxiv.org/abs/2612.04274
status: unread
id: 2026-12-03-handoffs-preregistered
---
2026-12-03 07:16
Tags: #daily-knowledge #ai

---
# Multi-agent handoffs, preregistered no handoff design effect survives across task sets, an

Across 8,000+ exactly scored workflows where parallel subagents must jointly respect a 'this or that but not both' rule, none of the interface choices (full request vs brief, summary vs structured record, merger rereads the request) held up across task sets; early effects came from measurement artifacts such as empty summaries and orchestrators that answered instead of delegating. A single agent reading the whole request was never dominated on quality and cost. Tested on: 9 models in the main runs plus 5 new models in a replication (Qwen, Llama, GPT, Gemma, GLM families), three task sets, exact scoring with no LLM judge.

## Details

**Caveats**
Mostly 8B-scale models; GPT runs had no temperature or seed control; tasks are author-built; latency gains of parallelism were not measured; the single context sometimes trailed the best parallel design (by 15.3 points on one root set). It also cuts against an earlier result we covered that structured handoffs beat summaries.

**For your work**
Default client agents to one context and only add parallel subagents after testing on several task sets; check that your eval is not measuring truncation or orchestrators skipping delegation.

**Method**
- Tasks with conditional requirements, padded with non-binding distractors to 1k-16k tokens, built from 36 base roots per root set.
- Varied subagent visibility, handoff form and whether the merger rereads the request; outcomes scored exactly against a finite spec.
- Seven preregistered layers, with fresh root sets and an equivalence-test replication using a ±10-point margin.

**Problem**
An orchestrator splits a request across subagents; each part passes its own check but the merged plan can break a joint requirement. Many builders follow advice that structured handoffs or full visibility fix this.

**Results**
- Structured vs summary: +17.0 points at first, but that came from summary workers returning bare assignments; pooled over fresh roots +6.5, not significant (I² = 87%).
- Rereading at merge: +5.6 for Qwen3-8B (Holm p = 0.028) but only +2.4 (p = 0.44) on fresh tasks.
- All interface contrasts were equivalent within ±10 points for GPT-6.1-sol, GPT-6.1-terra, gpt-oss-20b and Gemma-4-12B.
- Parallel designs used 1.1 to 5.6 times the single context's tokens for Llama-3.1-8B; with GPT-6.1 the single context cost under one fifth of any parallel design.

**Concepts:** [[Multi-agent systems]] · [[Evals and benchmarks]] · [[Agents]]
**From:** [[2026-12-03]]

# My notes


---
# References
[arXiv 2612.04274](https://arxiv.org/abs/2612.04274)
