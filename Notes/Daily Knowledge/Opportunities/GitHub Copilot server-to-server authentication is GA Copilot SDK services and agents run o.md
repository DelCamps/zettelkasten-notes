---
date: 2026-12-04
section: AI
importance: High
kind: value
source: "GitHub changelog"
url: https://github.blog/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/
status: unread
id: 2026-12-04-copilot-server-to-server-auth-ga
---
2026-12-04 07:16
Tags: #daily-knowledge #ai #update

---
# GitHub Copilot server-to-server authentication is GA Copilot SDK services and agents run o

Services and agents built with the Copilot SDK can now call Copilot with short-lived GitHub App installation tokens on behalf of an organization, without a signed-in user's credentials. Usage is billed to the organization where the app is installed, and its model policies, budgets and spending controls still apply.

## Details

**Availability and price**
Generally available. Usage is billed to the organization that installed the app, under its existing model policies, budgets and spending controls. Preview users need no changes.

**Caveats**
Owners must watch app-attributed usage: it appears in AI usage CSV reports, and access stops only when the app is suspended or uninstalled. The post gives no pricing beyond the usual Copilot billing.

**Client use cases**
- Headless agents (triage, code fixes, report generation) running in a client's pipeline or backend on Copilot models, without borrowing a person's credentials
- Internal tools that embed Copilot for many employees, with spend charged centrally to one organization
- Replacing personal access tokens in existing Copilot SDK prototypes before they go to production

**How we could offer it**
- Build Copilot SDK agents for clients that already pay for Copilot Business or Enterprise, running under a GitHub App instead of a person
- A production-readiness review: move pilots to app tokens and set model policies, budgets and kill-switches
- Governance setup: track app-attributed usage in AI usage CSV reports

**Pitch**
Your Copilot licence can now power unattended agents and services, billed and governed at the organization level, with no shared user accounts.

**What it is**
Server-to-server authentication for GitHub Copilot, in public preview since October, is now generally available. A backend service or agent built with the Copilot SDK uses short-lived GitHub App installation tokens to make Copilot requests for an organization, instead of borrowing a person's credentials. Usage is attributed and billed to the organization where the app is installed.

**Concepts:** [[GitHub Copilot]] · [[Agents]]
**From:** [[2026-12-04]]

# My notes


---
# References
[GitHub changelog](https://github.blog/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/)
