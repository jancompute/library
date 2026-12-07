---
id: paper:dwc
type: paper
title: 'Distillation Without Completion: Decoupling On-Policy Distillation from Full Vocabularies and Full Rollouts'
authors:
- Yuyang Zhang
- Yuxin Li
year: 2026
month: 12
arxiv_id: '2612.07748'
url: https://arxiv.org/abs/2612.07748
methods:
- method:dwc
cites:
- paper:opd
- paper:flash-opd
- paper:sh-opd
- paper:sparse-teacher-support
- paper:resopd
tags:
- opd
- distillation
- throughput
- active
---

# DWC

## Abstract Summary
Distillation Without Completion (DWC) decouples OPD from full-vocabulary KL and from waiting for complete rollouts. It uses K-way restricted forward KL on student-sampled candidates plus windowed rollouts with lagged actor sync. Distinct from Flash-OPD / SH-OPD / Sparse Teacher Support / ResOPD.

## Key Contributions
1. K-way restricted FKL over student-sampled candidates instead of |V|-way projections.
2. Windowed rollouts with stochastic boundary stopping and prefix reuse.
3. Lagged actor sync with sync-boundary termination to keep KV caches.

## Empirical Highlights
Qwen3-4B-Instruct-2507 → Qwen3-1.7B on 12,800 DAPO-Math prompts, 1×H100: +29.1% supervised token throughput (3,634 vs 2,814 obs/GPU-s), 1.61× wall-clock (3.32 vs 5.36 h), six-benchmark math average 53.41%→55.02%. Code: github.com/dwe-lab/DWC (`code_status: released`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.07748`
- Code: `https://github.com/dwe-lab/DWC`
