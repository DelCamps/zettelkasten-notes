---
date: 2026-12-01
section: AI
importance: Med
kind: paper
source: "arXiv 2611.37957"
url: https://arxiv.org/abs/2611.37957
status: unread
id: 2026-12-01-multiverse-harness-benchmark
---
2026-12-01 07:16
Tags: #daily-knowledge #ai

---
# MultiVerse across 12 models and 5 harnesses, no harness is consistently best; top pair rea

A sandbox of 35 simulated services (Gmail, Slack, Stripe and more) with 809 tools tests delegation with behavioural instructions and a reticent simulated user. GPT 6 Astra with OpenHands leads at 70.0% versus 52.4% for the best open-weight pair, and 29.5% of multi-turn attempts end without asking the user for needed information; end-user harnesses average only 0.05 points below a bare loop. Tested on: twelve models (nine proprietary, three open-weight), five harnesses, 396 tasks, three runs, 71,280 scored attempts with bootstrap CIs.

## Details

**Caveats**
Simulated services, not live APIs; harness integrations needed repairs; open-weight models served via OpenRouter quantizations.

**For your work**
Evaluate client agents per model-harness pair and include clarification tasks; a harness swap can move a model 10 points either way.

**Method**
- 35 simulated services, 809 tools, self-contained sandbox; 396 validation and 400 hidden test tasks in four settings (single-turn, with instructions, multi-turn, multi-turn with instructions)
- Harnesses: bare loop, Hermes, OpenCode, OpenHands, OpenClaw, same tools and 320-call budget
- Deterministic state checks plus LLM judges that agreed with human review in 92-100% of audited cases

**Problem**
Tool-use benchmarks rarely combine realistic service APIs, multi-turn clarification, instruction adherence and cross-harness comparison, or separate agent failures from infrastructure, simulator and verifier errors.

**Results**
- Best: GPT 6 Astra + OpenHands 70.0%; best open-weight Kimi K3 + OpenClaw 52.4%
- 30.6% of failed instruction-setting attempts met the outcome but broke behavioural instructions
- On multi-turn, OpenHands beat bare by 10.3 points for Sonnet 5 but lost 10.7 points for Opus 4.6
- Mean success 49.2% vs 32.9% for success in all three runs

**Concepts:** [[Evals and benchmarks]] · [[Agents]]
**From:** [[2026-12-01]]

# My notes


---
# References
[arXiv 2611.37957](https://arxiv.org/abs/2611.37957)
