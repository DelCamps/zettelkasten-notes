---
date: 2026-12-05
section: AI
importance: Med
kind: news
source: "Gemini API docs / AI Studio changelog"
url: https://aistudio.google.com/docs/caching
status: unread
id: 2026-12-05-gemini-implicit-cache-ssd
---
2026-12-05 07:16
Tags: #daily-knowledge #ai

---
# Gemini 4 implicit cache now keeps evicted prefixes on SSD for up to 12 hours, still at a 9

Since 4 December, Gemini 4 models can move evicted implicit-cache prefixes to encrypted SSD storage for up to 12 hours; hits from SSD get the same 95% input discount as in-memory hits, with no storage fee. Projects with an approved zero-data-retention exception stay on in-memory caching only.

## Details

**Caveats**
'May store' means durable storage is not guaranteed; it writes prompt prefixes to disk, which matters for clients with strict data-handling rules, and ZDR projects do not benefit. Google gives no hit-rate figures.

**For your work**
Re-check cost estimates for Gemini-based agents with idle gaps (human-in-the-loop, overnight jobs), and flag the SSD storage to data-protection reviewers for EU clients.

**Method**
- Evicted prefixes from Gemini 4 models (Neon, Carbon, Hydrogen, Argon) may be written to encrypted durable SSD storage for up to 12 hours
- Caching stays implicit: Gemini 4 and the Interactions API support implicit caching only, with a 4,096-token minimum prompt
- Projects with an approved zero-data-retention exception are excluded and remain RAM-only

**Problem**
Implicit caching only pays off if the prefix is still cached when the next request arrives; in-memory entries are best-effort and can be evicted early, so long-running or intermittent agent sessions often pay full input price again.

**Results**
- SSD cache hits get the same 95% discount on input as in-memory hits for Gemini 4 (all tiers)
- No storage fee and no cache-write surcharge
- In-memory retention remains a best-effort TTL of up to 24 hours

**Concepts:** [[Inference efficiency]] · [[Model releases and pricing]] · [[Google Cloud]]
**From:** [[2026-12-05]]

# My notes


---
# References
[Gemini API docs / AI Studio changelog](https://aistudio.google.com/docs/caching)
