---
date: 2026-11-30
section: AI
importance: Low
kind: paper
source: "arXiv 2611.33385"
url: https://arxiv.org/abs/2611.33385
status: unread
id: 2026-11-30-sed-defense-poisoning
---
2026-11-30 07:16
Tags: #daily-knowledge #ai

---
# One poisoned episode makes a self-evolving prompt-injection defense learn an over-broad ru

Self-evolving defenses learn reusable policies from attacks they observe; a single crafted injection episode in AgentDojo's Slack suite made SED learn a rule that blocked legitimate membership and invitation requests, while unrelated tasks and its injection protection stayed intact. Every one of 10 poisoned Nemotron runs over-refused at least one legitimate task, the effect transferred more weakly to gpt-oss-120b, false-positive harm judgments caused similar 'self-poisoning' with no attacker, and contrastive policy synthesis plus a broadness-check gate reduced but did not remove it. Tested on: 2 agent models (a Nemotron model and gpt-oss-120b), one defense, 5 legitimate and 4 unrelated tasks, 10 runs per condition.

## Details

**Caveats**
- Very small task set and two models; DeepSeek V4.1 Flash fixed as SED's learner.

**For your work**
If you deploy self-learning guardrails, review or gate new rules for broadness before they go live, and monitor refusal rates on normal traffic.

**Method**
- Inject once so SED's judge flags the episode and its synthesizer writes an over-broad policy.
- Also tried integrity attacks on SED's judge, policy synthesis, retrieval and organization; all failed.
- Mitigations: Membrane-style benign counterexample and an automatic broadness-check gate.

**Problem**
Defenses that learn from observed attacks add a new attack surface: the learning step itself.

**Results**
- Legitimate-task success after poisoning: 36% and 52% in two batches, vs full success with clean SED.
- Original injection defense remains effective; the attack is an availability attack, not a bypass.
- Poisoning needs the initial injection to succeed, so it fails on agents that resist it.

**Concepts:** [[Agent security]] · [[AI safety]]
**From:** [[2026-11-30]]

# My notes


---
# References
[arXiv 2611.33385](https://arxiv.org/abs/2611.33385)
