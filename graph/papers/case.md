---
id: paper:case
type: paper
title: 'CASE: Competence-Aware Selection with Error-targeted generation'
authors:
- Yilei Zhao
- Wentao Zhang
- Xuan Wang
- Lei Xiao
- Wei Yang Bryan Lim
year: 2026
month: 12
arxiv_id: '2612.06757'
url: https://arxiv.org/abs/2612.06757
methods:
- method:case
cites:
- paper:magicbeanstalk
- paper:ngu
- paper:thinkprior
- paper:minimax-m1
tags:
- grpo
- curriculum
- rlvr
- active
---

# CASE

## Abstract Summary
CASE keeps mixed-outcome GRPO groups and, for all-fail groups, asks a teacher to write verified intermediate problems that sit on the competence boundary. Training uses GRPO with executable rewards. Distinct from MagicBeanStalk / NGU / ThinkPrior / Frontier-OPD.

## Key Contributions
1. Mixed-outcome boundary selection instead of dropping all-fail or all-success groups.
2. Teacher-generated verified intermediate problems from failed rollouts.
3. GRPO on the resulting competence-aware mix.

## Empirical Highlights
Qwen-3.5-9B +7.69 pp OOD pass@1 vs base on code/math/finance. Code: github.com/ElaineZhao92/CASE (`code_status: released`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.06757`
- Code: `https://github.com/ElaineZhao92/CASE`
