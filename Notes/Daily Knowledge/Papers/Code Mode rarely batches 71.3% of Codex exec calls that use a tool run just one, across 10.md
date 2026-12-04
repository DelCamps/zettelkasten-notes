---
date: 2026-12-04
section: AI
importance: Med
kind: paper
source: "Hugging Face blog"
url: https://huggingface.co/blog/yuhangzang/code-mode-empirical-study
status: unread
id: 2026-12-04-codex-code-mode-single-tool
---
2026-12-04 07:16
Tags: #daily-knowledge #ai

---
# Code Mode rarely batches 71.3% of Codex exec calls that use a tool run just one, across 10

A log study of 1,364 local coding-agent sessions finds that Codex's JavaScript Code Mode, which lets a model chain many tool calls in one step, mostly runs a single tool (mean 1.37 calls per exec), much like Claude Code's native tool calling (80.1% single-tool turns). Models differ a lot: GPT-5.6-sol is single-tool 99.6% of the time and Claude Opus 5.5 92.3% in Antigravity, while Gemini 4 Neon averages 2.04 calls per turn. Tested on: 7 models from 3 families (OpenAI, Anthropic, Google), 3 harnesses (Codex, Claude Code, Antigravity), 107,318 logged steps from one author's sessions; observational, no task success measured.

## Details

**Caveats**
Observational logs of unstated origin and period; tasks and reasoning settings differ between models and harnesses; no timing, latency or task-completion data. The explanation (debugging steps depend on earlier results) is a hypothesis, not tested.

**For your work**
Before building a Code Mode style harness for clients, test it against native tool calls on the same tasks and model; gains are likelier in cross-tool data processing than in exploratory coding.

**Method**
- Analysed logs from 1,364 local sessions: 35,641 Codex exec invocations, 66,685 Claude Code tool-calling turns and 4,992 Antigravity turns (107,318 observations).
- Measured tool calls per exec or turn, and inspected the generated code for loops, branches and concurrency.
- Compared seven models across the three harnesses, from Claude Opus 5.5 and Gemini 4 Neon to GPT-6.2-sol.

**Problem**
Code Mode is meant to cut round trips by letting the model write a script that calls several tools at once. The author asks whether agents actually use it that way in everyday coding work.

**Results**
- Codex: 67.5% of all exec calls used exactly one tool; only 6.0% contained a loop driving tool calls, and 55.2% had no loops, branches or concurrency.
- Claude Code without Code Mode: 80.1% single-tool turns, mean 1.38, almost the same as Codex's 1.37.
- Antigravity: mean 1.63; Claude Opus 5.5 92.3% single-tool vs Gemini 4 Neon 50.1%. In Codex, GPT-6.2-sol batched 2-5 read-only commands in 33.8% of calls.
- Shell calls already do the batching: 79.0-92.3% of shell calls chained commands or ran multiline scripts, and about 29-33% embedded inline Python.

**Concepts:** [[Coding agents]] · [[Agents]]
**From:** [[2026-12-04]]

# My notes


---
# References
[Hugging Face blog](https://huggingface.co/blog/yuhangzang/code-mode-empirical-study)
