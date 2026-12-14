---
id: paper:mincpsd
type: paper
title: 'MinCPSD: Distillation of a Black-Box Model into a Thinking Model with Minimal Contrastive On-Policy Self-Distillation'
authors:
- Jiahui Li
- Chenxu Zhang
- Jin Lu
- Fei Dou
year: 2026
month: 12
arxiv_id: '2612.17933'
url: https://arxiv.org/abs/2612.17933
methods:
- method:mincpsd
cites:
- paper:vista
- paper:opd
- paper:rc-opd
- paper:air-opd
tags:
- opsd
- black-box
- distillation
- active
---

# MinCPSD

## Abstract Summary
Black-box teachers expose neither logits nor CoT. Off-policy SFT disrupts a thinking student's process; full-solution OPSD targets a trace far from the student's failed attempt. MinCPSD uses the teacher only as a trajectory diagnostician and trains against a placebo-calibrated self-teacher.

## Key Contributions
1. Non-spoiling, failure-localized guidance instead of a gold solution as privileged context.
2. Same-problem placebo calibration of the self-teacher.
3. Code at `jimmylihui/MinCPSD`.

## Empirical Highlights
On 41 AIME/HMMT problems where Qwen3-4B thinking fails all four unforced runs, one round raises pass@4 from 2 to 13 of 41 (6 to 14 for Qwen3-8B). SFT collapses. Full-solution OPSD reaches 5 and 11. Three rounds reach 17 and 20 of 41. Leads in three of four LiveCodeBench settings. University of Georgia / Imperial College London.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.17933`
- Code: `https://github.com/jimmylihui/MinCPSD`
