---
date: 2026-12-01
section: AI
importance: Low
kind: news
source: "GitHub changelog"
url: https://github.blog/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains
status: unread
id: 2026-12-01-copilot-jetbrains-automation
---
2026-12-01 07:16
Tags: #daily-knowledge #ai

---
# GitHub Copilot for JetBrains adds scheduled automations (preview) and Microsoft Foundry an

Copilot in JetBrains IDEs can now run automated tasks on a recurring schedule (preview) and use Microsoft Foundry or Azure OpenAI models in the agent, with selectable thinking effort. The built-in JetBrains MCP server integration is GA for IDEs 2026.1 and later, and support for JetBrains IDEs 2025.2 ends.

## Details

**Caveats**
JetBrains IDEs 2025.2 are no longer supported; upgrade to 2025.3 or later. Automation is still a preview, and the post gives no pricing or premium-request details for Foundry or Azure OpenAI models, so check how usage is billed before rolling it out.

**For your work**
Java/Kotlin client teams can point Copilot at the client's own Foundry or Azure OpenAI deployments, which helps data-residency arguments.

**Method**
- Automation (preview): create tasks and run them on a recurring schedule
- Foundry and Azure OpenAI models configurable in Copilot agent, with thinking effort; custom agents use the first available model from their preferred list
- Opening a Copilot app session jumps to it in IntelliJ IDEA
- Built-in JetBrains MCP server integration GA in IDEs 2026.1 and later

**Problem**
JetBrains users lagged VS Code on agent automation and bring-your-own-model options.

**Results**
- Inline chat now shows clearer model and token details, a more reliable model picker and an org default label; slash commands and skills get distinct icons and fuzzy search
- Fixes for lost chat history, stalled large sessions on resume and sign-in behind HTTPS proxies
- Maven projects again send dependency coordinates for vulnerability checks

**Concepts:** [[GitHub Copilot]] · [[Coding agents]]
**From:** [[2026-12-01]]

# My notes


---
# References
[GitHub changelog](https://github.blog/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains)
