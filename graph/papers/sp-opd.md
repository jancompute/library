---
id: paper:sp-opd
type: paper
title: 'SP-OPD: Safety-Preserving On-Policy Distillation via Gradient-Guided Token Masking'
authors:
- Yichen Sun
- Qirui Liu
- Yan Wang
- Xuekun Zhang
- Jianan Lin
- Linbo Jiang
- Zhixuan Chu
- Kui Ren
year: 2026
month: 12
arxiv_id: '2612.12969'
url: https://arxiv.org/abs/2612.12969
methods:
- method:sp-opd
cites:
- paper:opd
- paper:opd-safety-backdoor
- paper:native-safety-opd
tags:
- distillation
- opd
- safety
- active
---

# SP-OPD

## Abstract Summary
On-policy distillation on benign task data can raise compliance with harmful queries. Safety methods built for SFT token-likelihood on fixed demos do not transfer to teacher–student matching on student trajectories. SP-OPD scores the local safety impact of each token-level KL term against a safety reference and masks conflicting terms under a supervision budget (N=4, ρ=0.10, β=0.05).

## Key Contributions
1. Gradient-guided token mask that keeps most task OPD while dropping safety-conflicting KL terms.
2. Safety-reference objective evaluated on the current student, not a frozen SFT replay.
3. Complements `paper:opd-safety-backdoor` (poison ASR) and `paper:native-safety-opd` (small-to-large safety reuse) with a trainer, not a warning.

## Empirical Highlights
Qwen3-1.7B Biology SDFT 80.00 util / StrongREJECT 17.57 → SP-OPD 76.00 / 7.99; Chem 64.89 / 13.10 → 61.93 / 6.07; Physics 67.50 / 22.04 → 67.50 / 8.63. ToolAlpaca OPD(RL) 54.64 / 43.45 ASR → 53.61 / 36.42 (base ASR); WebShop 58.71 / 49.20 → 49.29 / 36.10; Search-QA avg 33.03 / 43.13 → 32.76 / 38.66. Overhead 0.095→0.141 GPU·h, 61.93→84.82 GiB. No public GitHub.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.12969`
- Code: none found
