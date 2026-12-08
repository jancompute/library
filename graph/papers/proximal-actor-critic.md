---
id: paper:proximal-actor-critic
type: paper
title: 'Proximal Actor-Critic'
authors:
- Zikang Shan
- Han Zhong
- Xiaoyu Chen
- Hangxing Wei
- Li Zhao
- Liwei Wang
year: 2026
month: 12
arxiv_id: '2612.10857'
url: https://arxiv.org/abs/2612.10857
methods:
- method:proximal-actor-critic
cites:
- paper:bpco
- paper:pact
- paper:tppo
- paper:s3ac
- paper:sao
tags:
- actor-critic
- rl-alignment
- active
---

# Proximal Actor-Critic

## Abstract Summary
PAC trains a BCE critic with proximal value smoothing for single-rollout agent RL. MUST NOT reuse slug pact (Actor-then-Critic). Distinct from BPCO, PACT, TPPO, and S3AC.

## Key Contributions
1. Binary cross-entropy critic instead of unbounded regression.
2. Proximal value smoothing against critic overshoot.
3. Sample-efficient tool-use RL on SearchGym.

## Empirical Highlights
Qwen3-8B SearchGym 8×H100: vs GRPO 3.7× sample / 2.4× wall at ≥90% ID; peak ID 97.2 vs GRPO 93.9; OOD 43.9 vs 36.5 (+7.4); 3.1× fewer tokens (853 vs 2672); 26% fewer tool calls (5.3 vs 7.1). No public code.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.10857`
- Code: none found
