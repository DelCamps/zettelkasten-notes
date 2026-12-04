---
date: 2026-12-04
section: AI
importance: Med
kind: news
source: "Google blog"
url: https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/
status: unread
id: 2026-12-04-gemini-api-mid-conversation-instructions
---
2026-12-04 07:16
Tags: #daily-knowledge #ai

---
# Gemini API previews mid-conversation system instructions and tool swaps that keep earlier

The Gemini Interactions API now accepts system_input steps that change system instructions or add and remove function tools mid-session. Earlier tokens stay identical, so they keep cached-token rates. The feature is in public preview on Gemini 4 models, and system_input carries the same authority as the top-level instruction.

## Details

**Caveats**
Public preview. Only function tools work, not MCP server tools, and only one system_input step is allowed per turn. Google warns to keep untrusted content out of system_input and to authorize every function call on the backend.

**For your work**
This is the cache-friendly way to do progressive tool disclosure and phase-specific rules in long agent runs. Treat system_input as privileged and never pass retrieved text through it.

**Method**
- Send a system_input step just before user_input and pass the previous turn's ID; keep the top-level system_instruction and tools unchanged
- Tool changes go in added_tools and removed_tools; removals are applied first, so a tool can be replaced in place
- Each system_input stays active for the rest of the session, the latest one wins when instructions conflict, and steps appear in order in interactions.get() for audits

**Problem**
Agents often need new rules or tools partway through a session. Changing the system prompt or tool list normally invalidates the prompt cache, so the whole history is billed again.

**Results**
- No extra fee: system_input tokens are billed at standard input rates, and earlier turns stay eligible for cached rates
- Works on Gemini 4 Carbon, Neon and Hydrogen through the v1beta Interactions API; Gemini Enterprise Agent Platform support is 'to come soon'
- Google publishes no latency or cost-saving figures

**Concepts:** [[Agents]] · [[Inference efficiency]]
**From:** [[2026-12-04]]

# My notes


---
# References
[Google blog](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)
