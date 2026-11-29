---
date: 2026-11-29
section: AI
importance: Med
kind: value
source: "Azure Updates"
url: https://azure.microsoft.com/updates?id=581483
status: unread
id: 2026-11-29-foundry-insights-optimizer-preview
---
2026-11-29 07:16
Tags: #daily-knowledge #ai

---
# Foundry turns recurring production agent failures found by Insights into tested fix candid

From a failure pattern that Foundry Insights finds in agent traces, Agent Optimizer generates candidate changes to the agent's instructions and tool descriptions, tests them on the team's evaluation dataset against the baseline, and a human promotes the new version. Microsoft says the optimizer never changes a production agent automatically.

## Details

**Availability and price**
Public preview. No regions or separate price are listed; optimisation runs consume model and tool usage.

**Caveats**
The portal flow covers prompt agents only. Runs can execute the agent's real tools, so Microsoft advises read-only access or isolated test resources. Value depends entirely on a good evaluation dataset.

**Client use cases**
- Continuous improvement for customer-service or HR agents already in production: failures clustered, fixed and re-evaluated.
- Less manual prompt tuning across estates with many agents.
- Evidence-based change control: every agent change ships with an evaluation comparison for model-risk or AI Act files.

**How we could offer it**
- An 'AgentOps' managed service: monthly Insights triage, optimiser runs, evaluation sign-off and version promotion.
- An evaluation-dataset (golden set) build as the entry project (skills: evals design, Foundry, azd).
- A governance overlay with an approval workflow and audit trail for agent versions.

**Pitch**
Foundry now converts production agent failures into tested fix candidates, which gives us a concrete AgentOps managed service to attach to every Foundry agent we deliver.

**What it is**
A public-preview link between Foundry Insights (GA, also covering LangGraph, LangChain and CrewAI agents) and Agent Optimizer (GA since October). In the portal it works for prompt agents that do not use the Microsoft Copilot harness; hosted agents use the Foundry Toolkit for VS Code or the azd microsoft.foundry extension.

**Concepts:** [[Agents]] · [[Evals and benchmarks]]
**From:** [[2026-11-29]]

# My notes


---
# References
[Azure Updates](https://azure.microsoft.com/updates?id=581483)
