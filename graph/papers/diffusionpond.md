---
id: paper:diffusionpond
type: paper
title: 'DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models'
authors:
- Zhenglin Cheng
- Peng Sun
- Jun Xie
- Jiacheng Liu
- Jiaming Liu
- Jiaqi Wang
- Tao Lin
year: 2026
month: 12
arxiv_id: '2612.03900'
url: https://arxiv.org/abs/2612.03900
methods:
- method:diffusionpond
cites:
- paper:fewsteprl
- paper:diffusion-opsd
- paper:self-opd
- paper:serf
- paper:varl
- paper:prefixopd
- paper:shadow-posterior-matching
tags:
- diffusion
- few-step
- online-rl
- distribution-matching
- active
---

# DiffusionPOND

## Abstract Summary
Few-step diffusion models need online RL that does not depend on a teacher, a reward gradient, or a likelihood. DiffusionPOND matches the student against positive and negative rollouts under a distribution-matching objective. Distinct from FewStepRL host ports / DiffusionOPSD / Self-OPD / SERF / VaRL / PrefixOPD / SPM.

## Key Contributions
1. Online few-step diffusion RL via positive/negative distribution matching.
2. No teacher, reward-gradient, or likelihood term in the update.
3. Same recipe scales from SD3.5-M-Turbo through Wan2.1 14B and MiniMax-H3 33B, and also reinforces autoregressive video models.

## Empirical Highlights
SD3.5-M-Turbo NFE=4 leads few-step on 6/7 metrics. Wan2.1 1.3B VBench 84.25. Wan2.1 14B Gemini-judged +20.1% vs 4-step init / +10.9% vs 50-step base. MiniMax-H3 33B at NFE=6. Code Tencent-TEXCH/DiffusionPOND (`code_status: released`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.03900`
- Code: `https://github.com/Tencent-TEXCH/DiffusionPOND` (`code_status: released`)
- Models: `https://huggingface.co/Tencent-TEXCH/DiffusionPOND`
- Project: `https://zhenglin-cheng.com/diffusion_pond`
