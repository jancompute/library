---
id: paper:stopped-sum
type: paper
title: 'Which Way Does the Bias Go? The Implied Objectives of Reward-Dependent Sampling in RLVR'
authors:
- Xiangyu Zhang
year: 2026
month: 12
arxiv_id: '2612.14065'
url: https://arxiv.org/abs/2612.14065
methods:
- method:stopped-sum
cites:
- paper:minimax-m1
- paper:ngu
- paper:thinkprior
- paper:c-grpo
- paper:dapo
tags:
- rlvr
- sampling
- dapo
- active
---

# Stopped-sum

## Abstract Summary
An implied-objective calculus for GRPO-family trainers. DAPO's refill of all-correct / all-incorrect groups is theoretically weight-neutral. Sampling until both outcomes appear, plus a predictable baseline, induces \(\mathrm{logit}(p)-p\) instead of the usual group-relative score.

## Key Contributions
1. Stopped-sum until both outcomes, not DAPO refill.
2. Predictable baseline accounts for most of the measured gain.
3. Distinct from NGU / ThinkPrior / C-GRPO / CISPO.

## Empirical Highlights
Qwen2.5-Math-1.5B LoRA, \(B=24\), \(c=8\). Hard 30k-cap MATH500 pass@1 0.463 vs GRPO 0.382. Uncapped +5.7 MATH500 \([+4.8,+6.7]\). MATH L3–5 MATH500 0.434 vs GRPO 0.373 vs RA 0.339. Of 8.8 pp, 5.5 is the predictable baseline and 3.3 is stopping. JHU. No public GitHub.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.14065`
- Code: none found
