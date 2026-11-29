---
date: 2026-11-29
section: AI
importance: Med
kind: paper
source: "Hugging Face blog (community)"
url: https://huggingface.co/blog/dragonscale-ai/introducing-kniv-v8
status: unread
id: 2026-11-29-kniv-v8-verify-before-keep
---
2026-11-29 07:16
Tags: #daily-knowledge #ai

---
# kniv v8 a fact-verifier pass on small encoder extractors lifts agent-memory precision by u

Dragonscale adds a verifier after relation extraction that rereads the text, labels each candidate fact (supported, negated, hypothetical, planned, reported) and keeps only facts above a threshold. Tested on: six open English encoders from 3 architecture families, each against its own v7.1, on in-house texts plus CoNLL04, Re-DocRED, FewRel and CrossNER; self-reported, with LLM-judge scoring.

## Details

**Caveats**
The verifier costs 2-5.7x v7.1's CPU time, finds only 11-17% of true facts on unseen relations, and is English only. It is the vendor's own evaluation.

**For your work**
A reusable pattern for agent-memory pipelines: add a cheap 'verify before write' stage, and avoid plain INT8 on small classifier heads.

**Method**
- A fourth pass of the same encoder with its own adapter and head scores all candidates at once.
- A tunable ver_threshold sets the keep or drop line.
- The verifier is trained on the model's own relation-step candidates rather than a teacher's, which improved precision.

**Problem**
Memory systems built on the earlier v7.1 extractors stored wrong facts: truncated spans, implied relations and negations read as positives. In 300 false facts, bad argument spans and wrong relations caused about three quarters of the errors.

**Results**
- Short-text precision at v7.1's recall: xlarge-d 0.615 vs 0.374, tiny 0.403 vs 0.221.
- Business conversations: 317 and 343 of 400 exact matches vs 121 and 146 for v7.1.
- CoNLL04: tiny 0.456 vs 0.203; Re-DocRED within 1.2 points of v7.1.
- Block-wise 8-bit quantisation kept 96-98.5% of facts identical to fp32, while plain INT8 flipped 16.4% of keep or drop decisions.

**Concepts:** [[Agent memory]] · [[Hallucination]] · [[Structured outputs]]
**From:** [[2026-11-29]]

# My notes


---
# References
[Hugging Face blog (community)](https://huggingface.co/blog/dragonscale-ai/introducing-kniv-v8)
