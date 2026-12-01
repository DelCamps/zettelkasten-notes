---
date: 2026-12-01
section: AI
importance: Med
kind: value
source: "AWS What's New"
url: https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/
status: unread
id: 2026-12-01-bedrock-stateful-guardrails
---
2026-12-01 07:16
Tags: #daily-knowledge #ai

---
# Bedrock Guardrails goes stateful (gated preview) prompt-attack and security-threat checks

Amazon Bedrock Guardrails can now judge each turn against the app's system prompt and earlier turns, cutting false positives on harmless instructions and catching attacks spread across turns or hidden in tool results. A new security threat check flags malicious domains, credential-exposing or privilege-escalating commands and tool calls that break a stated security principle, before the tool runs.

## Details

**Availability and price**
Gated preview for allowlisted customers in US East (N. Virginia) and US West (Oregon); request access via the AWS account team. No price given.

**Caveats**
No EU Region yet, allowlist only, and no published accuracy numbers, so measure on the client's own traffic before relying on it.

**Client use cases**
- Pre-tool-call gate for coding or ops agents: stop, ask the user to confirm, or log
- Customer-facing assistants where multi-turn jailbreaks slip past per-message filters
- Agents reading untrusted documents or web results (indirect prompt injection)

**How we could offer it**
- Agent security assessment: map tool calls and wire the threat check before execution
- Red-team pilot comparing stateless vs stateful false-positive and miss rates on client traffic
- Managed guardrail operations: logging, tuning and incident review

**Pitch**
Per-message filters miss attacks that build up over a conversation or arrive in tool output; this lets us put a context-aware security gate in front of every agent action.

**What it is**
Stateful guardrails on the InvokeGuardrailChecks API for multi-turn assistants and agents. The app sends its system prompt and earlier turns; Guardrails picks the relevant context per turn. Two checks: Stateful Prompt attack (fewer false positives on normal instructions that look like attacks, e.g. a coding agent told to ignore generated files; detects attacks spread across turns or hidden in tool results) and a security threat check on prompts and tool calls (AWS threat-intel malicious domains/IPs, commands that expose credentials or escalate privileges, tool calls that violate a security principle given the session).

**Concepts:** [[Agent security]] · [[AWS]]
**From:** [[2026-12-01]]

# My notes


---
# References
[AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/)
