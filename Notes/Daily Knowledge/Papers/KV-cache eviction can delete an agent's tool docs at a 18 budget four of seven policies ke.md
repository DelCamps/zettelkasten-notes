---
date: 2026-12-05
section: AI
importance: Low
kind: paper
source: "arXiv 2612.00909"
url: https://arxiv.org/abs/2612.00909
status: unread
id: 2026-12-05-kv-eviction-system-prompt
---
2026-12-05 07:16
Tags: #daily-knowledge #ai

---
# KV-cache eviction can delete an agent's tool docs at a 18 budget four of seven policies ke

Published eviction policies treat the shared system prompt like any other tokens, so under tight memory budgets the agent forgets how to call its tools; since serving engines store that prefix once for all sessions, evicting it saves no memory. Keeping the prefix lifts valid next-command rates by about 10-22 points and, with prefix caching, still fits about 5x as many sessions per GPU as a full cache. Tested on: 4 models from 2 families (Qwen2.5 1.5B/7B/14B, Llama-3.1-8B), 7 eviction policies, 215 replayed SWE-agent windows, single-step evaluation with bootstrap intervals.

## Details

**Caveats**
No task-success measure; single-step replay of one agent with one tool set; small open models not trained for SWE-agent; windows shorter than real sessions (median 23,317 tokens).

**For your work**
If you self-host agents with KV compression, exclude the system prompt and tool definitions from eviction and rely on prefix caching.

**Method**
- Replayed 215 8,192-token windows from recorded SWE-agent trajectories, each sharing a 1,136-token prefix.
- Ran StreamingLLM, H2O, SnapKV, TOVA, Knorm, KeyDiff and KVzip via kvpress at 1/8 and 1/4 budgets.
- Measured tool-signature recall and next-command validity, counting memory the way a prefix-caching engine does.

**Problem**
Agents run long sessions that all start with the same system prompt holding tool documentation. KV-cache eviction policies, used to fit more sessions in memory, ignore that this prefix is shared and essential.

**Results**
- At 1/8 budget, StreamingLLM, H2O, SnapKV and TOVA keep at most 14% of the prefix; signature recall at most 12%.
- Pinning the prefix: recall about 98-100%; valid next commands +18.8 to +21.7 points at 1/8 and +10.4 to +16.2 at 1/4.
- Qwen2.5-7B fits 734 sessions per GPU at 1/8 budget vs 139 with full cache.

**Concepts:** [[Inference efficiency]] · [[Agents]] · [[Open-weight models]]
**From:** [[2026-12-05]]

# My notes


---
# References
[arXiv 2612.00909](https://arxiv.org/abs/2612.00909)
