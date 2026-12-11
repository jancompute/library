---
id: paper:care-opd-flow
type: paper
title: 'CARE-OPD: CAlibrated Reward Extrapolation for Multi-Teacher On-Policy Distillation of Flow-Matching Models'
authors:
- Tiankuo Hou
- Zhong Fan
- Ronghui Mu
- Xiaoyang Wang
year: 2026
month: 12
arxiv_id: '2612.16783'
url: https://arxiv.org/abs/2612.16783
venue: AAAI 2027
methods:
- method:care-opd-flow
cites:
- paper:care-opd
- paper:open-mopd
- paper:lmopd
- paper:harmony
- paper:diffusion-opsd
- paper:prefixopd
tags:
- distillation
- flow
- multi-teacher
- active
---

# CARE-OPD: CAlibrated Reward Extrapolation for Multi-Teacher On-Policy Distillation of Flow-Matching Models

## Abstract Summary
CARE-OPD-flow distills several reward-specialist flow teachers into one student by extrapolating each teacher past the student: \(\tilde{\mu}_{m,j}=\mu_{\mathrm{ref}}+\lambda_m(\mu_m-\mu_{\mathrm{ref}})\). \(\lambda_m=1\) recovers DiffusionOPD. Distinct from prefix-replay `method:care-opd` (`arXiv:2611.34756`).

## Key Contributions
1. Per-teacher reward extrapolation for multi-teacher flow OPD.
2. Single-point and dense variants; student can exceed teachers on OCR / GenEval with no PickScore cost.
3. GitHub `tankuccino/CARE-OPD` 404 at ingest (`code_status: announced`).

## Empirical Highlights
SD3.5-M LoRA r=32. Dense CARE-OPD Pick / OCR / GenEval 23.70 / 95.09 / 97.00 in 4.1h vs teachers 23.70 / 93.77 / 95.08 vs DiffusionOPD 23.69 / 93.29 / 95.32 vs DanceOPD 23.68 / 93.54 / 93.23 vs Flow-OPD 23.44 / 90.30 / 94.68. Single-point 23.68 / 95.01 / 97.19 in 1.3h. University of Exeter. AAAI 2027.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.16783`
- Code announced: `https://github.com/tankuccino/CARE-OPD` (404 as of 2026-12-11)
