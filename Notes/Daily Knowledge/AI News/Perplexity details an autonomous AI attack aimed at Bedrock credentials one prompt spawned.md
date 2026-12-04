---
date: 2026-12-04
section: AI
importance: High
kind: news
source: "Perplexity blog"
url: https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker
status: unread
id: 2026-12-04-perplexity-autonomous-ai-attacker
---
2026-12-04 07:16
Tags: #daily-knowledge #ai

---
# Perplexity details an autonomous AI attack aimed at Bedrock credentials one prompt spawned

Perplexity says an LLM-driven agent built on the open-source Cairn harness tried for two weeks to steal AWS keys or Bedrock tokens for frontier models. Perplexity blocked every probe, but at two other companies the agent got in, including through a live OAuth credential it found in deleted git history.

## Details

**Caveats**
This is a vendor's own report. The model behind the agent is not named, and only Company A's task graph survived.

**For your work**
For client agent platforms: validate outbound URLs when connecting, block private and metadata addresses, check authorization on every route, and scan git history for leaked secrets. Bedrock and model API keys are now targets in their own right.

**Method**
- The Cairn harness keeps a graph of 'facts' and 'intents'; workers run as CLI coding agents in a Kali Linux container with shell, network and headless-browser access
- Attacks tried included SSRF against cloud metadata, guessing storage paths and API routes, privilege escalation, and rotating more than 40 disposable accounts and about 290 proxy addresses
- Perplexity's own agent, Computer, flagged the traffic, linked the rotating accounts and found the attacker's exposed command server

**Problem**
Attackers now use autonomous agents to steal cloud credentials, here to get free access to frontier models on Amazon Bedrock. Perplexity's postmortem, published 2 December, documents one campaign from October to November 2026.

**Results**
- Peak sweep: about 48,000 requests in 13 minutes across about 28,000 guessed routes, above 200 requests per second
- At Company A, one bootstrap task led the agent to create 276 more tasks: 277 intents over 19.5 hours, up to 14 in parallel
- Company A: a customer OAuth credential in deleted git history gave admin control of a workspace; Company B: an exposed demo management API gave access to password stores, Kubernetes secrets and instance-role credentials
- Perplexity: no internal services, customer data or platform secrets reached

**Concepts:** [[Agent security]] · [[AI for security]]
**From:** [[2026-12-04]]

# My notes


---
# References
[Perplexity blog](https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker)
