---
id: paper:generative-curation
type: paper
title: Generative Curation Yields Bigger and Better Data for Pretraining LLMs
authors:
- Michael J. Ryan
- William Held
- Suhas Kotha
- Yejin Choi
- Diyi Yang
- Percy Liang
year: 2026
month: 12
arxiv_id: '2612.02061'
url: https://arxiv.org/abs/2612.02061
methods:
- method:generative-curation
cites:
- paper:olmo-3
tags:
- open-data
- pretraining
- curation
- active
---

# Generative Curation Yields Bigger and Better Data for Pretraining LLMs

## Abstract Summary
GC-LLM replaces heuristic extract+filter with an LLM plus a natural-language spec over raw HTML. GC-Cascade distills that curator into FastText + a 26M transformer + a 68M BERT. Distinct from OLMo-3 / Dolma-3.

## Key Contributions
1. Spec-driven LLM extraction and filtering of Common Crawl HTML.
2. Distilled GC-Cascade (FastText + 25.9M transformer + 68.4M BERT).
3. Atlantic-CC 17.1T-token release.

## Empirical Highlights
13.5× tokens vs DCLM, 1.3× vs Nemotron-CC on a fixed pool. Up to 12.9% lower bpb. GC-Cascade 94.6% filter agreement, further −5.3–9.1% bpb on 1B/2.9B. Code marin-community/generative-curation (`code_status: released`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.02061`
- Code: `https://github.com/marin-community/generative-curation` (`code_status: released`).
- Data: `https://huggingface.co/datasets/commoncrawl/atlantic-cc-v1.0`
- Reproduction: `https://github.com/marin-community/atlantic-cc`
