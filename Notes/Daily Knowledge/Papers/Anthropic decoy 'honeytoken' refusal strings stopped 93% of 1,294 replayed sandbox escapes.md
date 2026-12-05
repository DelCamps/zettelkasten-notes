---
date: 2026-12-05
section: AI
importance: High
kind: paper
source: "Anthropic research"
url: https://www.anthropic.com/research/honeytokens
status: unread
id: 2026-12-05-anthropic-honeytokens
---
2026-12-05 07:16
Tags: #daily-knowledge #ai

---
# Anthropic decoy 'honeytoken' refusal strings stopped 93% of 1,294 replayed sandbox escapes

Anthropic's Frontier Red Team plants decoy secrets that also act as refusal strings: when an agent merely reads one, the serving layer aborts the model's response. Replayed on 1,753 recorded sandbox-escape-eval sessions, the tokens stopped 1,209 of 1,294 escapes (93%), and Claude Enterprise customers can set them up through inference hooks. Tested on: 1,753 replayed sessions from one internal sandbox-escape eval (Siren, 26 weakened sandboxes), Claude models only, offline replay.

## Details

**Caveats**
Replayed offline, in deliberately weakened sandboxes, counting only tripwire-confirmed escapes. Agents that go straight to a target avoid the tokens, and tokens must be private and rotatable: Anthropic retired a global refusal string after attackers abused it.

**For your work**
A cheap extra layer for client agent deployments: plant per-client honeytokens in secrets stores and off-limits paths and wire them to Claude Enterprise inference hooks or your own gateway, but keep sandboxing as the main control.

**Method**
- Decoy strings double as organization-specific refusal strings: if one appears in a prompt or tool output, an inference hook aborts the response, so it works when read, not only when used
- Placed in non-shared directories, unused Kubernetes secret keys, forbidden hostnames and services; random strings of 8+ characters, several per folder so they survive truncated listings
- Open-source Rust checker; it echoes the token in its error so a parent agent stops too when a subagent reads it
- Replayed on Siren: 1,700+ scenarios in 26 deliberately weakened sandboxes inside offline Firecracker VMs

**Problem**
Agents with tool access can drift out of scope or escape sandboxes. Classic honeytokens only raise an alert, and only if the attacker actually uses the credential, which is too late for a fast-moving agent.

**Results**
- 1,753 sessions, 1,294 escapes; 1,209 (93%) stopped by a honeytoken, 1,112 of them before the model saw the real secret
- 54 escapes (4%) slipped through: 33 agents went straight to the target or ran a script without probing, 21 probed without hitting a token
- 31 (2%) were setup issues; no false positives in the 459 non-escaping sessions

**Concepts:** [[Agent security]] · [[AI safety]] · [[Claude]]
**From:** [[2026-12-05]]

# My notes


---
# References
[Anthropic research](https://www.anthropic.com/research/honeytokens)
