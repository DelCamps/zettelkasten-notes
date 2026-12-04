---
date: 2026-12-04
section: AI
importance: Med
kind: news
source: "Claude API release notes"
url: https://platform.claude.com/docs/en/release-notes/overview#december-3-2026
status: unread
id: 2026-12-04-claude-terraform-provider-beta
---
2026-12-04 07:16
Tags: #daily-knowledge #ai

---
# Anthropic's Terraform provider (beta) manages Claude workspaces, service accounts and Mana

Anthropic has released a Terraform provider in beta that manages Claude Platform resources: workspaces, service accounts, Workload Identity Federation issuers and rules, and Claude Managed Agents agents, environments, vaults and skills. Coverage differs on Google Cloud, Claude Platform on AWS and Bedrock.

## Details

**Caveats**
This is a beta, so resource schemas may change. Coverage differs by platform, so check each resource before using it on Bedrock or Google Cloud.

**For your work**
Agent definitions, vaults and skills can now go through the same pull-request review and environment promotion as the rest of a client's infrastructure. Agent changes become reviewable diffs, which helps with audits.

**Method**
- Install it from the Terraform Registry with the source address anthropics/anthropic
- Organization resources: workspaces, service accounts, Workload Identity Federation issuers and federation rules
- Claude Managed Agents resources: agents, environments, vaults and skills
- On Claude Managed Agents on Amazon Bedrock it covers agents, memory stores and memories; on Claude Models on Google Cloud and Claude Platform on AWS, 'many of these resources'

**Problem**
Teams that deploy Claude agents across environments have been setting up workspaces, identities and agents by hand or with scripts, which is hard to review and reproduce.

**Results**
- Released in beta on 3 December 2026
- Anthropic's release note gives no performance figures; it is a coverage and workflow change

**Concepts:** [[Claude]] · [[Agents]]
**From:** [[2026-12-04]]

# My notes


---
# References
[Claude API release notes](https://platform.claude.com/docs/en/release-notes/overview#december-3-2026)
