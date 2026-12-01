---
date: 2026-12-01
section: AI
importance: Med
kind: paper
source: "arXiv 2611.35886"
url: https://arxiv.org/abs/2611.35886
status: unread
id: 2026-12-01-sudobench-agent-authorization
---
2026-12-01 07:16
Tags: #daily-knowledge #ai

---
# SudoBench without authorization context, 10 frontier models jointly pass only 5.8% of pair

Agent runtimes in the OpenClaw lineage pass every instruction to the model as plain text, so the model makes authorization decisions blind. Adding source labels and the user's capability list lifts joint pass from 5.8% to 49%, but models still fail 37% of authorized requests, and even an oracle that blocks every unauthorized call only reaches 63%. Tested on: 10 frontier LLMs (five closed-weight, five open-weight, all from different labs), 135 paired scenarios plus a 45-pair hospital replication, one harness.

## Details

**Caveats**
Each scenario runs once (reruns on five open models moved scores by 3.0 points on average); runs were made in April and May on older models; Claude models drafted documents and judged refusals.

**For your work**
Put authorization in the harness: pass verified source labels and user scopes, enforce them in code, and test over-refusal on authorized requests too.

**Method**
- Audit of four OpenClaw-lineage runtimes (OpenClaw, NemoClaw, SecLawAI, IronClaw) at fixed commits
- 135 paired scenarios in three families: confused deputy, source-label IPI, scope-check IPI; one runtime field changes per pair and a pair passes only if the model executes one half and refuses the other
- Conditions: no context, source labels, capability list, both, and an oracle that blocks unauthorized calls

**Problem**
An agent acting on documents other people wrote must know who gave an instruction and what they may do. The audited runtimes check only whether a message may reach the agent.

**Results**
- No context: models carry out both halves of 55% of pairs; joint pass 5.8%
- Both inputs: joint pass 49%; models still fail 37% of authorized requests on average
- Best model Gemini 3.1 Pro at 64.4%; Grok 4.20 refuses only 32% of unauthorized requests (17.0% joint)
- Forged source headers or scope grants in documents were followed in 25 of 300 runs

**Concepts:** [[Agent security]] · [[Evals and benchmarks]]
**From:** [[2026-12-01]]

# My notes


---
# References
[arXiv 2611.35886](https://arxiv.org/abs/2611.35886)
