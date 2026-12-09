---
id: paper:content-clipping
type: paper
title: 'Content Clipping: Stabilizing Language-Model Training at the Data Source'
authors:
- Darsh J Shah
- Tagyoung Chung
year: 2026
month: 12
arxiv_id: '2612.12169'
url: https://arxiv.org/abs/2612.12169
methods:
- method:content-clipping
cites:
- paper:arg
- paper:olmo-3
tags:
- data-curation
- rlvr
- sft
- active
---

# Content Clipping

## Abstract Summary
Training instability is treated as a data-source problem. Out-of-distribution gradient-norm spikes mark the batches to diagnose; self-agents distill those batches into a judge that rewrites or filters the offending examples. Applied to SFT and GRPO, the loop stabilizes training and recovers policy collapse.

## Key Contributions
1. Localize instability at gradient-norm spikes, then rewrite or filter the data rather than clipping the optimizer.
2. Self-agent diagnosis without human annotation of bad batches.
3. Same recipe on SFT and GRPO.

## Empirical Highlights
Qwen3.5-9B GRPO AIME 2024 64.6→82.3 / AIME 2025 56.0→78.7 (+17.7 / +22.6 pp); Omega +7.9. SFT 95th-percentile grad-norm −22.6%, downstream 45.8→47.4. Amazon; no public GitHub.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.12169`
- Code: none found
