---
date: 2026-11-30
section: AI
importance: Med
kind: paper
source: "arXiv 2611.34762"
url: https://arxiv.org/abs/2611.34762
status: unread
id: 2026-11-30-task-memory-hallucination
---
2026-11-30 07:16
Tags: #daily-knowledge #ai

---
# Agents misuse memories they did retrieve 53% of answers about revised facts give the super

Many agent-memory errors are 'use-time' hallucinations: the right note is in the prompt but the model reverts to a stale fact in its weights (up to 46% of queries), applies the note to the wrong entity (up to 24%), or confuses versions when old and new are both stored. TASK pairs each text note with a removable knowledge edit as an address and steering vectors that decide per query whether to adopt the memory; it lowers reversion to 0-1.5% in all ten model-dataset cells and beats BM25 RAG by 16.4 points on a 300-memory library. Tested on: 5 frozen open models from 4 families (Qwen3-8B/14B, Llama-3.1-8B, Phi-4, Gemma-3-27B), CounterFact, zsRE, MQuAKE and dialogue memory, preregistered test-once protocol.

## Details

**Caveats**
- Needs open weights and about 25 s of steering training per memory; libraries of thousands, not millions.
- Small or no gains on dialogue memory (LongMemEval) and for models that already follow context well; synthetic counterfactual data.

**For your work**
Little direct use with closed APIs, but the diagnosis is actionable: test memory/RAG apps on revised facts and keep only the current version visible, since stored old versions caused most wrong answers.

**Method**
- Taxonomy of three use-time failures: memory-ignoring, memory-misapplying, version confusion.
- TASK = Text note + Activation Steering + Knowledge edit sharing one in-model address; steering vectors hold no content and gate adoption.
- Automatic supersession retires old versions without fact IDs.

**Problem**
Retrieval is not enough: when external memory conflicts with what the model learned in pretraining, models ignore, misapply or mix up stored notes.

**Results**
- Stale-answer reversion falls from 4.9-46.3% (text only) to 0-1.5%.
- Neighbour misuse 39.2% to 7.5% on CounterFact.
- +16.4 points over BM25 RAG at 300 memories; advantage holds at 3,000 (0.926 vs 0.731).
- 21 of 23 cross-model comparisons significant.

**Concepts:** [[Agent memory]] · [[Hallucination]] · [[RAG]]
**From:** [[2026-11-30]]

# My notes


---
# References
[arXiv 2611.34762](https://arxiv.org/abs/2611.34762)
