---
date: 2026-12-05
section: AI
importance: Low
kind: paper
source: "Google Research blog"
url: https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/
status: unread
id: 2026-12-05-google-commitment-tuning
---
2026-12-05 07:16
Tags: #daily-knowledge #ai

---
# Google's commitment tuning one knob between SFT and RL lets small models learn QA from ans

Google Research describes a loss family where a single 'commitment' parameter q interpolates between RL from verifiable rewards (q=0) and likelihood of the correct answer (q=1), amplifying gradients on examples the model almost never gets right. Its single-stage GARL algorithm trains from question-answer pairs with no rationales or SFT, escaping the cold start where plain GRPO scored zero, and suggests SFT-like high commitment first, then RL-like low commitment. Tested on: 3 models from 2 families (Qwen 3 0.6B and 8B, Gemma 4 E4B), 3 text-QA benchmarks, mostly single runs.

## Details

**Caveats**
Text QA only (FinQA, HotPotQA, MuSiQue); q must be tuned per model and dataset on validation data; most results single runs; underlying paper is arXiv 2604.25907 from April.

**For your work**
If you fine-tune small models on answer-only data, a commitment-style weighting is a way to skip writing rationales; otherwise mainly useful background on why SFT-then-RL works.

**Method**
- Replace the log in cross-entropy with a Tsallis q-logarithm; q sets a per-example gradient scale of roughly success probability to the power -q.
- GARL samples traces from the model and amplifies the RL gradient by that factor; no prompts, rationales or SFT.
- Theory: high q escapes cold start fast but fits noise; low q resists noise but escapes slowly.

**Problem**
Post-training normally needs SFT on annotated reasoning traces before RLVR, without a clear account of why RL stalls without it, and clean traces do not exist in many domains.

**Results**
- Prompt-free GRPO scored zero on all models and benchmarks; GARL escaped at q of about 0.5-0.85 depending on model and dataset.
- At the best q, GARL beat GRPO with prompting and reward shaping on every model and benchmark: majority vote @16 +1.5 to +29.7 points, pass@16 +3.6 to +43.6.
- With 20% noisy labels (FinQA, Qwen 3 0.6B), pass@1 fell 29% at q=1 but at most 3% at q=0.75.

**Concepts:** [[Post-training and RL]]
**From:** [[2026-12-05]]

# My notes


---
# References
[Google Research blog](https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/)
