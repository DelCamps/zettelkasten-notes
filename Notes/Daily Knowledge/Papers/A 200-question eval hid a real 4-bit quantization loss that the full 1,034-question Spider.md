---
date: 2026-11-30
section: AI
importance: Low
kind: paper
source: "Hugging Face blog"
url: https://huggingface.co/blog/ZuhalSicim/4-bit-loss-200-questions-could-not-see
status: unread
id: 2026-11-30-4bit-loss-200-questions
---
2026-11-30 07:16
Tags: #daily-knowledge #ai

---
# A 200-question eval hid a real 4-bit quantization loss that the full 1,034-question Spider

On a 200-question SQL test, q4_k_m looked as good as f16 for Qwen2.5-Coder-1.5B-Instruct, but on all 1,034 Spider dev questions it dropped from 62.6% to 59.4% execution accuracy, a significant loss (paired sign test p 0.00045), while q8_0 matched f16. The author argues small eval sets should report 'cannot tell', not 'ship', and uses a paired test on disagreeing questions with a 1-point allowance. Tested on: one model (Qwen2.5-Coder-1.5B-Instruct), four llama.cpp GGUF precisions, one dataset (Spider dev), CPU only.

## Details

**Caveats**
One small model, one English dataset likely seen in training; execution accuracy can credit wrong queries; memory numbers from a single run on a shared machine. Hobbyist community post, not peer reviewed.

**For your work**
A ready-made sign-off recipe for client quantization or model-swap decisions: paired tests on disagreements, a stated tolerance, and a 'cannot tell' verdict when the eval set is too small.

**Method**
- Ran f16, q8_0, q5_k_m and q4_k_m GGUF builds in llama.cpp on 2 vCPUs, greedy decoding, max 256 tokens.
- Scored execution accuracy on all 1,034 Spider dev questions over 20 SQLite databases.
- Used paired sign tests only on questions where a build and f16 disagree, plus resampling to estimate how often a 200-question run would detect the loss.
- Decision rule: f16 is the release, 1-point allowance, verdicts ship / hold / cannot tell.

**Problem**
Teams often sign off a quantized model because a small regression set shows 'no significant loss', which really only means no loss above several points.

**Results**
- 200 questions: q4_k_m 114 vs f16 118 correct, 9 lost and 5 gained, p = 0.424 (looks fine).
- Full set: f16 647 (62.6%), q8_0 646 (62.5%, p = 1.000), q5_k_m 653 (63.2%, p = 0.392), q4_k_m 614 (59.4%, 59 lost / 26 gained, p = 0.00045).
- A 200-question run caught the q4_k_m loss in about 27% of resamples versus about 94% for the full set.
- Side findings: q4_k_m peaked at 2.03 GB RAM vs 1.56 GB for q5_k_m (llama.cpp repacks weights on load), and its answers changed with question order.

**Concepts:** [[Evals and benchmarks]] · [[Inference efficiency]] · [[Open-weight models]]
**From:** [[2026-11-30]]

# My notes


---
# References
[Hugging Face blog](https://huggingface.co/blog/ZuhalSicim/4-bit-loss-200-questions-could-not-see)
