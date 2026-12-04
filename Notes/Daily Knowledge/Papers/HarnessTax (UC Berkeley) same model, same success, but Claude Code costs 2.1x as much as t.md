---
date: 2026-12-04
section: AI
importance: High
kind: paper
source: "arXiv 2612.05657"
url: https://arxiv.org/abs/2612.05657
status: unread
id: 2026-12-04-harnesstax-cost
---
2026-12-04 07:16
Tags: #daily-knowledge #ai

---
# HarnessTax (UC Berkeley) same model, same success, but Claude Code costs 2.1x as much as t

A Berkeley study ran eight models in Claude Code, Codex CLI and the open-source Pi harness and found the harness rarely changes what a model solves but often changes the bill: in 36 of 72 comparisons success was within 5 points while cost differed by up to 5.1x (median 1.33x). Most of the extra cost is re-sent system prompts, tool definitions (including unused tools) and accumulated context; turning on subagents in Codex tripled cost on Terminal-Bench 2.0 with no success gain. Tested on: 8 models from 3 families (Anthropic, OpenAI, Kimi), 3 harnesses (plus Cursor CLI on a subset), 4 benchmarks, 7,092 runs with bootstrap intervals.

## Details

**Caveats**
Public benchmarks may be in training data; no real user sessions, user experience or safety measured; only three full harnesses.

**For your work**
When quoting client agent costs, benchmark a lean harness alongside the vendor's own; trim unused tools and keep subagents off by default.

**Method**
- Ran Claude Fable 5, Opus 5.5, Opus 4.8, Sonnet 4.6, Haiku 4.5, GPT-5.6 Sol, GPT-5.6 Luna and Kimi K3 in Claude Code, Codex CLI and Pi on SWE-bench Lite, Terminal-Bench 2.0 and 4.0 and Terminal-Bench Science (7,092 runs).
- Split every run's cost per model call into fixed prefix, accumulated context and output.
- Changed one component at a time: subagents, tool set, tool-output handling and tool descriptions in Codex, compaction in Claude Code.

**Problem**
Choosing a coding agent means choosing a harness, but there is little evidence on what the harness adds to cost or success for a fixed model, or which harness components matter.

**Results**
- With Fable 5 on TB4, Claude Code took 1.3x Pi's turns but cost 2.1x as much, with no detectable success gap; on SWE-bench Lite its calls carried 3.7x Pi's input tokens.
- Provider harnesses cost more than Pi in 17 of 21 comparisons and never beat the best alternative on success by a detectable margin; Pi was on the cost-success Pareto frontier on every benchmark.
- With GPT-5.6 Luna, Claude Code's subagents explain most of a 5.1x cost gap over Pi.
- Capping tool outputs cut cost; aggressive compaction in Claude Code lowered success.

**Concepts:** [[Coding agents]] · [[Claude]] · [[Inference efficiency]]
**From:** [[2026-12-04]]

# My notes


---
# References
[arXiv 2612.05657](https://arxiv.org/abs/2612.05657)
