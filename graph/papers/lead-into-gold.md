---
id: paper:lead-into-gold
type: paper
title: 'Lead into Gold: The Surprising Effect of Symbolically Generated Deduction Data on LLMs'
authors:
- Filipe Laitenberger
- Dawid Kopiczko
- Patrick Haller
- Yuki Asano
- Alan Akbik
year: 2026
month: 12
arxiv_id: '2612.04365'
url: https://arxiv.org/abs/2612.04365
methods:
- method:lead-into-gold
cites:
- paper:olmo-3
- paper:synth
- paper:autosft
- paper:generative-curation
- paper:tulu3-rlvr
tags:
- data-recipe
- synthetic
- deduction
- instruct
- active
---

# Lead into Gold

## Abstract Summary
A short program generates multi-hop deduction documents with no model in the loop. Replacing 5–25% of a fixed-size instruction mix with those documents raises Qwen2.5-7B on ProofWriter, FOLIO, BBH multi-step, and GPQA-Diamond quantitative items while general benches stay put. Distinct from OLMo-3 / SYNTH / AutoSFT / Generative Curation.

## Key Contributions
1. No-teacher program-generated deduction mix-in at matched example count.
2. Checker-accepted long derivations appear at a 1% mix share.
3. Two mechanisms: intermediate-conclusion tracking, and correction of instruct-corpus answer bias.

## Empirical Highlights
Abstract: replacing 5–25% raises ProofWriter up to 16, FOLIO 6, BBH multi-step 7, GPQA-Diamond quantitative 13. Body: Qwen2.5-7B +15.9 ProofWriter d3 / +6.4 FOLIO / +6.9 BBH-chain / +12.8 GPQA-quant; 13-bench average +7.1. 1% mix writes checker-accepted derivations on 93% of BranchProof at length 25. No public GitHub (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.04365`
- Code: none found
