---
date: 2026-12-03
section: AI
importance: Med
kind: paper
source: "Mistral blog"
url: https://mistral.ai/news/keyrings-textorca-watermark/
status: unread
id: 2026-12-03-mistral-keyrings-watermark
---
2026-12-03 07:16
Tags: #daily-knowledge #ai

---
# Mistral's Keyrings watermark detects 94.2% of 256-token texts at 0.1% false positives, ver

Mistral published Keyrings, a distortion-free LLM text watermark that keeps repeated answers diverse, and TextOrca, a calibration-free detector with a closed-form p-value, both working under speculative decoding. On its ML4 model at 256 tokens and 0.1% nominal false-positive rate, Keyrings detects 94.2% of watermarked texts against 62.3% for TextSeal-2 and 55.9% for SynthID-Text at matched distortion, while serving at 0.82x stock vLLM throughput. Tested on: 3 models from 2 families (ML4, Qwen3.6-27B, Qwen3.5-9B), 1,000 prompts x 3 key banks per setting, 100-bank false-positive audits, 7 quality and agent benchmarks.

## Details

**Caveats**
Mistral's own evaluation with no independent replication; agentic tests are underpowered (Copula arms sit 6.9-8.3 points below control on Terminal-Bench 4, not significant); detection on Qwen3.6-27B at 256 tokens is weak (24.4-33.2%); English ELI5 prompts only; no standalone paper linked.

**For your work**
Relevant to EU AI Act transparency (marking AI-generated text): watermarking is now practical at serving speed for self-hosted models, but detection of short or low-entropy text remains unreliable, so do not promise clients it can flag every AI-written document.

**Method**
- Keyrings samples each token with Gumbel-max noise from a secret function keyed on the previous 3 tokens; each request draws one of L hidden keyrings of m keys, preserving diversity.
- Optional Copula variant mixes keyed and private noise (correlation 0.95) for more diversity.
- TextOrca scores tokens with -log(1-U), weights them in five probability bins and computes a Gamma-based p-value with Bonferroni correction, needing no calibration.
- A shared-noise relay with block verification keeps the watermark under speculative decoding; guarantees are machine-checked in Lean 4.

**Problem**
Watermarking LLM text should not hurt quality, should keep repeated responses diverse, should control false positives and should survive speculative decoding; existing distortion-free schemes manage these only partly.

**Results**
- ML4, 256 tokens, 0.1% FPR: Keyrings m8/L16 94.2% detection; closest competitor TextSeal-2 + TextOrca 89.5%; SynthID-Text 55.9%, textGrain 51.0%.
- Under DSpark speculative decoding the finalists detect 88.4% / 90.3% / 83.8%, while SynthID-Text drops to 19.5% or less.
- Average false-positive rate over 100 key banks: 0.098% for Keyrings; TextSeal-2's official detector had a worst bank of 5.34%.
- Quality differences on GPQA, MMLU-Pro, HealthBench and IFEval are non-significant; throughput 0.82x stock vLLM versus 0.16x for TextSeal-2.

**Concepts:** [[AI safety]] · [[Inference efficiency]]
**From:** [[2026-12-03]]

# My notes


---
# References
[Mistral blog](https://mistral.ai/news/keyrings-textorca-watermark/)
