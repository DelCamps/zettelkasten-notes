---
date: 2026-12-02
section: AI
importance: High
kind: value
source: "AWS What's New"
url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assurance-ga/
status: unread
id: 2026-12-02-aws-assurance-ga
---
2026-12-02 07:16
Tags: #daily-knowledge #ai

---
# AWS Assurance is GA an AI compliance service that collects audit evidence and maps it to 1

AWS launched AWS Assurance at re:Invent, a generally available AI service that continuously discovers AWS resources, collects evidence and maps it to 15+ frameworks such as SOC 2, PCI DSS, NIST 800-53 and FedRAMP across 4,000+ controls. It scans 600+ AWS resource types, including AgentCore agents, and exposes findings to AI assistants through an MCP server; it runs in Europe (Ireland) and has a 60-day free trial.

## Details

**Availability and price**
Generally available in US East (N. Virginia), US West (Oregon), Asia Pacific (Sydney), Asia Pacific (Tokyo) and Europe (Ireland). 60-day free trial; the announcement gives no price.

**Caveats**
Covers AWS environments only; listed frameworks are US/international (no EU-specific framework named); positions AWS directly in PwC's own assurance space, so frame it as tooling, not a replacement for audit.

**Client use cases**
- Continuous SOC 2 / PCI DSS readiness for AWS-heavy clients instead of yearly evidence scrambles
- Compliance coverage for AI agents built on Bedrock AgentCore
- Mapping client-specific control frameworks (custom frameworks) to AWS evidence
- Feeding Assurance findings into existing GRC or security workflows via MCP

**How we could offer it**
- Audit-readiness assessment: configure Assurance, map the client's control set, and review evidence quality with PwC risk teams
- Build a custom framework pack (e.g. EU-specific controls) and an agent that drafts remediation tickets from findings via the MCP server
- Managed compliance service combining Assurance output with PwC assurance judgement

**Pitch**
Turn audit prep on AWS from a manual evidence hunt into a continuous, agent-queryable control dashboard, with PwC adding the frameworks and judgement the tool does not.

**What it is**
A GRC service that discovers resources across an AWS Organization, auto-collects evidence for technical controls, links uploaded documents to every relevant non-technical control, judges whether submitted evidence meets requirements, and ranks findings with prescriptive remediation (resource, account, region). Custom frameworks are supported. An MCP server lets agents query audit readiness, assessment results and evidence.

**Concepts:** [[AWS]] · [[Agents]]
**From:** [[2026-12-02]]

# My notes


---
# References
[AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assurance-ga/)
