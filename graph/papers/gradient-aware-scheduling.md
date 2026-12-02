---
id: paper:gradient-aware-scheduling
type: paper
title: 'Gradient-Aware Scheduling: Coupling Curriculum and Staleness for Async Reinforcement Learning'
authors:
- Xinyu Zhang
year: 2026
month: 12
arxiv_id: '2612.00091'
url: https://arxiv.org/abs/2612.00091
methods:
- method:sao
cites:
- paper:sao
tags:
- async-rl
- claim-note
- agentic
---

# Gradient-Aware Scheduling: Coupling Curriculum and Staleness for Async Reinforcement Learning

## Abstract Summary
Replication/refutation of original Gradient-Aware Scheduling. The original coupling rule fails. Practical recipe: record behavior logp, clip, keep data. Not a library method. Distinct from SAO / DLC / Sampler Replay / Grace.

## Key Contributions
1. 348 runs on eight H200s.
2. Without a behaviour-policy ratio, collapse 7/26 at lags 2–16.
3. With clipped ratio, lags ≤8 cost nothing; lags 16/32 cost 2.5 / 7.7 on-policy pass.

## Empirical Highlights
Divergence ∝ L^0.98 τ^1.30. Unfiltered async matches sync and is 1.9× faster. Original GAS coupling is not a library node. No public GitHub (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.00091`
- Code: `none found (`code_status: none`).`
