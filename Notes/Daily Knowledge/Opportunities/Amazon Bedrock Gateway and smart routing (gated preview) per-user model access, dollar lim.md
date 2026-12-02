---
date: 2026-12-02
section: AI
importance: Med
kind: value
source: "AWS What's New"
url: https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/
status: unread
id: 2026-12-02-bedrock-gateway-smart-routing
---
2026-12-02 07:16
Tags: #daily-knowledge #ai

---
# Amazon Bedrock Gateway and smart routing (gated preview) per-user model access, dollar lim

Bedrock Gateway is a managed gateway that ties every model request to a person or app via Okta, Entra ID or IAM, controls which models each group can use, enforces daily, weekly or monthly dollar limits and logs caller, model and cost to S3; it can also route to supported external providers. Smart routing sends simple requests to cheaper models, and AWS says early results show comparable quality at 40 to 50% lower inference cost.

## Details

**Availability and price**
Gated preview for select customers; enrollment by request. No price or Regions stated.

**Caveats**
Savings figure is AWS's early result, not independently verified; gated access; competes with Azure API Management AI gateway for Microsoft-stack clients.

**Client use cases**
- Central control of which teams may use which models, including coding tools
- Budget caps per user or group for GenAI spend
- Cost reduction on mixed-difficulty workloads via routing
- Chargeback using per-request caller and cost logs

**How we could offer it**
- GenAI FinOps assessment: shadow-mode routing on real traffic to quantify savings
- Implement gateway policies mapped to Entra ID groups
- Ongoing model-governance and spend management service

**Pitch**
One managed control point for who uses which model and how much it costs, with routing that AWS says can cut inference spend by 40 to 50%.

**What it is**
A fully managed AI gateway in front of Bedrock and supported external providers (using the customer's own credentials), with fallback models, per-request logging to S3, and observability via CloudWatch, OpenTelemetry and CloudTrail. Smart routing needs no hand-written rules: you create a router from chosen models and can run it in shadow mode on live traffic to see its choices and projected savings before switching.

**Concepts:** [[AWS]] · [[Inference efficiency]]
**From:** [[2026-12-02]]

# My notes


---
# References
[AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/)
