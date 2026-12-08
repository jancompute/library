---
id: paper:arg
type: paper
title: 'Asymmetric-Reread-GRPO'
authors:
- Jinyuan Zhang
year: 2026
month: 12
arxiv_id: '2612.11646'
url: https://arxiv.org/abs/2612.11646
methods:
- method:arg
cites:
- paper:cliff
- paper:gmts
- paper:creditfilter
- paper:mcpo
- paper:slca-grpo
tags:
- grpo
- credit-assignment
- rlvr
- active
---

# Asymmetric-Reread-GRPO

## Abstract Summary
ARG applies a frozen single-pass reread span tagger only to syntactically valid mixed-group failures, with mean-one centered token weights. Distinct from Cliff, GMTS, CreditFilter, MCPO, and SLCA-GRPO.

## Key Contributions
1. Failure-only asymmetric reread credit with exact mean-one conservation.
2. Zero extra trainable parameters and a frozen tagger.
3. 252 isolated RLVR runs on grounded generation.

## Empirical Highlights
Qwen2.5-1.5B/3B and Llama-3.2-3B: all-fact acc 67.88→75.29 (+7.42 pp) vs Uniform; commission −8.58 pp; 1.39% tagging overhead; 252 runs. Code: github.com/ModeLiberaL/asymmetric-reread-grpo (`code_status: released`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.11646`
- Code: `https://github.com/ModeLiberaL/asymmetric-reread-grpo`
