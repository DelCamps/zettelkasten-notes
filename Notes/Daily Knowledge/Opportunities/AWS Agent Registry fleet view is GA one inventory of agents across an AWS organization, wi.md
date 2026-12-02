---
date: 2026-12-02
section: AI
importance: Med
kind: value
source: "AWS What's New"
url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/
status: unread
id: 2026-12-02-aws-agent-registry-fleet-view
---
2026-12-02 07:16
Tags: #daily-knowledge #ai

---
# AWS Agent Registry fleet view is GA one inventory of agents across an AWS organization, wi

AWS Agent Registry's fleet view gives admins one view of agents across AgentCore, Quick, EKS and DevOps Agent, with risk signals, approval workflows, discovery policies and one-click quarantine that ends a misbehaving AgentCore agent's sessions and blocks new ones. Agent records can also show workload identity and cost and usage (both preview).

## Details

**Availability and price**
Fleet view is GA in all Regions where AWS Agent Registry is available; shadow-agent discovery via AWS Continuum, IAM Workload Identity and cost views are preview. Pricing is on the AgentCore pricing page (no figures in the announcement).

**Caveats**
Several pieces (shadow agents, workload identity, cost views) are preview; covers AWS-hosted agents only. A companion announcement adds per-session agent cost estimates (preview, US Regions only) and cheaper AgentCore evaluations.

**Client use cases**
- Agent inventory and shadow-agent discovery for AI governance programs
- Kill switch for misbehaving agents
- Gated promotion of agents to production with risk scoring
- Cost allocation per agent, session or account

**How we could offer it**
- Agent governance framework (EU AI Act-style inventory, risk data, approvals) implemented on Registry
- Set up cost dashboards and CloudWatch alarms for agent spend
- Recurring agent-fleet review as a managed service

**Pitch**
Clients cannot govern agents they cannot see; fleet view gives the inventory and kill switch our governance frameworks need.

**What it is**
An extension of AWS Agent Registry. Agents are auto-discovered on AgentCore Runtime and Gateway; fleet view adds Quick, EKS (via a reserved deployment label) and DevOps Agent. Shadow agents on EKS can be surfaced through AWS Continuum (preview); records show workload identity from IAM Workload Identity (preview) and cost and usage (preview). Admins can attach their own risk data and use it in approval workflows for production promotion.

**Concepts:** [[AWS]] · [[Agent security]] · [[Agents]]
**From:** [[2026-12-02]]

# My notes


---
# References
[AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/)
