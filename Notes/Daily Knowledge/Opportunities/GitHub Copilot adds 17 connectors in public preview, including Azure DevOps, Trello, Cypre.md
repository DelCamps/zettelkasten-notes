---
date: 2026-12-04
section: AI
importance: Med
kind: value
source: "GitHub changelog"
url: https://github.blog/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot/
status: unread
id: 2026-12-04-copilot-connectors-azure-devops
---
2026-12-04 07:16
Tags: #daily-knowledge #ai

---
# GitHub Copilot adds 17 connectors in public preview, including Azure DevOps, Trello, Cypre

Copilot connectors, which are GitHub-verified MCP servers, now cover 17 more services, joining more than 30 already available such as Slack, Figma and Sentry. For example, Copilot can implement an Azure DevOps work item or find out why a Cypress Cloud test failed and fix the code in the same session.

## Details

**Availability and price**
Public preview for all Copilot plans. On Copilot Business or Enterprise, an admin must enable the Editor preview features policy.

**Caveats**
If the enterprise MCP allowlist names connectors individually rather than with a wildcard, admins must add the new ones. Azure DevOps needs a Microsoft Entra ID account, and a Cypress Cloud admin must turn on its Cloud MCP integration.

**Client use cases**
- Azure DevOps shops: let Copilot read work items, boards, repositories and pipelines and implement a work item end to end
- Test triage: pull failing Cypress Cloud or BrowserStack results and fix the code in one session
- Security: run Semgrep scans from the agent

**How we could offer it**
- Copilot rollouts for Azure DevOps clients who are not on GitHub Issues, using the verified connector instead of custom MCP servers
- Set up enterprise MCP allowlists and the Editor preview features policy
- Demo a work-item-to-pull-request flow

**Pitch**
Copilot can now work straight from your Azure DevOps backlog and test tools, through verified connectors instead of home-made integrations.

**What it is**
GitHub has added 17 services to Copilot connectors (GitHub-verified MCP servers): Algolia, Attio, Azure DevOps, BrowserStack, ClickHouse, Cypress, Evernote, Fathom, Fireflies, Granola, Klaviyo, Plaid, PlanetScale, Sanity, Semgrep, Todoist and Trello. A service is connected once and then works across the Copilot app, Copilot CLI, VS Code and github.com.

**Concepts:** [[GitHub Copilot]] · [[Coding agents]]
**From:** [[2026-12-04]]

# My notes


---
# References
[GitHub changelog](https://github.blog/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot/)
