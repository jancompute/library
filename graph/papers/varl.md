---
id: paper:varl
type: paper
title: 'VaRL: Value-assisted Reinforcement Learning for Diffusion Post-Training'
authors:
- Hanzhong Guo
- Jie Wu
- Shen Nie
- Zilyu Ye
- Jiahang Cao
- Zhe Zhang
- Qinghao Ye
- Jie Liu
- Yu Gao
- Xionghui Wang
- Jean Ponce
- Yizhou Yu
year: 2026
month: 11
arxiv_id: '2611.40610'
url: https://arxiv.org/abs/2611.40610
methods:
- method:varl
cites:
- paper:diffusion-opsd
- paper:self-opd
- paper:serf
- paper:itdm
- paper:prefixopd
tags:
- diffusion
- rl-alignment
- active
---

# VaRL: Value-assisted Reinforcement Learning for Diffusion Post-Training

## Abstract Summary
VaRL is on-policy endpoint-distillation for diffusion RL. A student velocity learns the remaining trajectory from frozen full rollouts; the policy update goes through one local denoising step plus a differentiable reward. Distinct from DiffusionOPSD, Self-OPD, SERF, iTDM, and PrefixOPD.

## Key Contributions
1. Frozen full-trajectory teacher, student velocity on the remaining path.
2. One local denoising step plus differentiable reward for the policy update.
3. Averaging teacher+student yields competitive 4-step / 8-step without extra distill.

## Empirical Highlights
FLUX.1-dev 0.4229 HPSv2.1 and 78.58 GenEval; Wanx-T2V-14B 20-step aesthetic/motion GSB 44.33% / 33.33% over pretrained. No public GitHub (`code_status: none`). HF Daily leftover 2026-12-01.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.40610`
- Code: `none found (`code_status: none`).`
