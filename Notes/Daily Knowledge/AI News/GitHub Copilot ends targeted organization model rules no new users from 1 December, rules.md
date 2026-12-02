---
date: 2026-12-02
section: AI
importance: Med
kind: news
source: "GitHub changelog"
url: https://github.blog/changelog/2026-12-01-deprecation-of-org-model-targeting-rules-preview/
status: unread
id: 2026-12-02-copilot-org-model-rules-closing
---
2026-12-02 07:16
Tags: #daily-knowledge #ai

---
# GitHub Copilot ends targeted organization model rules no new users from 1 December, rules

GitHub is closing the preview that let Copilot Business and Enterprise admins enable models for named organizations through enterprise rules. From 1 December enterprises not already using them cannot start; on 12 January 2027 GitHub converts remaining rules into per-organization model settings and deletes all rules, including ones that made a model optional.

## Details

**Caveats**
Automatic migration may change effective defaults (enterprise setting flips to 'Let organizations decide').

**For your work**
If PwC or client GitHub enterprises restrict Copilot models per organization, migrate model policy before 12 January to avoid unintended model access.

**Method**
- December 1, 2026: no new adopters of targeted model rules
- January 12, 2027: for each rule enabling a model, GitHub sets it to Enabled in every named organization
- If the enterprise had disabled that model, the enterprise setting becomes 'Let organizations decide' and the model is Disabled in all other organizations; then all rules are deleted

**Problem**
Enterprises used targeted rules to control which Copilot models each organization can use; that mechanism is going away.

**Results**
- Admins should set models per organization or change enterprise model settings, then delete rules before the deadline
- Enterprises using enterprise teams mode (preview) for model policy see no effect from rules and need no action

**Concepts:** [[GitHub Copilot]]
**From:** [[2026-12-02]]

# My notes


---
# References
[GitHub changelog](https://github.blog/changelog/2026-12-01-deprecation-of-org-model-targeting-rules-preview/)
