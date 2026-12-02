---
date: 2026-12-02
section: AI
importance: Med
kind: paper
source: "arXiv 2611.41619"
url: https://arxiv.org/abs/2611.41619
status: unread
id: 2026-12-02-model-or-scaffold-irt
---
2026-12-02 07:16
Tags: #daily-knowledge #ai

---
# Model or scaffold Where coding-agent leaderboards cross, the model explains 81-91% of abil

A psychometrics paper fits a cross-classified item response model to public leaderboard results to split coding-agent ability into model, scaffold and model-scaffold pair. Where models and scaffolds were actually run in combination, the model carries 81% to 91% of the variance, the scaffold 5% to 14% and the pair 4% to 5%; a held-out run is predicted from its model and scaffold within 4 to 7 points, and 25 adaptive tasks correlate .98 with the full benchmark. Tested on: 166 SWE-bench Verified runs (111 models, 65 scaffolds) and 143 Terminal-Bench 2.0 runs, plus 160 simulated leaderboards.

## Details

**Caveats**
SWE-bench core has only 35 runs, 10 models and 10 scaffolds, with wide bootstrap intervals (scaffold share .02 to .39). Uses public leaderboard data with inconsistent naming. Agrees with the ShellBench finding already covered.

**For your work**
When choosing a stack for clients, spend effort on model choice first; for internal evals, a 25-task adaptive subset can place a new agent on a known scale cheaply.

**Method**
- Generalized linear mixed model with crossed random effects for model, scaffold and pair, and tasks as items, fitted with lme4 via the R package mirtverse
- Restricts to the 'connected core' where models and scaffolds actually cross, tests additivity by likelihood ratio, and checks held-out prediction and adaptive testing

**Problem**
Leaderboards report one resolve rate per run and cannot say whether a gain comes from the model or the scaffold; earlier analyses disagree on whether the two simply add up.

**Results**
- On all SWE-bench runs, 93 of 111 models appear in a single scaffold, so the naive split (53% model, 38% scaffold) is unreliable
- Terminal-Bench 2.0: 88% model, 8% scaffold, 4% pair on all runs
- Unseen model-scaffold pairs predicted within 7.4 points (SWE-bench) and 4.1 points (Terminal-Bench); additive rule on rates: 13.7 and 12.1
- Additivity is rejected but small: EPAM's agent gave Claude 3.5 Sonnet its best result (53%) and GPT-4o one of its worst (26%)

**Concepts:** [[Evals and benchmarks]] · [[Coding agents]]
**From:** [[2026-12-02]]

# My notes


---
# References
[arXiv 2611.41619](https://arxiv.org/abs/2611.41619)
