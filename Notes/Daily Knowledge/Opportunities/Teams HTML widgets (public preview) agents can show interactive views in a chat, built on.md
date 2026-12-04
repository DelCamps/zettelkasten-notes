---
date: 2026-12-04
section: AI
importance: Med
kind: value
source: "Microsoft 365 Developer blog"
url: https://devblogs.microsoft.com/microsoft365dev/html-widgets-in-teams-give-your-agent-a-canvas-not-just-a-reply/
status: unread
id: 2026-12-04-teams-html-widgets-preview
---
2026-12-04 07:16
Tags: #daily-knowledge #ai

---
# Teams HTML widgets (public preview) agents can show interactive views in a chat, built on

Microsoft 365 agents can now send HTML widgets that Teams renders in a sandboxed frame inside the conversation and can expand into a larger view. Widgets are built on the open MCP Apps standard, so existing MCP Apps interfaces work in Teams unchanged, and only four fields are required: type, name, domain and html.

## Details

**Availability and price**
Public preview, announced 3 December 2026. The post does not mention licensing or pricing; samples are in the teams.ts GitHub repo.

**Caveats**
Preview only. By default a widget loads nothing from anywhere else: each runs in its own isolated domain, and external scripts, images, fonts and network calls must be declared in securityPolicy, or Teams blocks them.

**Client use cases**
- Operations dashboards in chat: Microsoft's demo filters an inventory table to Europe and moves stock between sites with a slider in 5,000-unit steps
- Approval and review forms that write back through the agent's own tools
- Reusing a client's existing MCP Apps interfaces inside Teams without a rewrite

**How we could offer it**
- Add interactive widgets to Copilot Studio or custom Teams agents we already build
- Port MCP Apps UIs built for other clients into Teams
- A security review of each widget's declared domains

**Pitch**
Your Teams agent can show a working mini-app, not just a paragraph, and it reuses the open MCP Apps standard.

**What it is**
HTML widgets, now in public preview, let an agent return a small HTML, CSS and JavaScript app instead of a text reply. The agent sends a fenced code block marked html-widget with a JSON payload; Teams renders it in a sandboxed frame. Widgets can call the agent's tools, send messages back, open links, add context for the agent's next turn and expand into a larger modal view that stays in sync with the chat.

**Concepts:** [[Microsoft 365 Copilot]] · [[Agents]]
**From:** [[2026-12-04]]

# My notes


---
# References
[Microsoft 365 Developer blog](https://devblogs.microsoft.com/microsoft365dev/html-widgets-in-teams-give-your-agent-a-canvas-not-just-a-reply/)
