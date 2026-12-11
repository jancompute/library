---
id: paper:flowrdm
type: paper
title: Flow Model Post-Training as Representation Distribution Matching
authors:
- Lan Feng
- Peter Karkus
- Maximilian Igl
- Yuxiao Chen
- Daniel Dauner
- Alexander Naumann
- Jef Packer
- Wenhao Ding
- Xiangyu Chen
- Alexandre Alahi
- Boris Ivanovic
- Marco Pavone
year: 2026
month: 12
arxiv_id: '2612.16508'
url: https://arxiv.org/abs/2612.16508
methods:
- method:flowrdm
cites:
- paper:diffusionart
- paper:diffusion-opsd
- paper:self-opd
tags:
- diffusion
- flow
- post-training
- active
---

# Flow Model Post-Training as Representation Distribution Matching

## Abstract Summary
FlowRDM post-trains a flow model by matching each prompt/state group to its reward-weighted distribution in fixed features. High-reward samples steer updates without reward gradients. Linear-kernel latent MMD recovers DiffusionART's group direction as a special case.

## Key Contributions
1. Representation distribution matching as a unified flow post-train objective (images, video, world models, driving, humanoid).
2. Per-task kernel / representation / grouping recipes on the same matching update.
3. Code at `vita-epfl/FlowRDM`.

## Empirical Highlights
SD3.5-M total reward 2.014→3.215 (+59.7%); FLUX.1-dev 3.198 vs DiffusionART 3.106 / DiffusionNFT 2.995. Wan2.2 VideoReward 0.52 vs DiffusionART 0.22 at ~200 GPU-h. Cosmos3-Super / Nano Physics-IQ Verified 67.8 / 63.7 vs 65.5 / 61.8. Driving 1.89→2.75 km. NVIDIA / EPFL.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.16508`
- Code: `https://github.com/vita-epfl/FlowRDM`
- Project: `https://alan-lanfeng.github.io/FlowRDM-website/`
