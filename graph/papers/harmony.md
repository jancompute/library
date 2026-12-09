---
id: paper:harmony
type: paper
title: 'Harmony without Uniformity: Towards Weight-Free Multi-Reward Reinforcement Learning'
authors:
- Xu Ma
- Yitian Zhang
- Xiaohang Zhan
- Yilin Wang
- Ding Liu
- Yuqian Zhou
- Difan Liu
- Yiqun Mei
- Zihan Wang
- Songtao Xu
- Yun Fu
year: 2026
month: 12
arxiv_id: '2612.11922'
url: https://arxiv.org/abs/2612.11922
methods:
- method:harmony
cites:
- paper:corrgrpo
- paper:dara
- paper:diffusion-opsd
- paper:self-opd
tags:
- multi-reward
- rl-alignment
- diffusion
- active
---

# Harmony

## Abstract Summary
Weighted sums of (normalized) rewards let easily optimized objectives dominate. Harmony never scalarizes: it judges each sample by the region of reward space it dominates and trains the policy to enlarge that dominance volume. A Lagrangian form (Harmony-λ) hits a specified reward target without hand-set weights.

## Key Contributions
1. Weight-free multi-reward RL via dominance volume / percentile product.
2. Weakest-reward bound that re-emphasizes the sample's lowest-ranked reward each iteration.
3. Lagrangian Harmony-λ for target-constrained rewards (OCR, safety floors).

## Empirical Highlights
T2I SD3.5-M DiffusionNFT host: PickScore 23.83 / ImageReward 1.41 vs CorrGRPO-norm 22.64 / 1.19; weakest-reward 0.93 of best vs 0.72 / 0.67. Safe RLHF: most helpful vs every baseline (75.3% GPT-4o); over-refusal 1.2% vs weighted sum 60.0% / CorrGRPO 98.4%. Harmony-λ safety 96.6% vs 96.4% with +4.0 helpful. Code announced at github.com/ma-xu/Harmony.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.11922`
- Code: `https://github.com/ma-xu/Harmony` (`code_status: announced`)
- Project: `https://ma-xu.github.io/Harmony/`
