---
id: paper:seqsc
type: paper
title: 'Sequence-Level Score Centering Stabilizes Off-Policy LLM Reinforcement Learning'
authors:
- Ruixiang Zhang
year: 2026
month: 12
arxiv_id: '2612.02448'
url: https://arxiv.org/abs/2612.02448
methods:
- method:seqsc
cites:
- paper:gspo
- paper:sapo
- paper:score-centering-pg
- paper:rsc
- paper:trace
- paper:grace
tags:
- rlvr
- score-centering
- sequence-level
- mismatch
- active
---

# Sequence-Level Score Centering

## Abstract Summary
Token-level score centering leaves drift under sequence-level importance weights because each token also shifts the sequence ratio. SeqSC replaces post-hoc bounds with optional stopping on a mean-one running ratio so expected weights stay closed-form at every prefix. Distinct from token-level SC / RSC / Grace / TRACE.

## Key Contributions
1. Exact sequence-level score centering via optional stopping of a mean-one running ratio.
2. Drop-in loss for Seq-TIS, GSPO, and TOPR with no extra per-step cost.
3. Zero collapses under quantized, noisy, and stale samplers from 4B to 30B.

## Empirical Highlights
Fifteen mismatch settings: SeqSC vs SC +14.6 Seq-TIS / +12.7 GSPO / +6.6 TOPR. TOPR + SeqSC highest overall accuracy 73.4%. Qwen3-30B-A3B without routing replay GSPO + SeqSC 54.8% eval; matches GSPO + SC in 55% of the steps. Step time within 1% of SC. No public GitHub (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.02448`
- Code: `none found (`code_status: none`).`
