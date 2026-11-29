---
date: 2026-11-29
section: AI
importance: Med
kind: paper
source: "arXiv 2611.33402"
url: https://arxiv.org/abs/2611.33402
status: unread
id: 2026-11-29-partial-routing-delegation
---
2026-11-29 07:16
Tags: #daily-knowledge #ai

---
# Partial Routing profiling past runs tells a lead agent which subtasks to hand to a cheap w

Both models first solve the same tasks alone; an LLM tags recurring subtasks, a judge scores each model on them, and a knob turns the quality and cost gaps into a plain-text delegate, conditional or keep list in the lead's prompt. No training is needed, and it beats the lead alone and task-level routers. Tested on: 4 lead and worker pairs (GLM, OpenAI, Kimi and DeepSeek models), 2 benchmarks, 2 harnesses; few tasks (10 apps, 23 terminal tasks).

## Details

**Caveats**
Few tasks, and the second pairs ran once without baselines. Coding and CLI workloads only, tiers come from an LLM judge not checked against humans, and delegation is slow: median 69 minutes vs 14 for the lead alone on Terminal-Bench.

**For your work**
A cheap, training-free cost-control recipe for client agents: profile a dozen tasks with both models, then put a human-editable tier list in the lead prompt, force-keeping sensitive subtasks such as auth.

**Method**
- Offline: solo rollouts of lead and worker; an annotator induces recurring subtasks and a judge scores quality (0-10) and cost per subtask.
- A risk knob δ weighs savings against quality loss to produce delegate, conditional and keep tiers; coordination always stays with the lead.
- Online: the lead gets the tier list and a delegation tool and briefs fresh workers itself.
- Ablation: the subtask plan alone, with no worker.

**Problem**
Routing a whole task to one model wastes money because a single agentic task mixes easy and hard subtasks. Unguided subagents, as in Claude Code, leave the decision of what to delegate entirely to the lead model.

**Results**
- ViBench, 10 held-out apps: 78.5 at $0.67 per build vs 70.2 for GLM 5.2 alone.
- Unguided delegation gained 5.3 points; the hindsight oracle router reached at most 71.0 and the Jev router 60.5.
- Terminal-Bench 4.0, 23 held-out tasks: pass rate 54% to 61% at $1.19 vs $1.17 per task; the plan alone reached 58.7% at 16% lower cost.
- Sol leading Luna on ViBench scores 88.2 at 37% of Sol's cost.

**Concepts:** [[Agents]] · [[Multi-agent systems]] · [[Inference efficiency]]
**From:** [[2026-11-29]]

# My notes


---
# References
[arXiv 2611.33402](https://arxiv.org/abs/2611.33402)
