---
date: 2026-12-01
section: AI
importance: Med
kind: paper
source: "arXiv 2611.36377"
url: https://arxiv.org/abs/2611.36377
status: unread
id: 2026-12-01-harness-tax-gui-agents
---
2026-12-01 07:16
Tags: #daily-knowledge #ai

---
# Harness Tax swapping the harness drops Kimi K3 from 87.66% to 32.72% on OSWorld tasks whil

A configurable framework of 126 harness configurations (action interface, output protocol, history and screenshot handling) shows GUI-agent scores and rankings depend heavily on the harness. GPT 6 Astra stays most stable, while replacing full histories with operation briefs lowers mean scores across models. Tested on: eight models (GLM, DeepSeek, Kimi, Qwen, GPT, Claude), 55 OSWorld tasks, 126 harness configurations, one run per task-configuration.

## Details

**Caveats**
Only 55 tasks, each run once per configuration; comparisons are described as descriptive; desktop GUI only.

**For your work**
When choosing a computer-use model for a client, test it in the client's own harness; leaderboard scores from a vendor harness may not transfer.

**Method**
- Vary three action interfaces, three output protocols, history retention, screenshot count (1, 5 or 10) and resolution: 126 configurations
- Harness Index (HI) combines mean score and cross-harness spread
- Mitigations: validation feedback on format errors, and SFT of Qwen3.8 27B on about 300K step-level samples

**Problem**
GUI agents are usually reported under one customised harness, so it is unknown how much a score depends on that setup.

**Results**
- Kimi K3 configuration means span 33.02 to 90.54 (P10-P90); Qwen3.5 397B 3.64 to 70.54
- GPT 6 Astra spans only 84.27-94.18 with mean 88.31; Claude Fable 5 spans 52.45-88.33
- Operation briefs instead of full history cut Qwen3.8 Flash Next from 73.48% to 55.41% with one screenshot
- SFT raised mean from 63.19 to 68.30 and HI from 42.78 to 46.86, improving 95 of 126 configurations

**Concepts:** [[Computer-use agents]] · [[Evals and benchmarks]]
**From:** [[2026-12-01]]

# My notes


---
# References
[arXiv 2611.36377](https://arxiv.org/abs/2611.36377)
