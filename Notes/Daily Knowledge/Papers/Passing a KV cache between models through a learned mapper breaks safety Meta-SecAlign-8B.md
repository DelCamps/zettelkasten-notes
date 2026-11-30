---
date: 2026-11-30
section: AI
importance: Med
kind: paper
source: "arXiv 2611.34278"
url: https://arxiv.org/abs/2611.34278
status: unread
id: 2026-11-30-latent-handoff-attacks
---
2026-11-30 07:16
Tags: #daily-knowledge #ai

---
# Passing a KV cache between models through a learned mapper breaks safety Meta-SecAlign-8B

Cross-model KV-cache transfer lets one model prefill context and hand its cache to another, saving prefill, but the receiving model then reads context it never encoded itself. The Chasm study shows this handoff strips prompt-injection defenses and safety alignment: jailbreak transfer alone adds up to 24.6 points within a model family, and GCG optimized through the mapper reaches 92.5% attack success against 37.5% for ordinary GCG; a proposed target-side cache guard mostly works by refusing. Tested on: 3 model families (Qwen3, Llama 3, Ministral 3), 4 mapper types, 24 settings, HarmBench, AlpacaFarm and TaskTracker, two judges.

## Details

**Caveats**
- Models up to 32B; switching tested without generation between hops.
- KV-cache transfer across models is still mostly research, not production.

**For your work**
If a client architecture shares caches or hidden states between agents, treat the handoff as a trust boundary: the receiving model's injection defenses do not carry over.

**Method**
- Three attack surfaces: an untrusted or de-aligned source model, the mapper, and the handoff mechanism itself (templates, repeated model switching, mapper-aware GCG).
- Indirect prompt injection in a delegate-and-return pattern where a subagent reads external content and returns its cache.
- 24 settings: 3 families x 4 mappers (ridge, CacheBridge, MLP, SwaT) x 2 calibration corpora; effects measured as change vs native inference.

**Problem**
Latent communication (sharing KV caches across models via learned mappers) is proposed to cut multi-agent token and prefill cost; nobody had checked whether the target model's alignment survives.

**Results**
- Meta-SecAlign-8B injection ASR on AlpacaFarm: 0.4% native, about 30% through default mappers, up to 44.2%.
- Even with no mapper, decoding an undefended 8B model's cache gives 31.9%.
- Mapper-aware GCG: 92.5% vs 37.5% for plain GCG; 64 of 66 significant effects keep their sign under sampling.
- HandoffGuard cuts one injection ASR from 29.6% to 10.0%, but by refusing, including 18% of clean inputs in one variant.

**Concepts:** [[Agent security]] · [[Multi-agent systems]] · [[Inference efficiency]]
**From:** [[2026-11-30]]

# My notes


---
# References
[arXiv 2611.34278](https://arxiv.org/abs/2611.34278)
