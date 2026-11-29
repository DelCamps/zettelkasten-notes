---
date: 2026-11-29
section: AI
importance: Low
kind: value
source: "AWS What's New"
url: https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam/
status: unread
id: 2026-11-29-aws-iam-identity-propagation
---
2026-11-29 07:16
Tags: #daily-knowledge #ai

---
# AWS IAM carries the originating user's identity through SAMLOIDC federation and Roles Anyw

Trusted identity propagation now works beyond IAM Identity Center, so policies and CloudTrail can see which person or workload started a request even when clients federate from Entra ID or Okta through plain IAM roles. Outbound identity federation can pass that identity on to external services in an AWS-signed JWT.

## Details

**Availability and price**
All commercial AWS Regions, AWS GovCloud (US) and the AWS European Sovereign Cloud. No pricing is mentioned.

**Caveats**
Infrastructure, not an AI product, and the agent angle is our reading rather than AWS's. Most valuable for clients that avoided Identity Center.

**Client use cases**
- Per-user attribution and least privilege for agents and apps acting for employees on AWS, such as Bedrock-based assistants (our inference; AWS does not mention agents).
- CloudTrail audit trails that show the human behind a service-role call, for regulators.
- Passing a verified user identity from AWS workloads to SaaS or other clouds.

**How we could offer it**
- Identity architecture review for AI and agent workloads: federation design, enabling propagation and CloudTrail evidence (skills: AWS IAM, Entra ID federation).
- A standard module in AWS agent-security and landing-zone engagements.

**Pitch**
AWS now lets end-user identity flow through ordinary IAM federation, not just Identity Center, closing a common audit gap for AI agents that act on behalf of staff; it is a quick identity add-on to our AWS AI projects.

**What it is**
An IAM upgrade announced on 25 November: trusted identity propagation in SAML/OIDC role sessions and certificate-based IAM Roles Anywhere sessions, a username added alongside the generated Identity Center user ID, and outbound identity federation that issues AWS-signed JWTs carrying the propagated identity.

**Concepts:** [[AWS]] · [[Agent security]]
**From:** [[2026-11-29]]

# My notes


---
# References
[AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam/)
