---
date: 2026-12-02
section: AI
importance: Med
kind: paper
source: "Hugging Face blog"
url: https://huggingface.co/blog/philren/benchsaas-v10-what-8850-live-erp-crm-agent-runs-re
status: unread
id: 2026-12-02-benchsaas-erp-crm-agents
---
2026-12-02 07:16
Tags: #daily-knowledge #ai

---
# BenchSaaS in 8,850 live ERPCRM agent runs, all 165 silent database errors came from runs w

A benchmark from the HAP low-code vendor ran 10 LLMs at three reasoning levels on 100 tasks over a live 40-table business database, grading both the chat answer and the database afterwards. Average solve rate was 90.25%, led by Gemini 3.8 Flash at 97.94%, but multi-table document creation fell to 76.99% and cost per run varied 134x. Tested on: 10 LLMs from many families (Gemini, Kimi, DeepSeek, GLM, Qwen, Claude, GPT, MiniMax) x 3 reasoning tiers, 3 runs each, one vendor platform.

## Details

**Caveats**
Written by the benchmark's creators on their own platform; only 100 of 500 tasks sampled; authors warn narrow rank gaps are within judge variance.

**For your work**
Grade ERP/CRM agents on the database state after the run, not the chat reply; route simple back-office tasks to cheap models that already clear 90%.

**Method**
- Two connected apps (Procurement & Sales, Finance) with 40 tables and 18,014 records, restored between write runs
- 100 tasks from a 500-task pool: 60 read-only, 40 write or refusal; 10 LLMs x Low/Mid/High tiers x 3 runs
- Gate 1 checks the chat answer; Gate 2 inspects the post-run database snapshot with programmatic checks and an independent judge

**Problem**
Common benchmarks test isolated code or QA, not whether an agent wired into live business software finishes multi-step work without silently corrupting records.

**Results**
- 7,987 of 8,850 valid runs passed (90.25%); top: Gemini 3.8 Flash Mid 97.94%, Kimi K3.1 Pro High 96.99%, DeepSeek V4 Pro Mid 96.96%; Claude Sonnet 5.5 Low 92.62%
- All 165 Gate-2 failures had passed Gate 1: 58 empty required fields or relations, 47 wrong or swapped values, 33 replies contradicting the database
- Hardest task (draft purchase requisition) passed in only 44.32% of configurations; Finance averaged 86.56% vs CRM 95.31%
- Mean cost ¥0.7111 per run, from ¥0.0241 (GPT-6-Luna Low) to ¥3.2358 (Claude Sonnet 5.5 High); more reasoning hurt MiniMax M3.1 Flash (79.79% to 76.41%)

**Concepts:** [[Evals and benchmarks]] · [[Agents]]
**From:** [[2026-12-02]]

# My notes


---
# References
[Hugging Face blog](https://huggingface.co/blog/philren/benchsaas-v10-what-8850-live-erp-crm-agent-runs-re)
