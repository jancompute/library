---
id: paper:powerrl
type: paper
title: Learning Controllable Trade-offs in Language Models
authors:
- Xuecheng Liu
- Xinyi Yang
- Stefano Viel
- Daman Arora
- Fahim Tajwar
- Andrea Zanette
year: 2026
month: 12
arxiv_id: '2612.17821'
url: https://arxiv.org/abs/2612.17821
methods:
- method:powerrl
cites:
- paper:harmony
- paper:corrgrpo
- paper:dara
- paper:lambdamix
tags:
- multi-reward
- rl-alignment
- active
---

# Learning Controllable Trade-offs in Language Models

## Abstract Summary
Linear multi-reward RL does not re-emphasize a lagging objective. Concave power utilities uniquely induce a stable, scale-invariant balance. PowerRL implements this as an advantage rewrite and trains one preference-conditioned policy.

## Key Contributions
1. Characterization of power utilities as the unique stable, scale-invariant separable family.
2. Closed-form group estimator for binary and continuous rewards.
3. One-stage preference-conditioned training.

## Empirical Highlights
Largest Pareto hypervolume on all seven benches vs GDPO, ORBIT, PreciseCoder, and AnySearch. AIME24 / AIME25 / MMLU-Pro HV 0.356 / 0.275 / 0.395 vs ORBIT 0.319 / 0.243 / 0.377. Mid preference AIME25 29.0 at 3.3K tokens vs ORBIT 26.0 at 4.9K. Carnegie Mellon / Tufa Labs. Project page only.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.17821`
- Project: `https://zanette-labs.github.io/PowerRL/`
- GitHub: `https://github.com/Zanette-Labs/PowerRL` (project page, `code_status: announced`)
