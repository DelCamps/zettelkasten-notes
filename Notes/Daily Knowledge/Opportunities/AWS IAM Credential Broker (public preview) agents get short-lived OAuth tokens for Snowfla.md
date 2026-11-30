---
date: 2026-11-30
section: AI
importance: Med
kind: value
source: "AWS What's New"
url: https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/
status: unread
id: 2026-11-30-aws-iam-credential-broker
---
2026-11-30 07:16
Tags: #daily-knowledge #ai

---
# AWS IAM Credential Broker (public preview) agents get short-lived OAuth tokens for Snowfla

AWS IAM Credential Broker lets applications and AI agents reach external systems such as Snowflake, Databricks, Salesforce and Azure or GCP services without each app building OAuth handling; code only sees short-lived access tokens. It supports machine-to-machine, user-delegated and on-behalf-of flows, and is in public preview in all commercial AWS Regions at no additional cost.

## Details

**Availability and price**
Public preview, all commercial AWS Regions (EU included), no additional cost during preview. No GA date given.

**Caveats**
Preview only; provider templates cover named vendors, others need custom OAuth configuration. AWS-hosted workloads benefit most.

**Client use cases**
- Agents on AgentCore or Lambda that must query Salesforce or Snowflake as the requesting user
- Removing hard-coded API secrets from agent code and environment variables
- Cross-cloud agents touching Azure and GCP resources with one workload identity

**How we could offer it**
- Agent identity and secrets assessment as part of agent security reviews
- Pilot: migrate one agent's connectors to on-behalf-of tokens with Entra ID
- Governance pattern for user-scoped agent actions and audit trails

**Pitch**
Agent identity is the top blocker we hear in security reviews. AWS now brokers per-user OAuth tokens for agents across SaaS and other clouds; we can package an 'agent identity' assessment and pilot around it.

**What it is**
A credential vault and token broker that sits alongside IAM. It obtains credentials through the client's identity provider (Okta, Microsoft Entra ID, Auth0), stores long-lived secrets itself, refreshes tokens in the background and hands workloads short-lived tokens. When an agent acts for a user it uses only that user's access, so external systems can enforce and audit permissions.

**Concepts:** [[AWS]] · [[Agent security]] · [[Agents]]
**From:** [[2026-11-30]]

# My notes


---
# References
[AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/)
