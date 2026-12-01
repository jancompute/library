---
id: paper:fork-preference-distillation
type: paper
title: Fork Preference Distillation
authors:
- Jingwei Song
- Haofeng Xu
- Jiacheng Liu
- Qian Xu
- Linfeng Zhang
year: 2026
month: 11
arxiv_id: '2611.39843'
url: https://arxiv.org/abs/2611.39843
methods:
- method:fork-preference-distillation
cites:
- paper:opd
- paper:branchopd
- paper:saki
- paper:routeopd
tags:
- opd
- sampled-token
- active
---

# Fork Preference Distillation

## Abstract Summary
Sampled-token OPD scores only the token the student sampled, so discouraging a bad choice does not say what should replace it. FPD adds Bradley-Terry at decision forks between a strong teacher and a frozen foil. Distinct from BranchOPD, SAKI, and RouteOPD.

## Key Contributions
1. Fork BT over two teacher/foil candidates even when neither is sampled.
2. Two-token analysis: vanilla Θ(1/(ε log(1/ε))) vs FPD O(log(1/ε)/λ).
3. Cross-domain specialist as foil in three-domain MOPD.

## Empirical Highlights
Qwen3-1.7B vs 4B/8B teachers +3.0 / +8.4 seven-bench avg vs vanilla OPD. Qwen3-4B three-domain +4.6; stable 240 updates vs vanilla degenerates ~180. No public GitHub as of 2026-12-01 (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.39843`
- Code: `none found (`code_status: none`).`
