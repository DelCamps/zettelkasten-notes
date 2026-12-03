---
date: 2026-12-03
section: AI
importance: High
kind: paper
source: "arXiv 2612.02442"
url: https://arxiv.org/abs/2612.02442
status: unread
id: 2026-12-03-freehand-harness
---
2026-12-03 07:16
Tags: #daily-knowledge #ai

---
# Freehand (Microsoft Research) a bash-only harness with an editable transcript and a cost m

Microsoft Research argues the 'bitter lesson' now applies to agent harnesses: give a frontier model one bash tool, its own editable history and a meter, and let it decide the rest. Freehand had the highest score and lowest cost in all 11 settings, averaging 5.1 points above first-party harnesses at $3.73 vs $7.34 per task; for cheaper models (GPT-6 Sol, Sonnet 5.5, DeepSeek V4.1 Flash) the first-party harnesses still win by 5.1-6.7 points. Tested on: 3 frontier models from 3 families (GPT-6-astra, Claude Opus 5.5, Gemini 4 Carbon) plus 3 lower-tier models, 5 benchmarks, harnesses Codex, Claude Code, Gemini CLI, Pi, OpenCode, DeepSeek Harness and mini-swe-agent, 191 evaluation rounds (2-5 per benchmark).

## Details

**Caveats**
The authors built Freehand. Some benchmarks have only 2-3 rounds, lower-tier models were tested on only one benchmark, and costs depend on list prices and harness versions at the time. Gemini was tested on Terminal-Bench 4 only.

**For your work**
For client agents on top-tier models, try a minimal shell-plus-meter harness before adding fixed workflows and compaction rules, and keep heavier scaffolding for cheaper models. Code is MIT-licensed at github.com/microsoft/FreeHand.

**Method**
- A ~200-word prompt that prescribes no workflow ('Nothing else is decided for you').
- One tool, bash(command, timeout_s), where the model picks each timeout from 1 to 86,400 seconds.
- The conversation lives in an editable transcript.json the model can rewrite itself, instead of threshold compaction.
- A one-line meter after each turn reporting context size, cumulative tokens, cost and elapsed time, with no advice.

**Problem**
Mainstream harnesses (Codex, Claude Code, Gemini CLI, OpenCode) fix prompts, tool sets, timeouts and memory compaction before the model sees the task. The authors ask whether these presets now hold strong models back.

**Results**
- Terminal-Bench 4 with Claude Opus 5.5: 61.9% at $3.38 vs Claude Code 54.9% at $4.91; OSWorld 2.1 with Opus 5.5: 80.1% vs 74.9%, at $2.09 vs $7.49.
- Averaged over 10 GPT-6-astra and Opus 5.5 settings: Freehand 63.2% at $3.23, first-party 58.4% at $6.70, Pi 59.3%, DeepSeek Harness 57.4%, OpenCode 56.8%; paired permutation tests give p < 0.001.
- Ablations: swapping Freehand's self-managed history for compaction at 90% kept accuracy flat but raised cost; restoring Codex's prompt and tools lowered accuracy and raised cost.
- Lower-tier models on Terminal-Bench 4: Claude Code leads by 6.7 points on Sonnet 5.5 (41.6% vs 34.9%), Codex by 5.7 on GPT-6 Sol.

**Concepts:** [[Agents]] · [[Coding agents]] · [[Computer-use agents]]
**From:** [[2026-12-03]]

# My notes


---
# References
[arXiv 2612.02442](https://arxiv.org/abs/2612.02442)
