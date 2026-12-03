---
date: 2026-12-03
section: AI
importance: Med
kind: value
source: "AWS What's New"
url: https://aws.amazon.com/about-aws/whats-new/2026/12/ai-cost-governance/
status: unread
id: 2026-12-03-aws-ai-cost-governance
---
2026-12-03 07:16
Tags: #daily-knowledge #ai

---
# AWS AI cost governance a free dashboard and budgets for Bedrock, Quick and Kiro spend, dow

AWS Billing and Cost Management now shows AI spend across Amazon Bedrock, AWS Quick and Kiro, broken down by account, Region, service, model and IAM principal, with data within minutes. Daily, weekly or monthly AI budgets with alerts can be set for the organization or selected accounts, and per user or group in preview. At launch only Bedrock spend can be blocked, and only per account.

## Details

**Availability and price**
Available in all commercial AWS Regions, not GovCloud (US) or China. No extra charge. Per-user and per-group budgets are in preview.

**Caveats**
Blocking new spend works only for Bedrock and only per account at launch. AWS-only, so multi-cloud clients still need a wider view.

**Client use cases**
- Chargeback of generative-AI spend to business units and teams
- Stopping runaway agent or coding-assistant costs before the monthly bill
- Comparing cost per model and per team to guide model choice

**How we could offer it**
- FinOps-for-AI assessment: tagging, account structure and Identity Center set-up so the dashboard is meaningful
- Budget and alert design as part of an AI governance or managed-service offer
- Combine with the Bedrock Gateway spend limits for a full cost-control package

**Pitch**
AWS now gives free per-user and per-model AI cost tracking and budgets, so we can add a quick FinOps-for-AI workstream to every Bedrock or Kiro engagement.

**What it is**
An AI Cost Dashboard and AI budgets inside AWS Billing and Cost Management. Users and groups are tracked through IAM Identity Center. Budgets can apply to the whole organization, to selected linked accounts or, in preview, to individual users and groups. Alerts fire at chosen thresholds.

**Concepts:** [[AWS]]
**From:** [[2026-12-03]]

# My notes


---
# References
[AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-cost-governance/)
