---
date: 2026-12-05
section: AI
importance: Med
kind: value
source: "Microsoft Learn / Message Center MC1480873"
url: https://learn.microsoft.com/en-us/microsoft-agent-365/admin/connected-platforms
status: unread
id: 2026-12-05-agent365-third-party-observability
---
2026-12-05 07:16
Tags: #daily-knowledge #ai

---
# Agent 365 starts showing runs, tool calls and errors for Bedrock, Vertex AI and Claude Man

Microsoft Agent 365 can now collect observability data for agents synced from Amazon Bedrock (Classic and AgentCore), Google Vertex AI and Anthropic Claude Managed Agents, showing sessions, tool calls and exceptions next to Microsoft agents. The public preview rollout begins in early December 2026, and general availability moved to March 2027.

## Details

**Availability and price**
Frontier preview program; public preview rollout begins early December 2026 worldwide, GA planned for March 2027 (Message Center MC1480873, updated 3 December). Licensing is not stated in the message. Source providers may charge for tracing, storage, logging or queries.

**Caveats**
Preview terms; manual sync, key-based credentials only, and no Users metric because these agents lack Entra identities. Oracle and Snowflake observability is 'coming soon'.

**Client use cases**
- One governance view for clients whose agents are split between Copilot Studio, Bedrock AgentCore, Vertex AI and Claude
- Security teams getting agent activity into Defender without building custom pipelines
- Agent inventory and usage evidence for EU AI Act or internal model-risk reviews

**How we could offer it**
- Multi-cloud agent governance assessment: inventory, connections, credentials and telemetry setup per platform
- Pilot connecting one AWS and one Google project to Agent 365, with a sync cadence and credential rotation runbook
- Managed agent-operations service built on Agent 365 plus Defender alerts

**Pitch**
Clients no longer need a separate console per cloud: Agent 365 can now show what their Bedrock, Vertex and Claude agents are doing, which lets us sell one Microsoft-centred agent governance offering across vendors.

**What it is**
An extension of Agent 365's Connected platforms. Agents from other clouds are already synced into the Microsoft 365 agent registry; a new 'Collect agent observability data' setting pulls their sessions, tool-call, runtime and exception metrics into the agent's Activity tab and into Defender alerts. Access is read-only: Agent 365 reads telemetry the platform already writes (S3 traces, CloudWatch, BigQuery/Cloud Trace) and never runs the agents.

**Concepts:** [[Agents]] · [[Agent security]] · [[Microsoft 365 Copilot]]
**From:** [[2026-12-05]]

# My notes


---
# References
[Microsoft Learn / Message Center MC1480873](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/connected-platforms)
