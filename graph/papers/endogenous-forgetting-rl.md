---
id: paper:endogenous-forgetting-rl
type: paper
title: Endogenous Forgetting in On-Policy Reinforcement Learning
authors:
- Jingyan Shen
- Stephanie Milani
- Akshay Krishnamurthy
- Jordan T. Ash
year: 2026
month: 11
arxiv_id: '2611.35529'
url: https://arxiv.org/abs/2611.35529
methods:
- method:cispo
cites:
- paper:minimax-m1
- paper:tar-rlvr
tags:
- rlvr
- forgetting
- replay
- gotcha
- active
---

# Endogenous Forgetting in On-Policy Reinforcement Learning

## Abstract Summary
On-policy RL forgets earlier successful strategies even when prompts are i.i.d. Ordered SFT on successful RL traces forgets more than shuffled SFT. Successful-trajectory replay mitigates the drop and keeps comparable or higher pass@1 with better coverage. Distinct from TAR (diversity replay). Models: Qwen2.5-3B, Llama-3.2-3B-Instruct, Qwen3-1.7B-Base on KK, POLARIS math, and MBPP+. Does not retarget CISPO.

## Key Contributions
1. Endogenous forgetting is not only non-stationary prompt order.
2. Ordered SFT on successful traces is a worse rehearsal than shuffled SFT.
3. Successful-trajectory replay is the mitigation.

## Empirical Highlights
Forgetting appears under i.i.d. prompts. Replay recovers coverage while holding pass@1. Distinct from TAR diversity replay. No public GitHub as of 2026-11-30.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.35529`
- Code: `none found (`code_status: none`).`
