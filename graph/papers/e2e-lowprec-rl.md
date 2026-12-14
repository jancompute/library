---
id: paper:e2e-lowprec-rl
type: paper
title: Stochastic Rounding Enables End-to-End Low-Precision Asynchronous RL
authors:
- Lejs Behric
year: 2026
month: 12
arxiv_id: '2612.18291'
url: https://arxiv.org/abs/2612.18291
methods:
- method:e2e-lowprec-rl
cites:
- paper:bf16-sr
- paper:fair-cast
- paper:trace
- paper:triage
tags:
- nvfp4
- stochastic-rounding
- rlvr
- active
---

# Stochastic Rounding Enables End-to-End Low-Precision Asynchronous RL

## Abstract Summary
Public RL recipes still upcast a released 4-bit model or freeze its codes. End-to-end RL in the release format fails under round-to-nearest because small updates never leave the 4-bit dead zone. Stochastic rounding at each weight sync is the one-line fix.

## Key Contributions
1. Hidden mismatch: masters move, served NVFP4 codes do not, and ordinary train–infer diagnostics miss it.
2. Fixed-threshold stochastic rounding at weight sync, STE through the grid.
3. Inkling 2 Mini 26B terminal RL with default settings.

## Empirical Highlights
FP4-SR held-out gain 8.0±1.1 vs FP4-RN 3.3±0.7; 0 of 20.38e9 NVFP4 codes moved under RN. Matches BF16-RN stochastic export. Same masters scored higher with SR than RN in 47/47 comparisons. Engine weights 17.7 vs 48.6 GiB; decode ~2×. Collision AI. No public code. Concurrent Gao and Gao 2026 is Fair Cast.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.18291`
- Code: none found
