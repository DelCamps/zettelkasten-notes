---
date: 2026-12-01
section: AI
importance: Low
kind: paper
source: "Hugging Face blog"
url: https://huggingface.co/blog/ChenhaoCore/research-001-same-market-different-decisions
status: unread
id: 2026-12-01-model-swap-trading-agent
---
2026-12-01 07:16
Tags: #daily-knowledge #ai

---
# Swapping GPT-6.1 Sol for GPT-6.2 Sol in one trading agent cut buy decisions from 20.3% to

DecisionPrint gave both models identical frozen market snapshots for 32 US stocks and saw the newer model almost stop buying; more reasoning effort did not change it, but an explicit decision rule did. It shows a silent model upgrade can change an agent's decisions even when forecasts look similar. Tested on: two OpenAI models in depth (other vendors on one snapshot), 32 stocks, three matched dates, 3,000+ API calls with stock-clustered bootstrap CIs.

## Details

**Caveats**
Single task during one market drawdown; responses repeat the same 32 stocks; buying less is not necessarily worse; cause unknown.

**For your work**
Add decision-level regression tests (action rates, not just accuracy) before swapping models in client agents.

**Method**
- Paper-trading task: BUY, BUY_LATER or NO_BUY per stock plus three probability forecasts, frozen snapshot, no tools
- Follow-ups: reasoning effort, stated risk tolerance, explicit decision rule, synthetic bets, forecast swap, added payoff information, 70 Polymarket questions

**Problem**
Swapping the model inside an agent for a newer version is usually treated as a drop-in upgrade, but its decisions may change.

**Results**
- BUY in 39/192 responses for GPT-6.1 Sol vs 2/192 for GPT-6.2 Sol; difference -19.3 points (CI -31.8 to -7.8)
- High reasoning effort left 6.2 at 1 buy of 64; an explicit rule gave 20 of 64
- Given 6.1's forecasts, 6.1 bought 11/59 and 6.2 bought 0/55; with synthetic positive bets 6.2 allocated in 43/44
- On one snapshot Claude Opus 5.5 bought 61/64 and GPT-6.2 Sol 1/64

**Concepts:** [[Evals and benchmarks]] · [[Frontier models]]
**From:** [[2026-12-01]]

# My notes


---
# References
[Hugging Face blog](https://huggingface.co/blog/ChenhaoCore/research-001-same-market-different-decisions)
