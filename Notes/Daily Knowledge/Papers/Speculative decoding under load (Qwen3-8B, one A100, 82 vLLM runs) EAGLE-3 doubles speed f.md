---
date: 2026-12-04
section: AI
importance: Low
kind: paper
source: "Hugging Face blog"
url: https://huggingface.co/blog/ZuhalSicim/speculative-decoding-under-load-a100
status: unread
id: 2026-12-04-spec-decoding-under-load
---
2026-12-04 07:16
Tags: #daily-knowledge #ai

---
# Speculative decoding under load (Qwen3-8B, one A100, 82 vLLM runs) EAGLE-3 doubles speed f

In 82 vLLM runs, the drafter with the highest acceptance rate (Qwen3-0.6B, 3.22 tokens per step) slowed every run to 0.39-0.94x of baseline, while an EAGLE-3 head gave 2.03x at one request and fell to 0.94x at 128. FP8 weights make EAGLE-3 stop paying off earlier, at about 50 requests in flight. Tested on: one model family (Qwen3-8B BF16/FP8), three drafters, one A100 GPU, Spider and MT-Bench prompts, one author.

## Details

**Caveats**
Single author, one model family and one GPU; crossover points are approximate and specific to this vLLM version and hardware. The weak draft-model result depends on its cost of three full draft passes per step.

**For your work**
When sizing self-hosted open-model serving for clients, tune speculative decoding to expected concurrency rather than switching it on everywhere, and benchmark at production load, not single-user latency.

**Method**
- vLLM 0.33.0 on one A100-40GB: 64 core runs plus 18 targeted sweeps, 0 failed requests.
- Qwen3-8B in BF16 and FP8 with three drafters: Qwen3-0.6B, an EAGLE-3 head and prompt n-gram lookup, at 1, 8, 32 and 128 concurrent requests.
- Workloads: all 1,034 Spider SQL prompts and 80 MT-Bench first turns, greedy decoding; a batch-invariant mode was tested for determinism.

**Problem**
Speculative decoding speeds up single requests, but under concurrent load the GPU becomes compute-bound and rejected draft tokens waste work. The author asks at what concurrency each drafter stops helping and whether it changes greedy outputs.

**Results**
- EAGLE-3 (k=3) on MT-Bench: 154 vs 76 tok/s at one request (2.03x), 1.59x at 32, 0.94x at 128; crossover about 112 in flight.
- Draft length matters: k=5 drops below baseline around 48 in flight, while k=1 still beats baseline at 128 (5,011 vs 4,722 tok/s).
- N-gram lookup: 1.19x at one request, 0.55x at 128.
- With batch-invariant mode, EAGLE-3 matched the baseline token for token on 1,034 of 1,034 Spider prompts and stayed 1.56x faster at 8 requests.

**Concepts:** [[Inference efficiency]] · [[Open-weight models]]
**From:** [[2026-12-04]]

# My notes


---
# References
[Hugging Face blog](https://huggingface.co/blog/ZuhalSicim/speculative-decoding-under-load-a100)
