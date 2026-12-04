---
date: 2026-12-04
section: AI
importance: Med
kind: paper
source: "arXiv 2612.04464"
url: https://arxiv.org/abs/2612.04464
status: unread
id: 2026-12-04-orgworld-workday-bench
---
2026-12-04 07:16
Tags: #daily-knowledge #ai

---
# ORGWorld across 18 models, only Claude Fable 5.2 (69.6%) and Gemini 4 Carbon (55.4%) compl

ORGWorld drops an agent into 56 simulated company workdays with nine business systems, a handbook and 15 scripted colleagues; a day passes only if every responsibility is done and no forbidden action or unrequested record change occurs. Claude Fable 5.2 solves 69.6% at $7.40 per workday, Gemini 4 Carbon 55.4%, and 13 of 18 models stay below 20%, including Claude Opus 5.5 at 19.6%. Tested on: 18 models from 10 families, one minimal agent loop (Hermes and CUGA spot checks on a few models), one run per environment.

## Details

**Caveats**
Colleagues follow fixed scripts; one run per model per environment; English only; one minimal harness for the main results.

**For your work**
When piloting back-office agents, test with interleaved work, unrequested-change checks and forbidden actions, not single tasks.

**Method**
- 56 environments, each a nine-hour simulated workday with CRM, accounting and other systems, 106 tools and a company handbook.
- Two concurrent tracks: incoming requests whose procedures must be found in the handbook, and a cross-department project only colleagues can execute, due to the CEO by 18:00.
- Programmatic checks for required outcomes, forbidden actions (for example leaking confidential data or editing records on 'Hold') and timing.

**Problem**
Agent benchmarks mostly test single, well-specified tasks, not whether an agent can run a full day of office work that includes unannounced obligations, deadlines and colleagues.

**Results**
- Fable 5.2 69.6%, Gemini 4 Carbon 55.4%, Kimi-K3.1-Pro 48.2% (best open-weight); GPT-6.2 Astra 23.2% at $1.72 per workday.
- Unannounced updates and due dates cause 40.8% of assistance-track failures; fewer than 3.5% of tool calls error.
- Adding the project lowered the assistance pass rate from 42.2% to 30.6% (six models, three runs each).

**Concepts:** [[Agents]] · [[Evals and benchmarks]]
**From:** [[2026-12-04]]

# My notes


---
# References
[arXiv 2612.04464](https://arxiv.org/abs/2612.04464)
