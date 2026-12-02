---
date: 2026-12-02
section: AI
importance: Med
kind: news
source: "Gemini API changelog"
url: https://aistudio.google.com/docs/changelog
status: unread
id: 2026-12-02-gemini-carbon-argon-standard-pricing
---
2026-12-02 07:16
Tags: #daily-knowledge #ai #update

---
# Gemini 4 Carbon and Argon introductory pricing has ended (now $4$20 per million tokens), a

Introductory pricing for Gemini 4 Carbon and Gemini 4 Argon ended on 30 November; the paid tier now costs $4.00 per million input tokens, $20.00 per million output tokens (thinking included) and $0.20 per million cached input tokens. Since 1 December, requests to gemini-2.5-pro are routed to and billed as gemini-3.8-flash, and gemini-2.5-flash to gemini-3.5-flash-lite.

## Details

**Caveats**
Rerouted models have breaking API changes per Google's migration guides; outputs from rerouted calls may differ without any error.

**For your work**
Re-check Gemini cost estimates in client business cases and update any 2.5 model strings, then re-run evals on the new models.

**Method**
- Gemini API changelog entries dated December 1, 2026
- Standard paid-tier rates apply to Carbon and Argon, with matching Batch, Flex and Priority rates
- gemini-2.5-flash-lite is not deprecated and stays available

**Problem**
Teams on Gemini 4 Carbon budgeted at the introductory rate, and apps still calling Gemini 2.5 now run on different models.

**Results**
- Carbon/Argon: $4.00 input, $20.00 output, $0.20 cached input per 1M tokens
- gemini-2.5-pro now served and billed as gemini-3.8-flash
- gemini-2.5-flash now served and billed as gemini-3.5-flash-lite

**Concepts:** [[Model releases and pricing]] · [[Google Cloud]]
**From:** [[2026-12-02]]

# My notes


---
# References
[Gemini API changelog](https://aistudio.google.com/docs/changelog)
