---
date: 2026-11-29
section: AI
importance: High
kind: paper
source: "arXiv 2611.32686"
url: https://arxiv.org/abs/2611.32686
status: unread
id: 2026-11-29-capta-agent-llm-fingerprint
---
2026-11-29 07:16
Tags: #daily-knowledge #ai

---
# CAPTA a website can tell which LLM runs a visiting agent from 10 fake CAPTCHA questions, w

A site replaces its CAPTCHA with multiple-choice 'preference' questions; different LLMs pick reliably different answers, so a few replies reveal the backend model, which a hostile site could use to tailor prompt injections or cloak content. No agent refused or warned the user, even when the check came packaged as a Skill. Tested on: 25 LLMs from 10 families, plus 4 real agents (OpenClaw, Hermes, Cline, a bare harness) with 7 LLMs.

## Details

**Caveats**
The paper only identifies the model and does not demonstrate a follow-up attack. Agents that learn to refuse or answer randomly would blunt it, and fine-tuned variants may look like different models.

**For your work**
Assume any site or tool your client's agent touches can learn which model it runs. Have agents refuse or escalate 'verification' challenges that arrive through tool output instead of solving them silently.

**Method**
- Several LLMs generate candidate questions and options, ranked by how much models' answers diverge (a diversity score).
- An LLM-guided search edits each question's options to separate models further.
- Each model's choice frequencies become a fingerprint; runtime answers are matched against them, with an open-set mode that rejects unknown models.
- Questions are served through a normal CAPTCHA flow (HTTP 403, then a challenge), over the API or as a Skill.

**Problem**
Agents call remote APIs, websites and Skills that cannot query the backend model directly. Knowing the model would let a hostile service pick a model-specific prompt injection or show agents different content from humans, but identifying the model from the agent side was thought to be hard.

**Results**
- 99.0% mean identification accuracy with 10 probes across 25 LLMs; with 21 probes every model is at least 99%.
- Across the 28 agent and LLM pairs: 94.1% with 10 responses, 99.7% with 30, and 100.0% for all pairs with 40.
- Hardest case: Claude-Sonnet-5 behind OpenClaw at 67.1% with 10 responses, rising to 96.5% with 30; the authors credit OpenClaw's 'external content is untrusted' notice.
- Runtime cost is about $0.046-0.14 per identification; building the probes cost about $485.

**Concepts:** [[Agent security]] · [[Agents]]
**From:** [[2026-11-29]]

# My notes


---
# References
[arXiv 2611.32686](https://arxiv.org/abs/2611.32686)
