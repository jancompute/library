---
id: paper:chalice
type: paper
title: 'CHALICE: Hardware-Legal Code and Scale Optimization for FP4 Quantization'
authors:
- Hongyaoxing Gu
- Keke Li
- Zhuoyuan Wu
- Hengrui Ma
- Ruilin Hu
- Jun Zhang
- Xinle Du
- Jie Zhang
- Wei Zhang
- Yue Li
- Mingcheng Wan
year: 2026
month: 12
arxiv_id: '2612.04850'
url: https://arxiv.org/abs/2612.04850
methods:
- method:chalice
cites:
- paper:quartet-ii
- paper:dualquant
- paper:rescom
- paper:soscale
tags:
- fp4
- ptq
- mxfp4
- nvfp4
- active
---

# CHALICE

## Abstract Summary
CHALICE jointly searches hardware-legal MXFP4/NVFP4 codes and scales for post-training quantization. Distinct from Quartet-II / DualQuant / ResCom / SoScale. First three authors equal contribution.

## Key Contributions
1. Hardware-legal codebook search instead of independent rounding.
2. Closed-form scale given those codes.
3. Joint attention / routed-expert schedule vs block-decoupled search.

## Empirical Highlights
Leads Avg in 4 of 10 PTQ blocks, including both Qwen3.5-9B blocks; leads AIME25 in 3 of 10. WikiText-2 RTN 9.283→EIV 8.805; calibration layer loss 3.82→3.13. Attention 1.71–2.60× / routed 4.69–11.92× vs block-decoupled. No public GitHub (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.04850`
- Code: none found
