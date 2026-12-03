---
date: 2026-12-03
section: AI
importance: Med
kind: news
source: "Gemini API docs"
url: https://aistudio.google.com/docs/models/gemini-4-live
status: unread
id: 2026-12-03-gemini-4-live
---
2026-12-03 07:16
Tags: #daily-knowledge #ai

---
# Google releases Gemini 4 Live for real-time voice agents 2,000+ voices, 131,072-token inpu

Gemini 4 Live (gemini-4-live) is now on the Gemini Live API, combining fast default dialogue with deeper background reasoning, and lets developers change instructions and tools mid-session. Paid pricing is $0.75/$4.50 per million text tokens and $3.00/$12.00 per million audio tokens (input/output). Separately, from 15 December calls to gemini-4-argon will be routed to gemini-4-carbon at Carbon rates.

## Details

**Caveats**
Google published no benchmarks or latency figures with the changelog entry, and the model page shows no preview or stable label.

**For your work**
Worth testing for contact-centre and voice-agent pilots where switching tools mid-call matters. Also check any client code that uses gemini-4-argon before 15 December.

**Method**
- Real-time multimodal model over audio, video, image and text with fast default responses and optional configurable thinking levels
- More than 2,000 expressive voices and Proactive Video
- Instructions and tools can be updated mid-session through the Live API

**Problem**
Voice agents need low latency but also tool use and reasoning, and production agents need to change their tools and instructions during a call.

**Results**
- 131,072-token input limit, 65,536-token output limit
- Paid tier: text $0.75 input / $4.50 output; audio $3.00 input / $12.00 output per million tokens, or $0.005/min in and $0.018/min out
- Free tier available

**Concepts:** [[Model releases and pricing]] · [[Google Cloud]] · [[Agents]]
**From:** [[2026-12-03]]

# My notes


---
# References
[Gemini API docs](https://aistudio.google.com/docs/models/gemini-4-live)
