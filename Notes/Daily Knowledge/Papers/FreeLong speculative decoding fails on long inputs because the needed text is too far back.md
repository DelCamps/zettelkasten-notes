---
date: 2026-12-03
section: AI
importance: Med
kind: paper
source: "arXiv 2612.03576"
url: https://arxiv.org/abs/2612.03576
status: unread
id: 2026-12-03-freelong-spec-decoding
---
2026-12-03 07:16
Tags: #daily-knowledge #ai

---
# FreeLong speculative decoding fails on long inputs because the needed text is too far back

Drafters such as EAGLE-3 and DFlash lose acceptance on long prompts mainly because the text they need lies beyond the distance they saw in training, not because the input is long. FreeLong, a training-free method, uses the target model's own attention to pick the relevant sentences and gives the drafter only those plus the 512 most recent tokens, raising accepted tokens per step 1.8-2.6x on RULER and 1.2-2.6x on AgentLongBench at 32K and 128K. Tested on: ten released drafters (EAGLE-3, DFlash, DSpark) for Qwen3, Qwen3.5, Qwen3.6 and Llama-3.1 targets, one H100, batch size one, SGLang.

## Details

**Caveats**
Speed was measured one request at a time on one H100; batched serving gains are not shown. Only open Qwen and Llama targets; no comparison with MagicDec, TriForce or LongSpec.

**For your work**
Relevant if you self-host open models for long-context agent or RAG workloads with speculative decoding; for API-only projects, little direct use.

**Method**
- Shows a 'proximity law': acceptance holds while the needed text lies within the drafter's effective range and falls once it lies farther back.
- Four retrieval heads from one target layer score input sentences using queries from the 8 most recent output tokens, reusing keys the target already computes.
- The drafter reads a ~2K working set: top sentences in original order plus the 512 most recent tokens; the target still verifies every token, so output is unchanged.

**Problem**
Speculative decoding speeds up serving, but drafter acceptance drops sharply on the long contexts typical of agents and RAG, even when the target model handles them well.

**Results**
- Qwen3-4B with DFlash on RULER at 32K: acceptance from 1.67 to 4.03 tokens per step, vs 1.96 for Windowed and 2.41 for SpecExtend.
- Qwen3.5-9B with DFlash on AgentLongBench at 128K: 5.42 to 7.48.
- In SGLang: 1.6-5.5x faster than the target alone on RULER and 2.0-6.6x on AgentLongBench; 1.2-2.3x faster than the original drafters.
- Code tasks: 1.3-2.3x higher acceptance on SWE-bench and 1.6-2.8x on LoCoDiff.

**Concepts:** [[Inference efficiency]] · [[Open-weight models]]
**From:** [[2026-12-03]]

# My notes


---
# References
[arXiv 2612.03576](https://arxiv.org/abs/2612.03576)
