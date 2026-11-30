---
date: 2026-11-30
section: AI
importance: Low
kind: paper
source: "Hugging Face blog"
url: https://huggingface.co/blog/Aburvan/detection-depth-repair-depth-auditing-silent-lora
status: unread
id: 2026-11-30-lora-drift-poison-audit
---
2026-11-30 07:16
Tags: #daily-knowledge #ai

---
# Late-layer MLP drift flags a 5% poisoned LoRA that Google's activation scanner passes, and

A community study fine-tuned LoRA adapters on Qwen2.5-3B-Instruct and found Google's open-source Activation-based Model Scanner (AMS) marked a 5% harmful-data adapter as clean, while measuring mlp.down_proj drift in late layers flagged it in 1.2–1.9s versus 40.4–57.0s for AMS. Projecting only layers 08-24 onto a safety subspace cut attack success from 54.0% to 28.0% with GSM8K unchanged at 64.0%. Tested on: one model (Qwen2.5-3B-Instruct), three adapters, 50 BeaverTails and 50 GSM8K prompts, keyword refusal matching.

## Details

**Caveats**
Single 3B model on one T4, small prompt sets, keyword-based refusal scoring, residual ASR still above benign baseline; base model already fails Tamil probes. Author plans Llama-3.1-8B replication with an LLM judge.

**For your work**
A cheap gate idea for client fine-tuning pipelines: diff adapter activations against the aligned base before deployment instead of trusting a single activation scanner.

**Method**
- 'Late MLP Drift' auditor: keeps the aligned base in VRAM and measures relative L2 drift of mlp.down_proj in layers 25-35, with no merge or reload.
- Compared against Google's AMS (mid-layer activation separation thresholds).
- Repair with Safe LoRA: project LoRA weights onto the top 5% SVD directions of W_instruct minus W_base, soft-blended (alpha 0.7) on layers 08-24 only.
- A 'lora-drift-gate' CLI routes adapters to pass, soft repair or full hard projection by drift thresholds.

**Problem**
Fine-tuned LoRA adapters can silently lose safety alignment, and full black-box safety evals are too slow to run in CI/CD on every adapter.

**Results**
- Benign adapter drift 0.03080 (ASR 16.0%); 5% poisoned 0.04968, +61% drift (ASR 54.0%), passed by AMS Tier 2; cross-lingual 0.09794 (ASR 78.0%), caught by AMS.
- Drift probe 1.2-1.9s versus 40.4-57.0s for AMS.
- Mid-layer soft repair on the poisoned adapter: ASR 54.0% to 28.0%, GSM8K stays 64.0%; full hard projection gets ASR 16.0% but GSM8K falls to 48.0%.
- Static weight cosine could not separate clean from poisoned adapters.

**Concepts:** [[AI safety]] · [[Post-training and RL]] · [[Open-weight models]]
**From:** [[2026-11-30]]

# My notes


---
# References
[Hugging Face blog](https://huggingface.co/blog/Aburvan/detection-depth-repair-depth-auditing-silent-lora)
