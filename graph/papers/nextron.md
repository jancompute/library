---
id: paper:nextron
type: paper
title: 'NexTron: Next-Generation Training Engine for Frontier Models'
authors:
- Eric Zhengqing Yuan
- Jiahao Nick Li
- Evelyn Qin Zhang
year: 2026
month: 12
arxiv_id: '2612.20313'
url: https://arxiv.org/abs/2612.20313
methods:
- method:nextron
cites:
- paper:miles
- paper:coroll
- paper:nemo-dcr
- paper:tide
tags:
- systems
- rl
- pretrain
- active
---

# NexTron: Next-Generation Training Engine for Frontier Models

## Abstract Summary
Keep persistent train state in host RAM and treat HBM as a working set. One engine for dense/MoE pretrain and GRPO. Physion Labs.

## Key Contributions
1. RAM-centric persistent states with an HBM working set.
2. GPU-agnostic layout for pretrain and GRPO.
3. Public SDK `Physion-Labs/nextron-python` is a cloud client, not the engine (`code_status: announced`).

## Empirical Highlights
Up to 54.9% MFU BF16. 1.13–6.6× Megatron Bridge per-GPU. Qwen3.8-27B GRPO on 16 GPUs: 1.30× veRL FSDP2 / 2.19× veRL Megatron / 3.26× Miles. 2.8T Kimi-K3.1-Pro 1M ctx.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.20313`
- SDK (not the engine): `https://github.com/Physion-Labs/nextron-python`
