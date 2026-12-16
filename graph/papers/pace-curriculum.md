---
id: paper:pace-curriculum
type: paper
title: 'PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning'
authors:
- Hongyu Wang
- Li Wang
- Zhechen He
- Haotian Zhou
- Haoxuan Ma
- Haoran Xu
- Huiming Wang
- Lei Lv
- Feng Hong
- Mengyu Zhou
- Dexin Wang
- Ruihui Li
- Xiaoxi Jiang
- Guanjun Jiang
year: 2026
month: 12
arxiv_id: '2612.23090'
url: https://arxiv.org/abs/2612.23090
methods:
- method:pace-curriculum
cites:
- paper:canopy
- paper:reterm
- paper:artrl
tags:
- agentic
- rl
- curriculum
- active
---

# PACE: Progress-Aware Curriculum from Execution Feedback

## Abstract Summary
Partial rollouts from historical pre-error contexts avoid regenerating prefixes, but allocation must track learning progress and prefix drift. PACE groups those contexts by task type and diagnosed error, prioritizes categories with larger recent reductions in error incidence, then ranks contexts by prefix policy drift, reuse, and entropy difference. Joint outcome plus skill-conditioned OPSD advantages, scaled by current category incidence. MUST NOT reuse slug `pace` (periodic 4-bit recurrent-state quant).

## Key Contributions
1. Two-level curriculum over a persistent pre-error context pool.
2. Error-incidence-weighted mix of outcome and skill-OPSD advantages.
3. No public GitHub as of 2026-12-16.

## Empirical Highlights
Qwen Large Model Application Team, Alibaba. Qwen3-4B ALFWorld 92.15% vs Skill-SD +7.30 / OPID +8.76. Search Avg 49.78% vs OPID +4.72 (1.7B +5.63). About 32% fewer nominal queries than OPID at a matched ALFWorld success level.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.23090`
- Code: none found as of 2026-12-16 (`code_status: none`)
