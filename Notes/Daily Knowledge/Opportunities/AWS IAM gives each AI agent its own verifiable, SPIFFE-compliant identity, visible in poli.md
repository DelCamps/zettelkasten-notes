---
date: 2026-12-05
section: AI
importance: Med
kind: value
source: "AWS What's New"
url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/
status: unread
id: 2026-12-05-aws-iam-agent-workload-identity
---
2026-12-05 07:16
Tags: #daily-knowledge #ai

---
# AWS IAM gives each AI agent its own verifiable, SPIFFE-compliant identity, visible in poli

AWS IAM agent and workload identity, in preview since 1 December, gives every agent or workload its own identity on top of an IAM role, so policies and CloudTrail show which agent made each request. It works with EKS, AgentCore Runtime and AgentCore Gateway in all commercial regions.

## Details

**Availability and price**
Preview, announced 1 December 2026. All commercial AWS Regions for Amazon EKS, Bedrock AgentCore Runtime and AgentCore Gateway (so EU regions included). Pricing is not mentioned.

**Caveats**
Preview only, limited to three hosting services; the announcement gives no pricing or GA date.

**Client use cases**
- Per-agent audit trails for clients running many agents behind one IAM role
- Least-privilege policies that reference a named agent rather than a shared role
- Agent calls to internal APIs and SaaS using short-lived credentials instead of stored keys

**How we could offer it**
- Agent identity and access assessment for AWS-hosted agents (roles, secrets, audit gaps)
- Pilot on AgentCore Runtime or EKS with policy and CloudTrail reporting per agent
- Cross-cloud agent identity design aligning AWS identities with Entra Agent ID for hybrid clients

**Pitch**
AWS now gives every agent its own identity and audit trail, which turns 'who did this, the agent or the user?' into a question we can answer for clients' compliance teams.

**What it is**
Verifiable identities for AI agents and other non-human workloads. The IAM role still sets permissions, while the new identity records which specific agent acted. Identities are SPIFFE-compliant, are issued only after the hosting service verifies the workload, and come with short-lived JWT and X.509 credentials that renew automatically and work with AWS services, the client's own APIs and third-party services. It sits alongside AWS IAM Credential Broker (preview) and enterprise-managed authorization for the AWS MCP Server.

**Concepts:** [[AWS]] · [[Agent security]] · [[Agents]]
**From:** [[2026-12-05]]

# My notes


---
# References
[AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/)
