---
date: 2026-11-29
section: AI
importance: Med
kind: paper
source: "arXiv 2611.30190"
url: https://arxiv.org/abs/2611.30190
status: unread
id: 2026-11-29-judgment-rules-web-agent-evals
---
2026-11-29 07:16
Tags: #daily-knowledge #ai

---
# Same runs, different gaps changing how an LLM judge is asked shrinks one web agent's lead

On fixed, saved web-agent runs, asking the judge 'does the record support success?' instead of 'did it probably succeed?' erases most of one agent's reported lead, and calibrating each agent's score separately can make the estimated gap worse. The fix: label both agents on the same sampled tasks and estimate the difference directly. Tested on: 300 shared tasks from 4 web benchmarks, runs from 4 agent systems, 3 judges.

## Details

**Caveats**
Older agent runs from a fixed release and one dataset. The effect varies by judge and is smaller and less certain with Sonnet and Kimi.

**For your work**
When a judge says prompt or agent A beats B on a client eval, define success as 'supported by the record', keep the evidence, and hand-label a few dozen paired tasks to estimate the gap rather than comparing two judged scores.

**Method**
- Compared a prediction rule, a certification rule and a three-state rule (supported success, supported failure, unresolved) on the same runs.
- Added archived source evidence to show how missing links can hide or invent an advantage.
- Prediction-powered, regression-based estimation of the gap from 50 labelled task pairs.

**Problem**
Agent papers and vendor pitches report success-rate gains measured by LLM judges, but little attention goes to whether the difference itself is well estimated.

**Results**
- With the Astra judge on final screenshots, certification cuts Claude's lead over Qwen from 8.33 to 1.33 points; the three-state rule gives a reduction of 6.83 (interval 3.33-10.50).
- Human labels and benchmark rewards imply very different leads, so the reference must be stated.
- Regression on the same 50 labelled pairs cuts error by 16.9-36.9% vs direct paired sampling across all ten judge settings.

**Concepts:** [[Evals and benchmarks]] · [[Agents]]
**From:** [[2026-11-29]]

# My notes


---
# References
[arXiv 2611.30190](https://arxiv.org/abs/2611.30190)
