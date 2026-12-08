---
id: paper:transport-kl
type: paper
title: 'Transport KL'
authors:
- Ximeng Meng
- Han Yang
- Tianpei Yang
year: 2026
month: 12
arxiv_id: '2612.08976'
url: https://arxiv.org/abs/2612.08976
methods:
- method:transport-kl
cites:
- paper:trace
- paper:triage
- paper:grace
- paper:gumbel-substitution
tags:
- train-rollout-mismatch
- kl
- rl-alignment
- active
---

# Transport KL

## Abstract Summary
Transport KL / HCT is a sampler-side KL that transports the rollout distribution toward the trainer instead of clipping IS on the trainer. Distinct from TRACE, TRIAGE, DLC, RSC, Grace, Gumbel Substitution, and Sampler Replay.

## Key Contributions
1. Sampler-side transport KL rather than trainer-side IS clip.
2. HCT and HCT-SG schedules on code RLVR under mismatch.
3. LiveCodeBench transfer from TACO/DeepCoder.

## Empirical Highlights
Qwen3-4B TACO/DeepCoder → LiveCodeBench 279: cycle 300 HCT 43.37/52.69 vs No KL +2.51/+1.43; HCT-SG peak cycle 275 44.53/53.76. No public code.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.08976`
- Code: none found
