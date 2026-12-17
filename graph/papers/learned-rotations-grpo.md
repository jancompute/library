---
id: paper:learned-rotations-grpo
type: paper
title: Learned Rotations for Low-Bandwidth Pipeline-Parallel GRPO
authors:
- Paul Janson
- Eugene Belilovsky
year: 2026
month: 12
arxiv_id: '2612.25732'
url: https://arxiv.org/abs/2612.25732
methods:
- method:learned-rotations-grpo
cites:
- paper:coroll
- paper:miles
tags:
- training-systems
- grpo
- compression
- active
---

# Learned Rotations for Low-Bandwidth Pipeline-Parallel GRPO

## Abstract Summary
Orthogonal coding bases for activation and gradient compression in pipeline-parallel GRPO. Hybrid quantization fails at aggressive ratios because rollout quality collapses. Learned bases concentrate energy into high-precision coordinates and preserve next-token predictions.

## Key Contributions
1. Learned orthogonal rotations for PP-GRPO activation/grad payloads.
2. 11.46× payload with 9× more informative reward groups before the first update vs the original basis.
3. No public GitHub as of 2026-12-17 (`code_status: none`).

## Empirical Highlights
Concordia / Mila. Qwen2.5-Math-1.5B, 4 simulated stages, 300 steps: MATH-500 avg@8 62.4% vs original basis 21.2% vs uncompressed GRPO 63.0%. Packed systems 2.81× under emulated 20 Mbit/s.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.25732`
- Code: none found as of 2026-12-17 (`code_status: none`)
