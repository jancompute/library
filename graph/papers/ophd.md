---
id: paper:ophd
type: paper
title: 'Off-Policy Hindsight Distillation'
authors:
- Sarthak Harne
- Yash Pandya
- Akshay Nambi
year: 2026
month: 12
arxiv_id: '2612.08251'
url: https://arxiv.org/abs/2612.08251
methods:
- method:ophd
cites:
- paper:opd
- paper:open-mopd
- paper:srd
- paper:rollout-reuse
- paper:care-opd
tags:
- distillation
- opd
- off-policy
- active
---

# Off-Policy Hindsight Distillation

## Abstract Summary
OPHD trains a teacher with GRPO and a student that replays the teacher's batches under importance sampling, with look-ahead frozen-teacher token scores. Distinct from live reverse-KL OPD, Rollout Reuse, SRD, and CARE-OPD.

## Key Contributions
1. Off-policy replay of teacher GRPO batches instead of regenerating student rollouts.
2. Look-ahead frozen teacher scores tokens on student prefixes.
3. Mixed-domain MOPHD variant that shares one teacher pool.

## Empirical Highlights
Qwen3-8B thinking-mode mixed-domain MOPHD (D) 38.9% vs GRPO 35.7 / MOPD 36.9 / OPD 35.8 at 1.15× vs 1.99–2.01× step time. OPHD (V+D) ATC 29.9→38.4 (+8.5). IF MOPHD 44.6 vs GRPO 40.2. No public code.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.08251`
- Code: none found
