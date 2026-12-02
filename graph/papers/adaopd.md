---
id: paper:adaopd
type: paper
title: 'AdaOPD: Multi-Turn Adaptive On-Policy Distillation of LLM Agents with Prefix Replay'
authors:
- Xiaolin Zhou
- Jinbo Liu
- Zheng Luo
- Xiyang Hu
year: 2026
month: 12
arxiv_id: '2612.00078'
url: https://arxiv.org/abs/2612.00078
methods:
- method:adaopd
cites:
- paper:opd
- paper:care-opd
tags:
- distillation
- opd
- prefix-replay
- agentic
- active
---

# AdaOPD: Multi-Turn Adaptive On-Policy Distillation of LLM Agents with Prefix Replay

## Abstract Summary
Prefix replay of teacher histories lets multi-turn OPD skip live environment steps. AdaOPD adds adaptive history sampling and token-prefix weights from a KL projection over mixed teacher-history / student-turn states. Distinct from CARE-OPD (student-prefix replay) and ReOPD (fixed geometric decay; ReOPD is not a library node).

## Key Contributions
1. History sampler from a tempered student-to-teacher likelihood on recorded teacher outputs.
2. Detached token-prefix weight from a tempered teacher-to-student ratio on the student's preceding tokens in the current turn.
3. Same replay pool and pipeline as ReOPD; only the sampler and token multiplier change.

## Empirical Highlights
Qwen3-30B-A3B-Instruct → Qwen3-8B, 100 updates: macro-avg 58.7 vs ReOPD 57.4 vs published online OPD 56.5. +1.3 to +1.8 pp vs ReOPD at 60/100/140/200 updates. Estimated 75% lower rollout time vs fully online OPD including amortized pool scoring. Code announced (`code_status: announced`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.00078`
- Code: `announced (`code_status: announced`).`
