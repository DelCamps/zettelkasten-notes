---
date: 2026-12-02
section: AI
importance: Med
kind: paper
source: "Ai2 blog"
url: https://allenai.org/blog/dr-tulu2
status: unread
id: 2026-12-02-dr-tulu-2
---
2026-12-02 07:16
Tags: #daily-knowledge #ai

---
# DR Tulu 2 a 4B open deep-research agent trained only in simulated search averages 49.3, cl

Ai2 trained Qwen3.5-4B with RL alone (no distillation) in simulated search environments built from document collections, cutting search cost per run from $4,548 to $17.52. The resulting DR-Tulu2-4B beats the strongest open baseline by 9.7 points on a ten-benchmark average, and agents trained in simulation scored higher on live-web benchmarks than ones trained on the live web. Tested on: one 4B agent vs open DR agents (Tongyi, Nemotron 3 Super, QUEST-4B, ABSeeker-4B) and Qwen3.5-397B-A17B on 10 benchmarks; sim-vs-live comparison on 3 benchmarks.

## Details

**Caveats**
Sim-to-real evidence rests on three benchmarks; several baselines rely on a 30B summarizer; GPT-6.1 Sol still scores 65.7 with search on the nine-benchmark set vs 48.8.

**For your work**
DR-Anything is a cheap way to train or evaluate a client-specific research agent over an internal corpus; DR-Tulu2-4B is a small open model for on-prem deep research pilots.

**Method**
- DR-Anything builds a simulated web from a document collection and seed questions: generated questions with reference answers or rubrics, simulated queries with their top 10 results, and a local BM25 search engine
- Qwen3.5-4B trained with RL directly (no SFT) on General Web, then Science, then Finance environments
- Two tools (search snippets and a webterminal to grep full pages), 128,000-token context and up to 150 tool calls per attempt

**Problem**
RL for deep research agents needs millions of web searches: about 10 million queries and about $5,000 in search API fees per run for the original DR Tulu, plus rate limits and outages; domain data (finance, science) is also hard to build.

**Results**
- Ten-benchmark average 49.3 vs 50.2 for Qwen3.5-397B-A17B; +9.7 points over Tongyi DeepResearch with a Qwen3-30B-A3B summarizer, and more than 8 over a Nemotron 3 Super 120B-A12B agent
- Best open agent on 9 of 10 benchmarks; Tongyi leads only BrowseComp-Plus, 53.6 to 53.1
- Stages: 30.8 start, 42.7 after General Web, 44.3 after Science, 49.3 after Finance
- Simulated search averaged 0.8 s per wait vs 186 s live; simulation-trained agents beat live-trained on BrowseComp (37.3 vs 34.4) and FinSearchComp (53.5 vs 49.1)

**Concepts:** [[Agents]] · [[Post-training and RL]] · [[Open-weight models]]
**From:** [[2026-12-02]]

# My notes


---
# References
[Ai2 blog](https://allenai.org/blog/dr-tulu2)
