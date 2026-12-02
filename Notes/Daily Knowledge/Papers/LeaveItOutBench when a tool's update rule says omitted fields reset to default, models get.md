---
date: 2026-12-02
section: AI
importance: Med
kind: paper
source: "arXiv 2611.41768"
url: https://arxiv.org/abs/2611.41768
status: unread
id: 2026-12-02-leaveitoutbench-omitted-fields
---
2026-12-02 07:16
Tags: #daily-knowledge #ai

---
# LeaveItOutBench when a tool's update rule says omitted fields reset to default, models get

The benchmark tests how LLMs handle omitted fields, empty values, null and defaults when writing a JSON update call to a stateful tool, scoring the full stored state. With a terse tool description, exact accuracy was 76.2% under conventional rules and 49.5% when one rule was reversed, and only 3.8% when omission meant reset; adding operation definitions and a rule table raised reversed-rule accuracy by 39.8 points without examples and 43.7 with them. Tested on: 5 pre-registered models from 3 families (Anthropic, OpenAI, Qwen) plus 3 newer models, 120 held-out task families, single-turn JSON calls.

## Details

**Caveats**
Single-turn calls written as text under one harness preamble, not native function calling; how often such mismatches occur in real tools is not measured.

**For your work**
In tool and MCP schemas for clients, state explicitly what omitted, empty and null mean (a short truth table), and prefer explicit keep/set/clear operations for update endpoints.

**Method**
- A compiler generates 180 task families (120 held out), each as a minimal pair whose contracts differ in one update rule
- Five interfaces: terse description, description plus rule table with and without worked examples, and two schemas with an explicit operation field
- Pre-registered tests and thresholds; scoring executes the call and compares every field's latent state

**Problem**
JSON Patch, GraphQL, JSON Schema and Protocol Buffers disagree on what null, an empty value or a missing field means. An agent editing records must follow whatever the tool's contract says, often unstated.

**Results**
- Penalty for reversing an unstated rule: 26.7 points pooled; on omission families 76.9% vs 3.8%
- Rule table helps every commercial model, including claude-opus-5, claude-sonnet-5 and gpt-5.6-terra
- Explicit operation schemas (tested only on Qwen3-14B) did not beat full documentation by the pre-registered eight points

**Concepts:** [[Structured outputs]] · [[Agents]]
**From:** [[2026-12-02]]

# My notes


---
# References
[arXiv 2611.41768](https://arxiv.org/abs/2611.41768)
