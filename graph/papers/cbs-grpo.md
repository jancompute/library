---
id: paper:cbs-grpo
type: paper
title: 'Critical Batch Size for LLM Policy Optimization'
authors:
- Rachit Bansal
- Clara Mohri
- Natalie Abreu
- David Alvarez-Melis
- Sham Kakade
year: 2026
month: 12
arxiv_id: '2612.07110'
url: https://arxiv.org/abs/2612.07110
methods:
- method:cbs-grpo
cites:
- paper:minimax-m1
- paper:scalerl
- paper:two-clocks-rlvr
- paper:ngu
- paper:thinkprior
tags:
- grpo
- batch-size
- rlvr
- active
---

# CBS-GRPO

## Abstract Summary
Measures the critical batch size (CBS) for on-policy GRPO, decomposing gradient noise into between-prompt and within-prompt terms. Scaling the number of prompts reduces both; scaling rollouts per prompt reduces only the latter. Distinct from CISPO / two-clocks-rlvr / NGU / ThinkPrior.

## Key Contributions
1. Noise-scale CBS model for GRPO along prompt vs rollout axes.
2. Empirically, prompt scaling stays inverse in steps-to-target to a larger batch than rollout scaling.
3. Fastest LR grows as about sqrt(B) along prompts and is near-constant along rollouts.

## Empirical Highlights
Qwen2.5-Math-1.5B-Instruct on DAPO, AIME 1983–2024 steps to 50% mean@1: fitted CBS B*≈3.6k prompts (N*≈58k sequences) vs K*≈60 rollouts (N*≈7.7k sequences). From B=128, K=16 (157 steps), doubling prompts → 87 steps; doubling rollouts → 125 steps. No public GitHub (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.07110`
- Code: none found
