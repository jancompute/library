---
id: paper:rhi-web-search
type: paper
title: 'Improving the Improver: Does Recursive Harness Improvement Emerge in Web Search Agents?'
authors:
- Yi Lu
- Jinglan Yang
- Yuyi Ao
year: 2026
month: 12
arxiv_id: '2612.14010'
url: https://arxiv.org/abs/2612.14010
methods:
- method:searchevo
- method:omp2-harness
- method:neohorse-1
cites:
- paper:harness-elicitation-expansion
- paper:searchevo
- paper:neohorse-1
tags:
- harness-rsi
- web-search
- claim-note
---

# RHI does not accumulate in web-search RSI

## Abstract Summary
Recursive harness improvement (RHI) on a web-search creator–executor loop does not accumulate. First-versus-last comparisons look like progress; intermediate checkpoints do not. Complements `paper:harness-elicitation-expansion`.

## Key Contributions
1. Diagnostic: first-vs-last RSI scores mislead on search harnesses.
2. Does not retarget omp2, NeoHorse-1, or SearchEvo.

## Empirical Highlights
CMU. Creator–executor co-evolution of a search harness; RHI fails to accumulate across rounds even when the last checkpoint beats the first.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.14010`
