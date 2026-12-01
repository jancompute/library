---
id: paper:tsc-grpo
type: paper
title: 'Thompson-Sampled Curriculum for GRPO: Improving the Accuracy-Rollout Efficiency Frontier'
authors:
- O. Ozan Koyluoglu
year: 2026
month: 11
arxiv_id: '2611.39369'
url: https://arxiv.org/abs/2611.39369
methods:
- method:tsc-grpo
cites:
- paper:ngu
- paper:thinkprior
- paper:adaroll-grpo
- paper:fade
- paper:c-grpo
- paper:dataflex-rl
- paper:minimax-m1
tags:
- grpo
- curriculum
- rlvr
- active
---

# Thompson-Sampled Curriculum for GRPO

## Abstract Summary
GRPO gets no gradient from zero-variance groups. TSC predicts before generation which prompts will have varied rewards and updates that prediction online. Distinct from NGU, ThinkPrior, AdaRoll, FADE, C-GRPO, and DataFlex-RL.

## Key Contributions
1. Before-generation Thompson sampling of rollout variance.
2. Accuracy–rollout frontier vs uniform and DAPO.
3. Transfer to code and a research-agent task.

## Empirical Highlights
Math: ~32% more accuracy gain; 55–96% fewer zero-variance groups; DAPO ~2× rollouts. Code +28%; 63% of uniform rollouts to best held-out. One-shot pre-train filter recovers 1/2–2/3 of TSC. No public GitHub as of 2026-12-01 (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.39369`
- Code: `none found (`code_status: none`).`
