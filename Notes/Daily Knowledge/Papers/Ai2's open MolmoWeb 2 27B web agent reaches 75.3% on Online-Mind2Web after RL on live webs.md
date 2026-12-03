---
date: 2026-12-03
section: AI
importance: Med
kind: paper
source: "Ai2 blog"
url: https://allenai.org/blog/molmoweb2
status: unread
id: 2026-12-03-molmoweb-2
---
2026-12-03 07:16
Tags: #daily-knowledge #ai

---
# Ai2's open MolmoWeb 2 27B web agent reaches 75.3% on Online-Mind2Web after RL on live webs

Ai2 released MolmoWeb 2, open visual web agents built on Qwen3.5 and trained with two SFT stages and then asynchronous RL on live websites, with a model judge scoring whole browsing attempts. RL lifted the 27B model from 64.8% to 75.3% on Online-Mind2Web and from 37.8% to 46.0% perfect completion on Odysseys, and 4K one-step refusal examples raised harmful-request refusals from 61.9% to 95.5%. Tested on: 4B and 27B models, 4 live-web benchmarks, against open agents and proprietary models including GLM-5.3-Flash and Claude Opus 4.6.

## Details

**Caveats**
Live websites change, so results are hard to reproduce; scores depend on the judge (GPT-6 Luna); some baselines are reported figures from different setups; the authors evaluated their own models.

**For your work**
A strong open-weight option for browser automation pilots where clients need on-premise or EU-hosted computer-use agents, and a recipe (judge-scored RL plus explicit refusal data) for making such agents safer.

**Method**
- Base model Qwen3.5 (multimodal), fine-tuned in two SFT stages, then RL on live websites with a model judge deciding success.
- Asynchronous RL made each training step approximately three times faster than a synchronous approach; the judge scores a whole attempt in one call rather than per screenshot.
- New open dataset MolmoWebMix 2 with about 34,000 browsing trajectories, adding multi-website workflows, harder tasks and refusal examples.
- Models, data and code are released openly (4B up to 27B).

**Problem**
Web agents need many sequential actions, and each step can introduce an error; capable agents are mostly proprietary, and open ones often fail on long workflows or do not refuse harmful requests.

**Results**
- Online-Mind2Web: 27B rose from 64.8% (SFT) to 75.3% (RL), ahead of GLM-5.3-Flash at 70.7% and Claude Opus 4.6 at 65.8%; the 4B model reaches 60.3%.
- Odysseys: perfect completion rose from 37.8% to 46.0%, ahead of Claude Opus 4.6's reported 44.5%.
- WebVoyager: 94.2%, close behind GLM-5.3-Flash at 95.4%.
- WebTailBench-Refusals: refusal rate rose from 61.9% to 95.5% and held after RL, although RL did not reward refusals.

**Concepts:** [[Computer-use agents]] · [[Open-weight models]] · [[Post-training and RL]]
**From:** [[2026-12-03]]

# My notes


---
# References
[Ai2 blog](https://allenai.org/blog/molmoweb2)
