---
id: paper:opse
type: paper
title: Zero-Data On-Policy Self-Evolution of Large Language Models
authors:
- Jiashuo Sun
- Xueqiang Xu
- Hao Zhang
- Chengsong Huang
- Shaokun Zhang
- Yixuan Xie
- Heng Wang
- Pengcheng Jiang
- Tao Feng
- Jiaxuan You
- Jiaxin Huang
- Shaowen Wang
- Jiawei Han
year: 2026
month: 12
arxiv_id: '2612.00577'
url: https://arxiv.org/abs/2612.00577
methods:
- method:opse
cites:
- paper:j-zero
- paper:vista
- paper:opd
tags:
- self-evolution
- opsd
- data-free
- active
---

# Zero-Data On-Policy Self-Evolution of Large Language Models

## Abstract Summary
OPSE trains a synthesizer with GRPO to write problem–hint pairs. The reward is hint-induced forward KL only if the hint preserves the majority answer and raises its vote share. Distillation keeps the lowest early-divergence pairs. Distinct from J-Zero, OP-self-training, OPSA, LongZero, and u-OPSD.

## Key Contributions
1. Zero-data synthesizer whose GRPO reward is gated by majority-answer preservation plus vote-share increase.
2. Early-divergence selection of problem–hint pairs for privileged OPSD.
3. Three-family bake-off vs R-Zero / G-Zero / curated OPSD / GRPO.

## Empirical Highlights
One round +1.5–3.3 pts vs ≤0.7 R-Zero/G-Zero and ≤0.3 OPSD/GRPO on DeepMath. Qwen3-4B 55.7%→59.0% (1 round)→62.6% (3 rounds); OLMo-3-7B +1.5; Ministral-3-8B +2.2. Code `GasolSun36/OPSE` (`code_status: released`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.00577`
- Code: `https://github.com/GasolSun36/OPSE` (`code_status: released`).
