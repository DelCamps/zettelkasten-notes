---
date: 2026-12-01
section: AI
importance: Med
kind: news
source: "CIRG statement"
url: https://cirg.org/statements/1/
status: unread
id: 2026-12-01-claude-lattice-quantum-attack
---
2026-12-01 07:16
Tags: #daily-knowledge #ai

---
# A Claude research model finds a quasi-polynomial quantum attack on module lattices; expert

Anthropic released AI-discovered lattice results, with machine-checked Lean proofs, including a quantum algorithm that attacks some Ring-LWE and Module-LWE problems in quasi-polynomial time. The Cryptography Incident Review Group says the attack needs vastly more computation than known attacks on NIST's ML-KEM and ML-DSA, so it is asymptotic, not practical, and the post-quantum migration should continue.

## Details

**Caveats**
CIRG expects the attack to be improved; the open question is whether improvements reach practical parameters.

**For your work**
For client crypto roadmaps: keep migrating to post-quantum, use the highest security level, hybrids and crypto-agility, as CIRG recommends.

**Method**
- An internal research Claude model found the results; AI models also helped optimise the attack and estimate its cost, and the results come with a Lean formalization
- Quantum algorithm with running time n^(poly(k)) · log(n) for rank-k module lattices over power-of-two cyclotomic rings of degree n
- Anthropic shared results with CIRG members on November 16, 2026; CIRG published its assessment on November 30

**Problem**
Post-quantum standards rest on the hardness of structured lattice problems; an AI-found attack raised fears that they are weaker than believed.

**Results**
- No improvement in classical attacks on mainstream lattice cryptosystems, and none in quantum attacks on unstructured lattices
- ML-KEM and ML-DSA keep n = 256 fixed and scale rank k, so the asymptotic speedup does not directly apply; cost for ML-KEM-512 and ML-DSA-44 is far above known attacks
- CIRG reads the unstructured-lattice findings as evidence for those schemes' security

**Concepts:** [[AI for science and math]] · [[AI for security]] · [[Claude]]
**From:** [[2026-12-01]]

# My notes


---
# References
[CIRG statement](https://cirg.org/statements/1/)
