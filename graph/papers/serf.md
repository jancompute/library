---
id: paper:serf
type: paper
title: Simple Endpoint Reward Finetuning
authors:
- Romeo Passaro
- Francesco M. Ruscio
- Ishan Nath
- Jeongjae Lee
- Michael M. Bronstein
- Avishek Joey Bose
- Alexander Tong
year: 2026
month: 11
arxiv_id: '2611.36026'
url: https://arxiv.org/abs/2611.36026
methods:
- method:serf
cites:
- paper:diffusion-opsd
- paper:self-opd
- paper:mend
- paper:itdm
- paper:edmd
tags:
- diffusion
- reward-alignment
- active
---

# Simple Endpoint Reward Finetuning

## Abstract Summary
SERF turns an endpoint reward gradient into a regression target at independently re-noised states. Sample an image, compute the reward gradient, re-noise, and regress velocity toward the reference velocity plus that endpoint gradient. No backpropagation through time. Distinct from DiffusionOPSD, Self-OPD, MEND, iTDM, and eDMD.

## Key Contributions
1. Endpoint-only reward finetuning via re-noise then velocity regression.
2. Works with as few as five ODE sampling steps per training rollout.
3. Code francescoshox/simple-endpoint-reward-finetuning.

## Empirical Highlights
SD3.5-M LoRA on PickScore / HPSv2.1 in ~3 GPU hours. ~13× faster than Adjoint Matching to comparable HPSv2.1. Lowest FID and highest CLIPScore at matched optimized reward vs RSM / VGG-Flow / DRaFT-LV / AM. GenEval overall 67.37% after HPSv2.1 vs frozen base 63.34%. Does not retarget DiffusionOPSD or Self-OPD.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.36026`
- Code: `https://github.com/francescoshox/simple-endpoint-reward-finetuning`
