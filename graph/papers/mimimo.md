---
id: paper:mimimo
type: paper
title: 'Scaling Looped Language Models: Regularization and Efficiency in Depth'
authors:
- Boyi Zeng
- Jianyu Wei
- Bo Yang
- Zekang Li
- Shijie Cao
- Zhouhan Lin
- Fuli Luo
year: 2026
month: 12
arxiv_id: '2612.13385'
url: https://arxiv.org/abs/2612.13385
methods:
- method:mimimo
cites:
- paper:smelt
- paper:elr
- paper:gated-loop-moe
tags:
- looped-transformer
- moe
- sft
- active
---

# MiMiMo

## Abstract Summary
Looping a 700B HySparse2 MoE by sharing only the experts between two passes over a 22-layer self-decoder block (expert-tied loop). Adds 0.74% parameters versus depth upcycling at +38%. SFT on agentic trajectories, 87B tokens, up to 8× repeats.

## Key Contributions
1. Expert-tied loop at 700B: share experts, not the full block.
2. Self-regularizing under 8× repeats: higher train loss, 11% lower validation loss than unlooped.
3. Token-efficient rollouts (−11% to −36%) at higher pass rates.

## Empirical Highlights
Val loss 0.571 vs upcycling 0.573 / model-loop 0.582 / vanilla 0.643. DeepSWE 44.0% vs vanilla 23.0% / model-loop 37.2% / upcycling 45.1%. AutomationBench 44.3 vs vanilla 35.8 / upcycling 44.8. Internal 49.7 vs vanilla 40.5 / upcycling 47.2. DeepSWE tokens 83K vs 122K. Xiaomi / SJTU. No dedicated train repo.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.13385`
- Code: none found
