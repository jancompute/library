---
id: paper:dige
type: paper
title: 'DIGE: Granularity-Decoupled On-Policy Distillation for Reasoning Tasks'
authors:
- Rongchuan Mu
- Zexin Wang
- Qianyu Wang
- Jiafeng Liang
- Haoyuan Xu
- Zhenyu Hu
- Zhihao Zhu
- Yaqi Li
- Chenxing Li
- Liqun Liu
- Ming Liu
year: 2026
month: 12
arxiv_id: '2612.20878'
url: https://arxiv.org/abs/2612.20878
methods:
- method:dige
cites:
- paper:vista
- paper:opd
- paper:minimax-m1
tags:
- distillation
- opsd
- rlvr
- active
---

# DIGE: Granularity-Decoupled On-Policy Distillation for Reasoning Tasks

## Abstract Summary
Privileged OPD that copies the teacher token-by-token mixes imitation with information. DIGE splits them: token-level reverse-KL imitation, reasoning-step information (teacher belief in the gold) with discounted future-info returns, then teacher-free RLVR.

## Key Contributions
1. Token vs reasoning-step granularity split under a gold-conditioned teacher.
2. Discounted future-info returns at the step level.
3. No dedicated GitHub at ingest (`code_status: none`); verl+vLLM host.

## Empirical Highlights
Qwen3-4B/8B non-thinking nine-bench avg: 39.27→63.60 vs GRPO 57.82 / OPD 57.61 / G-OPD 58.90; 8B 42.25→64.02 vs GRPO 52.24 / OPD 60.44 / G-OPD 61.08. Stage I 60.29 / 61.94. Teacher Qwen3-30B-A3B-Instruct-2507. HIT / Pengcheng Lab.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.20878`
- No public GitHub as of 2026-12-15
