---
date: 2026-12-05
section: AI
importance: Med
kind: paper
source: "arXiv 2612.00254"
url: https://arxiv.org/abs/2612.00254
status: unread
id: 2026-12-05-defense-eval-audit
---
2026-12-05 07:16
Tags: #daily-knowledge #ai

---
# Audit of 198 jailbreak and prompt-injection defense papers most test only static attacks,

Coding 217 papers on 24 reporting fields, the authors find defenses are mostly judged against fixed attack sets (63-96% depending on sample), with LLM-judge success rarely validated (10-32%) and repeated runs reported in 22-26%; highly cited papers are no better on these points than a random sample. In three deployment scenarios, at most 27% of applicable papers report everything needed, and the paper proposes a nine-item reporting checklist. Tested on: 217 papers in three samples (110 highly cited arXiv, 82 random arXiv, 25 Scopus-only), LLM-coded with one-author verification.

## Details

**Caveats**
Reports what papers say, not what they did; non-blind single-person verification; hand-coded check agreed on only 22 of 48 fields for two papers; group differences confounded with publication year.

**For your work**
Use the nine-item checklist when assessing a vendor's or paper's prompt-injection defense claims, and insist on adaptive attacks, benign-refusal cost and repeated runs before adopting one.

**Method**
- One search of arXiv and Scopus; census of arXiv papers with 100+ citations plus random samples of other arXiv and Scopus-only papers.
- A Claude Fable 5.2 agent coded 24 fields per paper with supporting quotes, Opus 5.5 reviewed (changed 4.3%), and one author verified every code (accepted 99.0%).
- Checked completeness against three deployment scenarios.

**Problem**
Prompt-injection and jailbreak defenses are compared by attack success rates that mean little without knowing the attacker, attacks, judge and variance behind them.

**Results**
- Static attacks only: 63% / 68% / 96% (highly cited / arXiv random / Scopus-only); defense-aware attack: 16% / 11% / 0%.
- Judge validated: 32% / 32% / 10%; repeated runs: 26% / 22% / 25%.
- Benign refusals measured in 46-52%; task utility in 29-65%; inference cost in 25-54%.
- Checklist: attacker, adaptive attacks, benign cost, stacked defenses, model versions, judge validation, uncertainty, inference cost, release.

**Concepts:** [[Agent security]] · [[Evals and benchmarks]]
**From:** [[2026-12-05]]

# My notes


---
# References
[arXiv 2612.00254](https://arxiv.org/abs/2612.00254)
