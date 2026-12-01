---
id: paper:prefixopd
type: paper
title: 'Rethinking On-Policy Distillation in Diffusion Models: Phenomenology and Insights'
authors:
- Wei Chow
- XiuYu Zhang
- Yuxiang Wei
- Bo Chen
- Yingshuo Wang
- Xian Sun
- Yifei Dong
- Xuan Zhang
- Meng Chu
- Pengyu Li
- Xin Li
- Dongyue Lu
- Alan Liang
- Ce Zhang
- Feng Cheng
- Jason Li
- Lingdong Kong
- Leigang Qu
- Tat-Seng Chua
year: 2026
month: 11
arxiv_id: '2611.39838'
url: https://arxiv.org/abs/2611.39838
methods:
- method:prefixopd
cites:
- paper:diffusion-opsd
- paper:self-opd
tags:
- diffusion
- opd
- t2i
- active
---

# PrefixOPD

## Abstract Summary
Diffusion OPD transfer is selective; query count explains 83.0% of the equal-data sparse vs dense lead. PrefixOPD pairs low-noise generation queries with step-1 prefix editing rollouts. Distinct from DiffusionOPSD and Self-OPD.

## Key Contributions
1. Phenomenology of sparse vs dense diffusion OPD.
2. PrefixOPD: skip 81.8% of editing forwards.
3. Narrow single-route RL can raise teacher scores and crash student editing.

## Empirical Highlights
−44.5% active train time vs full-rollout; T2I +3.7%; eight-route editing +9.3%; diagnostic +15.5%; equal-compute up to +17.4%. Project `https://worldbench.github.io/Rethinking-OPD-DM/` (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.39838`
- Project: `https://worldbench.github.io/Rethinking-OPD-DM/`
- Code: `none found (`code_status: none`).`
