---
date: 2026-11-29
section: AI
importance: Low
kind: paper
source: "Hugging Face blog (community)"
url: https://huggingface.co/blog/sanmonga22/glm-5-3-flash-trainium2-nki-megakernels
status: unread
id: 2026-11-29-glm-trainium2-megakernels
---
2026-11-29 07:16
Tags: #daily-knowledge #ai

---
# One Trainium2 box serves a 320B MoE to 32 coding agents at $0.021 per request with hand-wr

The authors rewrote GLM-5.3-Flash's decode as one NKI kernel per layer and added a host-memory prefix cache; a million-token prompt reaches first token in 190.8 s vs 1,651.7 s published for Kiln. Tested on: GLM-5.3-Flash only, one trn2.48xlarge, self-run coding-agent traces with one run per point.

## Details

**Caveats**
Not official benchmark results and no GPU baseline; about 95% of counted tokens are cached input. The approximate sparse attention changed the top token at 3 of 448 positions and no task-accuracy eval was run.

**For your work**
A concrete cost-per-agent-request figure for self-hosting coding-agent backends, and evidence that prefix caching matters more than raw FLOPs for agent traffic.

**Method**
- NKI 'layer megakernels' for the attention block, the fused sparse-attention layer with in-kernel collectives and the MoE feed-forward.
- Two serving instances per box, each tensor-parallel across 32 logical cores.
- A prefix cache with a host-memory tier, faster prefix matching and new prefill chunk sizes.

**Problem**
Coding-agent traffic means long, mostly cached prompts, subagents and users waiting on each answer. At batch 8 a decode step took 24.2 ms, about 4x its memory-bandwidth floor, and no agent-serving results on Trainium had been published.

**Results**
- Decode step at batch 8 fell from 32.2 ms to 24.2 ms.
- Million-token first token in 190.8 s vs 1,651.7 s for Kiln v0.2.0; a cached follow-up took 1.84 s.
- 32 agents at batch 12: 28.9 requests per minute and $0.021 per request at $35.76 per hour.
- Against Kiln on the same box, an 8K prompt reaches first token in 1.46 s vs 7.33 s.

**Concepts:** [[Inference efficiency]] · [[Open-weight models]] · [[Coding agents]]
**From:** [[2026-11-29]]

# My notes


---
# References
[Hugging Face blog (community)](https://huggingface.co/blog/sanmonga22/glm-5-3-flash-trainium2-nki-megakernels)
