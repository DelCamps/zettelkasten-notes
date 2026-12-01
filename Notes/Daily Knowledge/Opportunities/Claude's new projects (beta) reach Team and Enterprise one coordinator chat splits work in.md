---
date: 2026-12-01
section: AI
importance: Med
kind: value
source: "Claude blog"
url: https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise
status: unread
id: 2026-12-01-claude-projects-beta
---
2026-12-01 07:16
Tags: #daily-knowledge #ai

---
# Claude's new projects (beta) reach Team and Enterprise one coordinator chat splits work in

Anthropic's redesigned projects are in beta on Team and Enterprise plans: you describe the work in a coordinator chat and Claude runs it as parallel threads that carry earlier decisions forward. Team organisations get it on by default from December 9 unless an owner opts out; Enterprise owners must switch it on, and the Compliance and Analytics APIs now cover it.

## Details

**Availability and price**
Beta on Team and Enterprise. On by default for eligible Team organisations from December 9 unless an owner selects 'Keep disabled'; off on Enterprise until an owner enables it. Pricing does not change, but projects use plan limits faster than single chats.

**Caveats**
Not available with HIPAA-ready configuration, zero data retention, customer-managed encryption keys, some custom retention settings, or access via a third-party provider such as Amazon Bedrock, which rules out many regulated clients for now.

**Client use cases**
- Product launch prep: research, documents and code in one project
- Analysing support tickets across many threads at once
- Engineering chores such as updating lint configs across repositories with a pull request per repo, or migrating off a deprecated library

**How we could offer it**
- Enablement for clients already on Claude Team or Enterprise: project templates, instructions and governance
- Pilot one cross-functional workstream and measure plan-limit consumption
- Compliance set-up using the Compliance API and Analytics API project endpoints

**Pitch**
Claude now runs a whole workstream from one conversation in parallel, and admins can audit it through the Compliance API, so we can move clients from chat use to delegated multi-step work.

**What it is**
A new projects experience in Claude. Each project has a main chat, the coordinator, which sorts requests into threads, runs them in parallel and carries decisions forward. Cloud threads use project instructions and memory and keep working after you close your laptop. Works on web, desktop and mobile. Existing projects become 'classic' and can optionally be upgraded by their creator.

**Concepts:** [[Claude]] · [[Agents]] · [[Multi-agent systems]]
**From:** [[2026-12-01]]

# My notes


---
# References
[Claude blog](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise)
