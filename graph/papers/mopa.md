---
id: paper:mopa
type: paper
title: Reconciling Conflicting Signals in LLM Post-Training
authors:
- Zhouyang Yu
- Shiqi Liu
- Zeyu He
- Feihong Zhang
- Jing Su
- Kai Yu
- Yang Guan
- Shengbo Eben Li
year: 2026
month: 11
arxiv_id: '2611.37385'
url: https://arxiv.org/abs/2611.37385
methods:
- method:mopa
cites:
- paper:opd
- paper:open-mopd
- paper:opdvr
- paper:vopd
tags:
- opd
- rlvr
- multi-signal
- active
---

# Reconciling Conflicting Signals in LLM Post-Training

## Abstract Summary
MOPA fuses three token-level signals: verifier outcome, teacher–student discrepancy, and teacher-adaptation. A Bayesian posterior mean is the surrogate advantage. 79.9% of tokens with three nonzero signals have directional conflict, so naive addition lets scale dominate. Host is veRL; τ=0.25, w_V=1, w_O=1/8, w_D=1/32. Paper γOPD / Open-MOPD numbers are not the library 83.4% bake-off. Distinct from OPDVR, DiffGate, CORD, and VOPD.

## Key Contributions
1. Three-signal fusion with a common probabilistic map instead of direct addition.
2. Direction fusion on the 79.9% conflict mass.
3. One training response per prompt vs STAPO/JustRL G=8.

## Empirical Highlights
Qwen3-4B same-size teacher-norm avg 104.06 vs γOPD +1.60. Qwen3-1.7B 78.62. Multi-teacher TotalAvg 105.76 vs γOPD +1.38. vs STAPO RLVR +6.76 accuracy / +2.65 pass rate at 4B. No public GitHub as of 2026-11-30 (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.37385`
- Code: `none found (`code_status: none`).`
