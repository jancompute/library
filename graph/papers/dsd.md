---
id: paper:dsd
type: paper
title: 'Direction-Stratified Distillation: Directional Supervision and Gradient Concentration in On-Policy Distillation'
authors:
- Jian Xiong
- Jingbo Zhou
- Lemao Liu
- Dejing Dou
- Hua Wu
year: 2026
month: 12
arxiv_id: '2612.26111'
url: https://arxiv.org/abs/2612.26111
methods:
- method:dsd
cites:
- paper:opd
- paper:sparse-opd-supervision
- paper:ier-opd
- paper:ida-opd
tags:
- distillation
- opd
- keep-mask
- active
---

# Direction-Stratified Distillation

## Abstract Summary
Global ranking by $|A_t|$ on reverse-KL OPD over-keeps negative corrections because teacher–student logp differences are asymmetric. DSD partitions tokens by sign of $A_t$ and ranks independently, keeping an equal fraction from each side. $\rho=0.4$ is the paper sweet spot.

## Key Contributions
1. Sign-stratified keep-mask on sampled-token reverse-KL OPD.
2. Gradient analysis: 40% retention captures nearly all of the full-token update direction.
3. Code: baidu-frontier-research/DSD (verl). Paper TIDE baseline is not library `method:tide`.

## Empirical Highlights
Baidu / Fudan. 1.5B math Avg 35.22 vs vanilla OPD 33.24 (+5.96%) / paper TIDE 33.69 / teacher 34.41. 14B→4B math 22.46 vs OPD 22.06 (+1.81%). Code Qwen3-14B 55.47 vs OPD 53.89. Coder-30B-A3B 55.79 vs OPD 54.73. Global $|A_t|$ ranking at 40% keeps 27.22% of positive vs 47.31% of negative.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.26111`
- Code: `https://github.com/baidu-frontier-research/DSD` (`code_status: released`)
