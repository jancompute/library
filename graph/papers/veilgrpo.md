---
id: paper:veilgrpo
type: paper
title: 'VeilGRPO: Observation-Masked GRPO for Robust Multi-Turn LLM Agents'
authors:
- Jianwei Sun
- Jiaxuan Xie
- Shichen Yang
- Wenhui Luo
- Yifeng He
- Xuan Ji
- Blaze Zhang
- Alex Wei
year: 2026
month: 12
arxiv_id: '2612.05497'
url: https://arxiv.org/abs/2612.05497
methods:
- method:veilgrpo
cites:
- paper:canopy
- paper:sao
- paper:recap
- paper:suffice
- paper:foldgrpo
tags:
- grpo
- observation-masking
- multi-turn
- agentic-rl
- active
---

# VeilGRPO

## Abstract Summary
VeilGRPO samples full-context multi-turn trajectories and, at the GRPO update, randomly masks tool observations while dropping the immediately following response from the loss. Distinct from CANOPY / SAO / RECAP / SuffiCE / FoldGRPO.

## Key Contributions
1. Full-context sampling with observation masking only at the update.
2. Exclusion of the response immediately after a masked observation from the loss.
3. Latest-obs / latest-step robustness on WebShop and ALFWorld.

## Empirical Highlights
WebShop latest-obs 4.60%→43.87%; ALFWorld latest-step 16.42%→63.43% vs full-context GRPO. No public GitHub (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.05497`
- Code: none found
