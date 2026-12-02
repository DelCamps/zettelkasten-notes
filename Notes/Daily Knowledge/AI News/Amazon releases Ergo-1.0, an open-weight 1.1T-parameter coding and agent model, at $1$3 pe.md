---
date: 2026-12-02
section: AI
importance: High
kind: news
source: "AWS Bedrock docs"
url: https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html
status: unread
id: 2026-12-02-amazon-ergo-open-weight
---
2026-12-02 07:16
Tags: #daily-knowledge #ai

---
# Amazon releases Ergo-1.0, an open-weight 1.1T-parameter coding and agent model, at $1$3 pe

Amazon released Ergo-1.0 at re:Invent, a mixture-of-experts model with 1.1 trillion total and 55 billion active parameters, a 1M-token context and weights on Hugging Face. On Bedrock it costs $1.00/$3.00 per million input/output tokens, runs at over 400 output tokens per second, and works with Claude Code, Codex, Kiro and OpenCode; in the EU it is only reachable through Global cross-Region inference. Amazon's own coding benchmarks put it near Opus 5.5 on some tests and well behind on others (see Details).

## Details

**Caveats**
Benchmark figures come from Amazon's announcement, not the model card, and most are Amazon's own runs; FMR-Bench is Amazon's internal held-out set. Bedrock price per million tokens: Global $1.00/$3.00, US profile $1.10/$3.30. No in-Region or EU Geo profile, which matters for EU data-residency clients.

**For your work**
A cheap open-weight option to test in client coding-agent and back-office agent pilots on AWS, or self-hosted where data cannot leave; check the Global-only routing for EU data-residency clients.

**Method**
- Mixture-of-experts transformer: 1.1 trillion total, 55 billion active per token; 1M-token context, 128K max output, knowledge cutoff May 2026
- On Bedrock via Responses, Chat Completions, Converse and InvokeModel; structured outputs, prompt caching, batch, Guardrails; works with Claude Code (via LiteLLM proxy), Codex, Kiro and OpenCode
- EU use only through Global cross-Region inference (no in-Region or EU Geo profile); zero data retention on Bedrock
- License: free use, fine-tuning and redistribution; a Model-as-a-Service business with over US$20,000,000 revenue in 12 months needs a separate agreement

**Problem**
Enterprises want a strong US open-weight coding/agent model they can self-host or call cheaply.

**Results**
- Per Amazon's announcement (vendor-run): DeepSWE pass@1: Kimi K3.1 Pro 77.9, Ergo 74.2, Opus 5.5 71.3, GPT-6 Astra 71.2
- AutomationBench-AA: Ergo 70.0 vs Opus 5.5 69.5 (independent leaderboard)
- Terminal-Bench Science 0.1: Ergo 21.3 vs GPT-6 Astra 67.9 and Opus 5.5 61.2
- AI SWE tasks: 14.3 minutes and $1.41 per task vs 21.7 minutes and $1.58 for Kimi K3.1 Pro

**Concepts:** [[Open-weight models]] · [[Model releases and pricing]] · [[AWS]]
**From:** [[2026-12-02]]

# My notes


---
# References
[AWS Bedrock docs](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
