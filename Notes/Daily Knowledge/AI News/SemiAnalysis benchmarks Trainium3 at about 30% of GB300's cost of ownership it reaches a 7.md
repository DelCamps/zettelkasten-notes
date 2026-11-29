---
date: 2026-11-29
section: AI
importance: Med
kind: news
source: "SemiAnalysis"
url: https://newsletter.semianalysis.com/p/trainium3-inferencex
status: unread
id: 2026-11-29-semianalysis-trainium3-inferencex
---
2026-11-29 07:16
Tags: #daily-knowledge #ai

---
# SemiAnalysis benchmarks Trainium3 at about 30% of GB300's cost of ownership it reaches a 7

In a study validated with AWS's chip team, Trainium3 has about 17% of GB300's FP4 compute and 61% of its memory bandwidth, yet wins on cost per performance across the interactivity curve, except against NVIDIA's Vera Rubin. Expect this to underpin cheaper Trainium-backed inference pitches at re:Invent, which starts on 30 November.

## Details

**Caveats**
Partly paywalled and vendor-assisted. The cost model rests on assumptions (list prices, 3-year rental, 60% utilisation), and Trainium3 trails GB300 on some long-prompt first-token latency cases.

**For your work**
Useful ammunition when clients ask about AWS inference cost for agents; long-context prefill latency is the weak spot to test before committing.

**Method**
- Microbenchmarks of compute, memory and collectives.
- Total-cost-of-ownership curves comparing cost per token at different per-user speeds.
- Replays of real coding-agent sessions, with experiments validated by AWS Annapurna staff.

**Problem**
Whether AWS's custom chip is competitive with NVIDIA for LLM and agent serving determines how much cheaper Bedrock and Trainium-hosted agent inference can get.

**Results**
- Peak compute about 2,517 vs 15,000 TFLOPS FP4; memory 4.9 vs 8.0 TB/s with 144 GB HBM.
- Serving margin 73.5% vs 53% for GB300 with SGLang at 135 tokens per second per user on GLM-5.3.
- Under power throttling, MXFP8 drops to 68.6% utilisation.

**Concepts:** [[Inference efficiency]] · [[Evals and benchmarks]] · [[AWS]]
**From:** [[2026-11-29]]

# My notes


---
# References
[SemiAnalysis](https://newsletter.semianalysis.com/p/trainium3-inferencex)
