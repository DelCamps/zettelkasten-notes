---
date: 2026-12-04
section: AI
importance: Low
kind: paper
source: "Ai2 blog"
url: https://allenai.org/blog/molmo3
status: unread
id: 2026-12-04-molmo-3-3d-vlm
---
2026-12-04 07:16
Tags: #daily-knowledge #ai

---
# Ai2's open Molmo 3 adds 3D grounding 83.0 on Depth-Eval vs 62.0 for Gemini 4 Argon, and a

Ai2 released Molmo 3 (4B and 8B) with open weights, data and code, adding depth, multi-view pointing and native segmentation to a vision-language model trained on 22.32 million examples including 11 new geometry-checked datasets. A trick that adds placeholder 3D values to 2D grounding data matters: removing it cuts 3D detection from 67.7 to 48.0 F1. Tested on: Ai2's own benchmarks (11 of them new) against Gemini 4 Argon, GPT-6 Astra, Qwen3.8-27B, SAM 3 and specialist models, with prompts tuned by Ai2.

## Details

**Caveats**
Most comparisons use Ai2's own new benchmarks with prompts and thinking settings Ai2 tuned for rival models. Long-video performance dropped slightly, and robotics results cover only the 4B as a policy backbone.

**For your work**
A fully open small model worth noting for client projects needing on-premise visual grounding, such as industrial inspection or warehouse robotics; test it on your own images before relying on the reported margins.

**Method**
- Pointing via special tokens rather than writing coordinates as text, plus a mask token for native segmentation and a confidence check that can report an object is absent.
- Two-stage training on 22.32 million examples, with 11 new datasets whose labels are verified against geometry from 30+ sources.
- 2D-to-3D augmentation: placeholder 3D values added to 2D examples and excluded from the loss.

**Problem**
Open vision-language models handle 2D images and video but are weak at 3D geometry, depth and pointing at objects across views, which robots and spatial apps need.

**Results**
- Distance-Eval: 76.0% (8B) and 77.3% (4B) vs 58.3% for Gemini 4 Argon and 55.2% for GPT-6 Astra.
- 3D multi-view pointing: 66.6 vs 12.3 for GPT-6 Astra.
- Seven spatial reasoning benchmarks: the 4B averages 64.5 vs 55.1 for Qwen3.8-27B.
- Specialists still lead in places: SAM 3 scores 92.2 vs 84.0 mIoU on SACo/Gold, and Gemini 4 Argon wins pointing 89.0 vs 86.8 F1.

**Concepts:** [[Open-weight models]] · [[Model releases and pricing]]
**From:** [[2026-12-04]]

# My notes


---
# References
[Ai2 blog](https://allenai.org/blog/molmo3)
