---
date: 2026-12-04
section: AI
importance: Med
kind: news
source: "Hugging Face blog"
url: https://huggingface.co/blog/qwen4
status: unread
id: 2026-12-04-qwen4-35b-a3b
---
2026-12-04 07:16
Tags: #daily-knowledge #ai

---
# Qwen4-35B-A3B an Apache-2.0 multimodal MoE with about 3B active parameters and a 1M-token

Alibaba's Qwen team has released Qwen4-35B-A3B, a 256-expert mixture-of-experts model that takes text, image and video input, with a 1M-token native context, under Apache-2.0. Hugging Face says it is comparable to the much larger Qwen 3.8 Flash Next and better on some tasks, and it ships day-0 in llama.cpp, vLLM, SGLang and MLX.

## Details

**Caveats**
No benchmark numbers are given as text, so check the comparison yourself. The blog says about 3.8B active parameters while the model card says 3B.

**For your work**
A strong candidate for on-premises or laptop RAG and agent prototypes where data cannot leave the client, with a permissive licence. Run your own evals before relying on it.

**Method**
- Mixture-of-experts with 256 routed experts; each token uses eight routed experts plus a shared expert
- Model card: '35B with 3B activated, plus 20B n-gram embedding and 2B MTP' (57B parameters in BF16); the per-layer n-gram embeddings can be offloaded to SSD with oMLX
- Released as BF16, FP8, oMLX and GGUF (Q4_K_M, Q6_K, Q8_0) checkpoints, with a TRL GRPO fine-tuning recipe

**Problem**
Teams that need private or on-device deployment want long-context multimodal models that run on a single machine.

**Results**
- With llama.cpp and multi-token-prediction speculative decoding (3 draft tokens), generation was 22% faster on an Apple M5 with the Q4 quant
- Benchmarks listed include Terminal Bench 4.1, AA-Briefcase v1.1 and APEX-Agents v1.1, but scores appear only as an image
- In Hugging Face's small RL example on a 12-task cyber-defence set, the base model scored 4/12 and the best adapter 6/12

**Concepts:** [[Open-weight models]] · [[Model releases and pricing]]
**From:** [[2026-12-04]]

# My notes


---
# References
[Hugging Face blog](https://huggingface.co/blog/qwen4)
