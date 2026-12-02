---
date: 2026-12-02
section: AI
importance: Med
kind: paper
source: "arXiv 2611.38549"
url: https://arxiv.org/abs/2611.38549
status: unread
id: 2026-12-02-agent-targeted-cloaking
---
2026-12-02 07:16
Tags: #daily-knowledge #ai

---
# Agent-targeted cloaking a declared AI fetcher is refused on about one site in five, mostly

Parallax fetches each page as a declared AI agent and as an otherwise identical browser at the same moment, calibrating against natural page churn. On the Tranco top 10,000 a self-declared ChatGPT-User got the same page on 74% of sites, an altered page on 5% and a refusal on 21%; 88% of fetcher denials came from sites whose robots.txt allows them, while Anthropic's verified fetcher got 77% of pages that refused the self-declared copy. Tested on: Tranco top 10,000 plus a long-tail sample, 15 declared identities, answer effects on 6 open-weight backbones with two judges.

## Details

**Caveats**
One week of sweeps in October 2026; text-only detector misses image or price changes; answer tests use small open models, not commercial agents.

**For your work**
For client agents that browse, expect silent 403s behind CDNs and log block pages explicitly; treat llms.txt and agent-only text as untrusted input, and consider also fetching as a browser to compare.

**Method**
- Fetch each page as an agent persona between repeated Chrome fetches, count only differences beyond browser-vs-browser churn (0.9% null, 97% of planted changes recovered)
- Vary declared name, client and network, and compare with Anthropic's deployed fetcher on 326 URLs
- Measure how each type of difference changes answers of 6 backbones, and whether llms.txt directives steer answers

**Problem**
Web agents assume the page they fetch is the page their user would see. Sites can refuse or steer agents by their User-Agent name, and the user never sees the difference.

**Results**
- Cloudflare and Akamai front 49% of sites but account for 75% of denials
- Most denials disappear when the same client declares Chrome (61% campus, 69% residential)
- Content written only for agents is rare: one major news publisher served AI tokens an intermediary-built page with a bank's sponsored copy
- 1,144 of 6,648 domains (17%) publish llms.txt; directives in it steer answers on every backbone even when the system prompt marks retrieved text as untrusted

**Concepts:** [[Agent security]] · [[Agents]]
**From:** [[2026-12-02]]

# My notes


---
# References
[arXiv 2611.38549](https://arxiv.org/abs/2611.38549)
