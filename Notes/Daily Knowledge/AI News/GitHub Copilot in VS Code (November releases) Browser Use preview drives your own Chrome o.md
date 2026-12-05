---
date: 2026-12-05
section: AI
importance: Med
kind: news
source: "GitHub changelog"
url: https://github.blog/changelog/2026-12-04-github-copilot-in-visual-studio-code-november-2026-releases/
status: unread
id: 2026-12-05-copilot-vscode-november-browser-use
---
2026-12-05 07:16
Tags: #daily-knowledge #ai

---
# GitHub Copilot in VS Code (November releases) Browser Use preview drives your own Chrome o

GitHub's roundup of VS Code 1.145-1.148 adds Browser Use (preview), which lets Copilot work in the user's default Chrome or Edge with existing signed-in sessions, along with an experimental inbox for agent sessions and agents in Dev Containers. Commands like sudo, ssh and git can now ask for passwords in chat without sending them to the model.

## Details

**Caveats**
Most features are preview or experimental and off by default. Letting an agent drive a browser with real signed-in sessions widens the prompt-injection surface, so site approval matters.

**For your work**
Useful for UI testing demos with clients, but set an approved-site list and keep production consoles out of the agent's browser profile; Dev Container sessions are a good default for client code.

**Method**
- Browser Use (preview): needs the GitHub Copilot browser extension, Node.js 22+ and the chat.agentHost.browserUse.enabled setting; users approve site access and handle sign-in and sensitive steps themselves
- Inbox mode (experimental) sorts agent sessions by what needs attention, with Acknowledge, Put on Hold and Snooze; chats can open in separate windows (preview)
- Dev Containers for agent sessions (experimental) run agents in isolated Linux workspaces on a Docker host; sandbox permission retries and interactive auth prompts whose answers go only to the requesting program

**Problem**
Coding agents in the editor could not easily test web apps in a real, signed-in browser, and developers running many agent sessions had no easy way to see which ones needed attention.

**Results**
- Covers four VS Code releases, 1.145 to 1.148, shipped through November 2026
- The post gives no models, benchmarks or usage numbers

**Concepts:** [[GitHub Copilot]] · [[Coding agents]] · [[Computer-use agents]]
**From:** [[2026-12-05]]

# My notes


---
# References
[GitHub changelog](https://github.blog/changelog/2026-12-04-github-copilot-in-visual-studio-code-november-2026-releases/)
