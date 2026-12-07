---
id: paper:vista-mopd
type: paper
title: 'VISTA: Efficient Multi-Teacher On-Policy Distillation via Routing-Preserving Importance Sampling'
authors:
- Lingyuan Liu
- Mengxiang Zhang
year: 2026
month: 12
arxiv_id: '2612.07534'
url: https://arxiv.org/abs/2612.07534
methods:
- method:vista-mopd
cites:
- paper:opd
- paper:open-mopd
- paper:mopd-router
- paper:rds-mopd
- paper:vista
tags:
- mopd
- distillation
- importance-sampling
- active
---

# VISTA-MOPD

## Abstract Summary
MUST NOT reuse slug `vista`. This VISTA is routing-preserving importance sampling for multi-teacher OPD (MOPD), not gold-solution privileged OPSD. Each step evaluates the routed teacher plus p auxiliary teachers (1+p evals independent of pool size K). Distinct from method:vista / Open-MOPD / MOPD-Router / RDS-MOPD.

## Key Contributions
1. Routing-preserving IS for MOPD: keep the routed teacher, sample p auxiliaries.
2. Cost 1+p teacher evals, independent of K.
3. Recovers most of the exact-pool MOPD gain at a fraction of evals.

## Empirical Highlights
Qwen2.5: 97.3% of exact-pool recovery with 1.50 vs 3 teacher evals. No public GitHub (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.07534`
- Code: none found
