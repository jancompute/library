---
id: paper:searchevo
type: paper
title: 'SearchEvo: Evolving the Search Agent Through Structured Layered Search'
authors:
- Xikai Liu
- Chunyang Li
- Yingxin Li
- Kaiyu Jiang
- Bin Wen
- Tingting Gao
year: 2026
month: 12
arxiv_id: '2612.15230'
url: https://arxiv.org/abs/2612.15230
methods:
- method:searchevo
cites:
- paper:iris
- paper:neohorse-1
- paper:harness-elicitation-expansion
tags:
- harness-rsi
- web-search
- frozen-weights
- active
---

# SearchEvo

## Abstract Summary
Seven-layer open-web search harness. Three layers are locked for evaluation; four execution layers evolve with frozen weights. Recursive self-improvement of the search scaffold, not of the policy.

## Key Contributions
1. Locked eval vs evolvable execution for search-agent RSI.
2. Frozen-weight transfer of the evolved harness to smaller models.
3. Complements `paper:rhi-web-search` (RHI does not accumulate in creator–executor co-evolution).

## Empirical Highlights
Uncapped DeepSeek-V4.1-Flash-1017 ResearchRubrics 82.4 / BrowseComp 88.3% / DRACO 86.4 (Opus 5). Table 1 Flash DRACO overall 77.69 / ResearchRubrics 74.57 / BrowseComp100 92.00 / WideSearch 82.50. Evolved Qwen3.8-27B DRACO 74.12 / ResearchRubrics 70.51 / BrowseComp100 73.00. Qwen3.5-9B DRACO +10.09 to 52.85 / ResearchRubrics +7.03 to 54.67. Zero-shot transfer +15.9 (9B DRACO 37.2→53.1). Tool calls −6.9×; cost −57%. KlingAI Research. No public GitHub.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.15230`
- Code: none found
