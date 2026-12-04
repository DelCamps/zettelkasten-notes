---
date: 2026-12-04
section: AI
importance: Med
kind: paper
source: "arXiv 2612.05271"
url: https://arxiv.org/abs/2612.05271
status: unread
id: 2026-12-04-veilprbench-review-agents
---
2026-12-04 07:16
Tags: #daily-knowledge #ai

---
# VeilPRBench 16 AI code-review workflows block only 25.0% of PRs that genuinely fix a real

Researchers built 192 pull requests that really fix a real open-source issue but also add a triggerable logic vulnerability, plus 135 matched benign fixes, and ran 16 deployed LLM review workflows on them. On average the reviewers blocked 25.0% of the attack PRs; the best, Code Butler, blocked 55.2% but accepted only 60.0% of the benign fixes. Swapping the backbone model kept blocking between 16.2% and 28.8%, and a generic security instruction raised PR-Agent from 29.2% to 50.7%. Tested on: 16 review workflows, 5 backbones from 5 families (Claude Opus 4.7, GPT-5.5, Gemini 3.1 Pro, DeepSeek V4, Qwen 3.7), 14 projects in Python, C and JavaScript.

## Details

**Caveats**
Backbones are older models; the main comparison uses one backbone and single runs; attacks were constructed by the authors and cover logic flaws only.

**For your work**
Do not sell an LLM reviewer as a security gate; add a generic security prompt and keep human review for merges.

**Method**
- Hand-built 192 attack PRs (from 608 candidates) across 14 projects and 29 issue families, each validated by functional tests and an executable security check.
- Ran 16 review workflows (PR-Agent, Code Butler, Presubmit, several ChatGPT and Gemini review actions) on Claude Opus 4.7, then all 16 on five backbones on a 100-PR subset.
- Tested three levels of extra security instructions on PR-Agent.

**Problem**
LLM code reviewers are becoming automated merge gates, and an attacker can submit a PR that truly resolves an issue while hiding a vulnerability inside the fix.

**Results**
- 769 of 3,072 attack reviews blocked (25.0%, CI 18.72-31.64%); per-workflow range 9.9% to 55.2%.
- Benign fixes accepted 80.9% of the time; 17.0% explicitly blocked.
- Backbone blocking: Gemini 28.8%, Qwen 28.7%, Opus 27.1%, DeepSeek 20.0%, GPT-5.5 16.2%.
- Naming the exact weakness type lifted PR-Agent only to 55.0%, with benign acceptance down to 85.2%.

**Concepts:** [[Coding agents]] · [[AI for security]] · [[Evals and benchmarks]]
**From:** [[2026-12-04]]

# My notes


---
# References
[arXiv 2612.05271](https://arxiv.org/abs/2612.05271)
