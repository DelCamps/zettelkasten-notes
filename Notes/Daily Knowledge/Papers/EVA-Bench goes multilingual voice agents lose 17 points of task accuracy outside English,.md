---
date: 2026-12-03
section: AI
importance: Med
kind: paper
source: "Hugging Face blog"
url: https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual
status: unread
id: 2026-12-03-eva-bench-multilingual
---
2026-12-03 07:16
Tags: #daily-knowledge #ai

---
# EVA-Bench goes multilingual voice agents lose 17 points of task accuracy outside English,

ServiceNow localized all 213 EVA-Bench voice-agent scenarios into nine languages, including European Spanish, and found accuracy pass@1 averages 17 points below English and experience 11 points below. Japanese and Korean are hardest (35 and 26 points below English), German is closest (about 6 points), and 153 of 384 paired gaps are significant after Holm-Bonferroni correction. Tested on: 6 voice-agent systems from 5 vendors, 9 languages, 3 domains, 213 scenarios (3 trials per scenario in English, 1 elsewhere).

## Details

**Caveats**
Only six systems; no tonal or right-to-left languages; scenarios are translated from English rather than native; callers use synthetic voices without real accents; LLM judges may be less accurate outside English; localized languages got one trial per scenario.

**For your work**
If you build voice agents for Spanish or other European clients, do not trust English benchmark scores: run localized scenarios, and check spelled-out IDs, numbers and gender agreement in particular.

**Method**
- Extended all 213 scenarios (airline customer service, medical HR, IT service management) into English, European French, European Spanish, Italian, German, Dutch, Japanese, Korean and Hindi.
- Localized names, phone numbers and greetings consistently across the user simulator, tool database and expected outcomes.
- Rewrote judge guidance with native-speaker linguists for speech fidelity, faithfulness, conciseness and conversation progression.
- Tested Grok Voice 3.0, Gemini 3.8 Live, Gemini 3.8 Live Extended Thinking (Low), GPT Realtime 2.1, Cartesia Managed Agents and ElevenAgents.

**Problem**
Most voice-agent benchmarks, including the original EVA-Bench, test only English, so they miss language-specific failures such as letter-digit homophones, grammatical gender agreement and spelled-out identifiers in other scripts.

**Results**
- Across systems and languages, EVA-A (accuracy) pass@1 is 17 points below English and EVA-X (experience) 11 points below.
- In Japanese, Cartesia fell from 0.86 to 0.32 and ElevenAgents from 0.79 to 0.26; in Korean, Cartesia's experience score fell from 0.96 to 0.35.
- Cartesia passed 86% of English scenarios on accuracy but only 7% in all nine languages; no system exceeded 12% across all nine. On experience, ElevenAgents passed 71% in all nine languages versus 23% for the next best.
- German, French and Spanish showed no significant experience drops; Korean and Hindi were 29 and 18 points below English.

**Concepts:** [[Evals and benchmarks]] · [[Agents]]
**From:** [[2026-12-03]]

# My notes


---
# References
[Hugging Face blog](https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual)
