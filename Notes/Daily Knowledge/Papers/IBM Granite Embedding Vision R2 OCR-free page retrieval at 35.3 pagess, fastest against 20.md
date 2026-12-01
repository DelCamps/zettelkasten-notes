---
date: 2026-12-01
section: AI
importance: Med
kind: paper
source: "Hugging Face blog"
url: https://huggingface.co/blog/ibm-granite/granite-embedding-748m-vision-r2
status: unread
id: 2026-12-01-granite-embedding-vision-r2
---
2026-12-01 07:16
Tags: #daily-knowledge #ai

---
# IBM Granite Embedding Vision R2 OCR-free page retrieval at 35.3 pagess, fastest against 20

IBM's 748M-parameter model searches PDF page images directly and emits both one 768-d vector and about 600 multi-vectors per page from one pass, so teams can do single-vector, multi-vector or hybrid search. Against 20 other visual document retrievers under 9B parameters in one harness it is the fastest and has the smallest multi-vector index (about 147 KiB per page), though pplx-embed-v2-late-0.6b scores higher at 0.753. Tested on: 20 rival retrievers in one harness, eight benchmarks, one H200 for throughput; Apache 2.0.

## Details

**Caveats**
Vendor's own evaluation; ranks second by average nDCG among sub-1B models; million-page costs are projections; for text-only corpora the 311m text model scores higher.

**For your work**
A strong candidate for client RAG over scanned PDFs and slide decks: test hybrid search against the current OCR pipeline on their documents.

**Method**
- NaFlex vision tower reads up to 2,880 patches at the page's own aspect ratio; a window Q-Former cuts visual tokens 4x before a 110M ModernBERT encoder
- Distilled from a merged 4B multi-vector teacher (0.769 average) and an 8B text retriever into both heads
- Compared with 20 retrievers in the same harness; throughput on ViDoRe v1 and v2

**Problem**
OCR, layout and chunking pipelines lose charts, tables and scans, and multi-vector page retrievers are slow to encode and costly to store.

**Results**
- 35.3 pages/s vs 17.4 for pplx-embed-v2-late-0.6b (0.753) and 17.1 for VultronRetrieverFlash (0.710)
- Multi-vector index 2.5x smaller than pplx-embed-v2-late-0.6b and 4.8x smaller than VultronRetrieverFlash
- Hybrid rerank adds 0.117 nDCG@5 on ViDoRe v1 over single vector for about 1.5 ms per query
- Pooling to 128 vectors keeps 98.8% of quality with a 78% smaller index

**Concepts:** [[RAG]] · [[Open-weight models]]
**From:** [[2026-12-01]]

# My notes


---
# References
[Hugging Face blog](https://huggingface.co/blog/ibm-granite/granite-embedding-748m-vision-r2)
