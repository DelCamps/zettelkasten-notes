---
date: 2026-11-30
section: AI
importance: Med
kind: value
source: "AWS What's New"
url: https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-workspaces-agentic-preview/
status: unread
id: 2026-11-30-workspaces-agentic-preview
---
2026-11-30 07:16
Tags: #daily-knowledge #ai

---
# Amazon WorkSpaces agentic capabilities (preview) every employee's cloud desktop gets a rol

Amazon WorkSpaces now previews a built-in AI agent in each user's WorkSpace that works through chat, a terminal or the full desktop, sandboxed to the files and approved tools a task needs. Admins pick Bedrock models per persona, connect tools such as GitHub and Asana, and publish skills and workflows; the preview is in US East (Ohio) with no extra charge beyond WorkSpaces and Bedrock usage.

## Details

**Availability and price**
Preview, US East (Ohio) only; requests processed in US Regions via cross-Region inference. No additional charge in preview; standard WorkSpaces and Bedrock rates apply.

**Caveats**
No EU Region yet, so not usable for EU-resident data today. No GA date or performance figures.

**Client use cases**
- Regulated firms that want desktop agents for back-office staff without installing AI tools on endpoints
- Contractor or offshore teams working with a governed agent in a controlled desktop
- Role-specific agents (finance ops, developers) with audited tool access

**How we could offer it**
- Persona and policy design for agent-enabled VDI
- Pilot with one business team, measuring task time and audit coverage
- Managed service for skills/workflow libraries and log review

**Pitch**
AWS is putting governed agents inside the virtual desktop, which suits clients that already standardise on VDI for control. We could design personas, policies and skills and run a pilot with one team.

**What it is**
Agentic capabilities inside Amazon WorkSpaces virtual desktops. Each user's desktop includes an agent configured for their role; admins control internet, file and tool access, choose which Bedrock models each persona uses, and publish standards as reusable skills. Model usage runs through Bedrock in the client's own account, credentials are not stored on the WorkSpace, and usage logs go to CloudWatch, S3 or Firehose.

**Concepts:** [[AWS]] · [[Computer-use agents]] · [[Agents]]
**From:** [[2026-11-30]]

# My notes


---
# References
[AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-workspaces-agentic-preview/)
