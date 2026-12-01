---
date: 2026-12-01
section: AI
importance: Low
kind: paper
source: "arXiv 2611.37071"
url: https://arxiv.org/abs/2611.37071
status: unread
id: 2026-12-01-defensecomposer-ipi-stacking
---
2026-12-01 07:16
Tags: #daily-knowledge #ai

---
# Stacking prompt-injection defenses a four-defense stack hits 0.0% ASR but completes only 5

DefenseComposer runs 13 indirect-prompt-injection defenses in one agent loop and measures 66 ordered stacks: deeper stacks often break benign work without beating lighter ones, and 79% of audited failures in the four-defense stack come from defense interactions. Distilled composition rules let Codex repair unseen stacks, raising attacked task completion by 15.3% with 0.0% observed ASR. Tested on: 26,222 AgentDojo and DTap trajectories, mainly Gemini-2.5-Flash, with stack ordering checked on Qwen-Max and DeepSeek-V4-Pro.

## Details

**Caveats**
Primary matrix uses one agent model; cross-model checks cover four variants with 40 benign and 240 attacked runs each.

**For your work**
When layering guardrails for a client agent, measure benign completion for each ordered stack, not only ASR; two well-chosen defenses can beat four.

**Method**
- 13 runtime defenses in a common harness; 66 ordered variants on AgentDojo (18,480 runs) plus DTap checks
- Compare inputs and outputs at defense handoffs to diagnose failures; derive ten composition rules from manual repairs plus one stack-selection rule
- Codex with GPT-6-Astra applies the rules to six unseen two-defense stacks

**Problem**
Production agents layer several prompt-injection defenses, but each is designed and evaluated alone; a low attack success rate can simply mean the agent stopped working.

**Results**
- Te3+Cl2+Ac1+Cl1: 0.0% ASR, 5.0% benign completion; Te4+Tr1: 0.4% ASR, 77.5% benign at 0.60 baseline tokens
- Under adaptive attacks both stacks reach 8.0% ASR
- 30 of 38 failures (79%) are interaction failures: information loss, incompatible order, over-broad scope; handoff repairs lift the deep stack from 5.0% to 35.0%
- Rules raise benign completion from 85.4% to 100.0% on unseen stacks

**Concepts:** [[Agent security]] · [[Evals and benchmarks]]
**From:** [[2026-12-01]]

# My notes


---
# References
[arXiv 2611.37071](https://arxiv.org/abs/2611.37071)
