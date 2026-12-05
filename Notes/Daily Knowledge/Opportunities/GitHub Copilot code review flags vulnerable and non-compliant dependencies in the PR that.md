---
date: 2026-12-05
section: AI
importance: Med
kind: value
source: "GitHub changelog"
url: https://github.blog/changelog/2026-12-03-copilot-code-review-dependency-scans/
status: unread
id: 2026-12-05-copilot-code-review-dependency-scans
---
2026-12-05 07:16
Tags: #daily-knowledge #ai

---
# GitHub Copilot code review flags vulnerable and non-compliant dependencies in the PR that

Copilot code review can now check packages added or updated in a pull request against the GitHub Advisory Database and against a built-in list of commonly allowed open-source licences, commenting with advisories, severity and the first patched version. Both scans are off by default, in public preview, and use code-review AI credits.

## Details

**Availability and price**
Public preview, subject to change. Copilot Pro, Pro+, Max, Business and Enterprise. Scans consume the AI credits that a code review uses; per-scan amounts are not given. Off by default.

**Caveats**
The licence scan uses a built-in allowed list, not the enterprise's own licence policy, and skips packages without licence data. Low-severity advisories are not reported.

**Client use cases**
- Shift-left supply-chain checks for clients already on Copilot Business or Enterprise, without a separate SCA tool in the review step
- Catching copyleft or unusual licences before merge in product teams that ship to customers
- Adding AI-review evidence to secure-SDLC controls for regulated clients

**How we could offer it**
- Fold it into a Copilot code review rollout: settings, rulesets and a pilot on a few repositories
- Secure-SDLC assessment comparing it with Dependabot, the enterprise licence-policy feature and existing SCA tools
- Usage and AI-credit monitoring as part of a Copilot managed service

**Pitch**
Copilot now flags vulnerable or badly licensed dependencies inside the pull request itself, an easy add-on to any Copilot code review rollout we run.

**What it is**
Two optional scans inside Copilot code review. The dependency vulnerability scan checks each added or updated package against the GitHub Advisory Database and comments with the advisory, its severity and the first patched version (low-severity advisories are not reported). The licence compliance scan comments when a package's licence falls outside a built-in set of commonly allowed open-source licences. Admins switch them on per organization or repository under Settings > Copilot > Code review.

**Concepts:** [[GitHub Copilot]] · [[Coding agents]] · [[AI for security]]
**From:** [[2026-12-05]]

# My notes


---
# References
[GitHub changelog](https://github.blog/changelog/2026-12-03-copilot-code-review-dependency-scans/)
