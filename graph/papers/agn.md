---
id: paper:agn
type: paper
title: 'Adaptive Group Number'
authors:
- Zhijie Xia
- Samuel Oliveira
- Haruto Tanaka
- A. Rupam Mahmood
year: 2026
month: 12
arxiv_id: '2612.11064'
url: https://arxiv.org/abs/2612.11064
methods:
- method:agn
cites:
- paper:endogenous-forgetting-rl
- paper:tar-rlvr
- paper:minimax-m1
tags:
- grpo
- forgetting
- rlvr
- active
---

# Adaptive Group Number

## Abstract Summary
AGN reallocates a fixed GRPO answer budget from decided prompts onto undecided ones near the plateau, with a second-moment correction so Adam does not rescale the noise back up. Distinct from endogenous-forgetting-rl replay and TAR.

## Key Contributions
1. Within-task forgetting measurement that subtracts sampling-error chance.
2. Forgetting tracks update noise after the plateau, not expected update.
3. Adaptive Group Number at fixed compute.

## Empirical Highlights
At 3× default LR, AGN removes two thirds of the forgetting on Qwen3-0.6B under Dr.GRPO and ends +2.4 val acc. Also Qwen3-1.7B, Llama-3.2-1B-Instruct, PPO, and DAPO. No public code.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.11064`
- Code: none found
