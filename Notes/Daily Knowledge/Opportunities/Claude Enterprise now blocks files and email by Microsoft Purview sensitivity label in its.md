---
date: 2026-12-05
section: AI
importance: High
kind: value
source: "Claude Help Center / changelog"
url: https://support.claude.com/en/articles/18549037
status: unread
id: 2026-12-05-claude-purview-label-blocking
---
2026-12-05 07:16
Tags: #daily-knowledge #ai

---
# Claude Enterprise now blocks files and email by Microsoft Purview sensitivity label in its

Claude Enterprise owners can pick up to 48 Purview sensitivity labels that Claude must not open, in the Microsoft 365 connector and in Claude for Word, Excel, PowerPoint and Outlook. Anthropic lists it as generally available since 2 December; changes reach the connector within about 30 minutes, and enforcement is described as best-effort.

## Details

**Availability and price**
GA per the Claude changelog (2 December 2026); Enterprise plans only. Not available with HIPAA, hybrid deployments, government clouds, FERPA or zero-data-retention terms. Up to 48 labels per tenant. No price stated.

**Caveats**
Best-effort: unlabelled content, pasted text, direct chat or Cowork uploads, Teams messages, calendar events and images are not covered, and file names and email subjects can still show in listings. It does not apply Purview DLP policies and keeps no per-item block log.

**Client use cases**
- Roll out Claude for Excel, PowerPoint and Outlook without exposing 'Highly Confidential' content
- Reuse an existing Purview labelling scheme as the AI access policy
- Regulated clients needing documented controls before approving a second assistant alongside Microsoft 365 Copilot

**How we could offer it**
- Readiness assessment: label coverage, SharePoint label settings, Entra roles
- Pilot with the support article's test cases, documenting residual gaps
- Governance package combining label blocking, inference-hook file checks and connector policies

**Pitch**
Claude can now honour the client's existing Purview labels in Outlook, Word, Excel and the Microsoft 365 connector, so we can offer Claude for Office to Microsoft-stack clients with a data-protection story they already understand.

**What it is**
A tenant-level blocklist of Microsoft Purview sensitivity labels. An Owner connects the client's Entra tenant in Claude's organization settings and selects labels. Claude then refuses to open, move or reply to files and emails with those labels, or whose label it cannot determine, in the Microsoft 365 connector; the Office add-ins show a message instead. Since 4 December, Enterprise inference hooks can also check file uploads (beta), including MIP labels, on the client's own server.

**Concepts:** [[Claude]] · [[Agent security]] · [[Microsoft 365 Copilot]]
**From:** [[2026-12-05]]

# My notes


---
# References
[Claude Help Center / changelog](https://support.claude.com/en/articles/18549037)
