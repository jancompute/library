---
id: paper:trsd
type: paper
title: 'Trust-Region Constrained Self-Distillation Fine-Tuning'
authors:
- Yiteng Mao
- Wendi Li
- Sharon Li
year: 2026
month: 12
arxiv_id: '2612.08430'
url: https://arxiv.org/abs/2612.08430
methods:
- method:trsd
cites:
- paper:dco
- paper:instructreplay
- paper:synthself
- paper:tune-for-retention
tags:
- sft
- self-distillation
- continual-learning
- active
---

# Trust-Region Constrained Self-Distillation Fine-Tuning

## Abstract Summary
TRSD fine-tunes under a trust-region constraint on self-distillation so sequential domain SFT retains instruction following. Distinct from DCO, InstructReplay, SynthSelf, and Tune for Retention.

## Key Contributions
1. Trust-region constrained self-distillation instead of unconstrained SDFT.
2. Sequential domain retention after Medical then Science.
3. 311-config joint-vs-SDFT comparison.

## Empirical Highlights
Qwen2.5-7B-Instruct Medical FKL IFEval 48.56→60.91, Acc 40.20→40.90; Tool Use Hellinger Acc 62.89→72.16 / IFEval 53.14→58.08; sequential after Medical Science retain ≥67.26 vs SFT 0.99; 80.7% of 311 configs improve joint vs SDFT. Code: github.com/RicharMd/TRSD (`code_status: released`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.08430`
- Code: `https://github.com/RicharMd/TRSD`
