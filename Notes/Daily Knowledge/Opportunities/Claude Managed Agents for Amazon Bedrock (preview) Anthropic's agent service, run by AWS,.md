---
date: 2026-12-02
section: AI
importance: Med
kind: value
source: "AWS What's New"
url: https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/
status: unread
id: 2026-12-02-claude-managed-agents-bedrock
---
2026-12-02 07:16
Tags: #daily-knowledge #ai

---
# Claude Managed Agents for Amazon Bedrock (preview) Anthropic's agent service, run by AWS,

AWS now operates Anthropic's Claude Managed Agents as a fully managed Bedrock service in preview, for long-running autonomous Claude agents that plan, write and run code and call tools, with data kept in AWS and access governed by IAM. It is available in 14 AWS Regions including Europe, and there is no additional charge beyond the Claude models and AWS resources used.

## Details

**Availability and price**
Public preview in 14 AWS Regions across North America, South America, Europe and Asia Pacific (full list in the documentation). No additional charge for Claude Managed Agents; you pay for Claude models and AWS resources used. Provided as Third-Party Content under the same terms as Anthropic models on Bedrock.

**Caveats**
Preview only; Anthropic content terms apply; the announcement does not list which European Regions.

**Client use cases**
- Legacy-system modernisation agents that run for hours on multi-step tasks
- Security-incident handling agents inside the client's AWS boundary
- Gathering audit evidence automatically
- Research or analysis agents for clients that already buy Claude through Bedrock

**How we could offer it**
- Pilot a long-running agent (e.g. audit evidence collection) on the client's existing Bedrock contract
- Security and IAM design review for agent sessions, with CloudTrail-based monitoring
- Compare against AgentCore and Microsoft Foundry hosted agents for multi-cloud clients

**Pitch**
Clients get Anthropic's own agent runtime without a new vendor contract or data leaving AWS, and pay only for model and resource usage.

**What it is**
Anthropic's agent harness, tuned for Claude's tool calls, context handling and retries, offered inside Bedrock. Agent tools and code run in the customer's own AWS account, data is encrypted at rest, each agent and session is controlled with IAM, and activity is traceable in CloudTrail and CloudWatch. Start from the Bedrock console or the Anthropic SDK.

**Concepts:** [[Claude]] · [[AWS]] · [[Agents]]
**From:** [[2026-12-02]]

# My notes


---
# References
[AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/)
