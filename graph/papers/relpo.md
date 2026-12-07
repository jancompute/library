---
id: paper:relpo
type: paper
title: 'ReLPO: Resolution-Lifted Policy Optimization for Autoregressive–Diffusion Language Models'
authors:
- Junde Wu
- Jiayuan Zhu
- Minhao Hu
- Weixiang Shen
- Fenglin Liu
- Jiazhen Pan
- Qirong Ho
- Min Xu
year: 2026
month: 12
arxiv_id: '2612.06768'
url: https://arxiv.org/abs/2612.06768
methods:
- method:relpo
cites:
- paper:a2d
- paper:forkgrpo
- paper:justopd
- paper:canvasanneal
- paper:remar
tags:
- diffusion-lm
- rl
- grpo
- active
---

# ReLPO

## Abstract Summary
ReLPO trains AR–diffusion language models with a resolution-lifted critic: one shared potential (RLOV) over completion fibers instead of a conventional token critic or separate per-resolution potentials. Distinct from ForkGRPO / CanvasAnneal / A2D / JustOPD / ReMaRL.

## Key Contributions
1. RLOV: one shared potential over completion fibers of an AR–diffusion LM.
2. Improves every of six diffusion / AR–diffusion backbones in the paper.
3. Beats eight RL baselines on the Evo backbone.

## Empirical Highlights
Evo backbone 52.5→59.7 vs strongest of eight RL baselines 56.4; separate potentials 57.7; conventional critic 58.7. No public GitHub (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.06768`
- Code: none found
