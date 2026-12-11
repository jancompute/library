---
id: method:care-opd-flow
type: method
title: CARE-OPD (Reward Extrapolation)
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'prefix-replay OPD (CARE-OPD; not SWE-OPD / not CARE-PO)'
  reason: 'method:care-opd is prefix-replay agent OPD; this slug is flow reward-extrapolation'
  use_instead: method:care-opd
- when: 'on-policy self-distillation with bounded intermediate clean-output targets (images)'
  reason: 'DiffusionOPSD remains image OPSD; CARE-OPD-flow is multi-teacher flow extrapolation'
  use_instead: method:diffusion-opsd
- when: 'lexicographic priority multi-objective OPD from reward-specialist teachers'
  reason: 'LMOPD is text OPD; CARE-OPD-flow is flow-matching'
  use_instead: method:lmopd
- when: 'weight-free dominance-volume multi-reward on a DiffusionNFT host (Harmony)'
  reason: 'Harmony is dominance-volume RL; CARE-OPD-flow is OPD extrapolation'
  use_instead: method:harmony
- when: 'prefix-sparse diffusion OPD / step-1 prefix editing rollouts (PrefixOPD)'
  reason: 'PrefixOPD is prefix-sparse editing; CARE-OPD-flow is teacher extrapolation'
  use_instead: method:prefixopd
- when: 'single-teacher text distillation without a routing harness'
  reason: 'Text matching remains method:opd; this is flow OPD'
  use_instead: method:opd
assumptions:
- 'Several reward-specialist flow teachers plus a reference. λ_m=1 recovers DiffusionOPD (2605.15055, not method:diffusion-opsd). MUST NOT reuse slug care-opd. GitHub tankuccino/CARE-OPD 404 (`code_status: announced`). Distinct from CARE-OPD prefix-replay / LMOPD / Open-MOPD / DiffusionOPSD / PrefixOPD / Harmony.'
last_reviewed: '2026-12-11'
papers:
- paper:care-opd-flow
recipes:
- recipe:care-opd-flow
claims:
- benchmark: 'SD3.5-Medium LoRA r=32, three reward teachers (Table 2)'
  metric: 'PickScore / OCR / GenEval'
  value: 'dense 23.70 / 95.09 / 97.00 in 4.1h; single-point 23.68 / 95.01 / 97.19 in 1.3h'
  baseline: 'teachers 23.70 / 93.77 / 95.08; DiffusionOPD 23.69 / 93.29 / 95.32; DanceOPD 23.68 / 93.54 / 93.23; Flow-OPD 23.44 / 90.30 / 94.68'
  date: '2026-12-11'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.16783
  notes: 'Student exceeds teachers OCR 95.1 vs 93.8 / GenEval 97.0 vs 95.1. Abstract 1.45× is single-point vs dense. Does not replace DiffusionOPSD, Open-MOPD, or prefix-replay CARE-OPD.'
tags:
- distillation
- flow
- multi-teacher
- active
---

# CARE-OPD (Reward Extrapolation)

## Method Overview
Extrapolate each reward-specialist flow teacher past the student: \(\tilde{\mu}_{m,j}=\mu_{\mathrm{ref}}+\lambda_m(\mu_m-\mu_{\mathrm{ref}})\). Distill the student onto those targets. \(\lambda_m=1\) recovers DiffusionOPD. Distinct from prefix-replay `method:care-opd` (`arXiv:2611.34756`).

## When to Use
- Multi-teacher flow-matching OPD when you have reward-specialist teachers and want the student to exceed them on some scores without a scalarized mix.

## When NOT to Use
Prefix-replay agent OPD remains `method:care-opd`. Image OPSD remains `method:diffusion-opsd`. Text lexicographic OPD remains `method:lmopd`. Dominance-volume RL remains `method:harmony`. Prefix-sparse diffusion OPD remains `method:prefixopd`. Text matching remains `method:opd`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:posttrain-diffusion` with mentions on `task:student-distillation` and `task:multi-reward-rlvr`. Distinct from CARE-OPD prefix-replay / LMOPD / Open-MOPD / DiffusionOPSD / PrefixOPD / Harmony. Does **not** replace DiffusionOPSD, Open-MOPD, or prefix-replay CARE-OPD.

## Gotchas & Failure Modes
- **code: announced** tankuccino/CARE-OPD 404 as of 2026-12-11.
- MUST NOT reuse slug `care-opd`.
- DiffusionOPD (`arXiv:2605.15055`) is not `method:diffusion-opsd`.
- Single-point 1.3h vs dense 4.1h; do not mix those wall-clocks.
