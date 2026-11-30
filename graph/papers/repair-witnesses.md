---
id: paper:repair-witnesses
type: paper
title: 'Failed Rollouts Still Teach: Teacher-Free Supervision for Code Repair'
authors:
- Chenyu Zhou
- Qiliang Jiang
- Shuning Wu
- Xu Zhou
year: 2026
month: 11
arxiv_id: '2611.35651'
url: https://arxiv.org/abs/2611.35651
methods:
- method:repair-witnesses
cites:
- paper:minimax-m1
- paper:verigate
- paper:splice
- paper:graft
- paper:projected-distillation
- paper:srd
tags:
- rlvr
- code-repair
- all-fail
- active
---

# Failed Rollouts Still Teach: Teacher-Free Supervision for Code Repair

## Abstract Summary
Most GRPO code-repair updates have uniform rewards (78–98% all-zero advantages on HumanEval+). Repair witnesses supervise each failed proposal with the nearest verified program in a bank under canonical token edit distance. The bank bootstraps from the model's own passing proposals; no teacher or gold reference is required. Distinct from VeriGate (process gating), SPLICE / GRAFT (all-fail salvage), projected-distillation (edit failed traces toward a teacher), and SRD (hindsight-to-foresight).

## Key Contributions
1. Nearest-verified-program SFT target for failed GRPO rollouts.
2. Offline / online / success-projected operating points from one retrieval rule.
3. Self-bootstrapped banks beat curated EvalPlus references on HumanEval+ for functions that begin with a self-generated program.

## Empirical Highlights
Online witnesses beat GRPO in all 19 settings (five benchmarks, ten models, 1.7B–32B). HumanEval+ T=0.2 repair 73.2–82.2%, 37.1–58.2 points above GRPO. Qwen3-14B self-bootstrapped Hanoi-Hard 93.6% in 230 verifier calls vs GRPO 68.3% in 1,600; 6.5× less training GPU time. Cold-start functions with a self-generated program: MBPP+ Qwen3-1.7B 52.1% vs GRPO 0.9%; LiveCodeBench Qwen3-8B 47.1% vs 3.8%. No public GitHub as of 2026-11-30 (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.35651`
- Code: `none found (`code_status: none`).`
