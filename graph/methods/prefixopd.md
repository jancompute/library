---
id: method:prefixopd
type: method
title: PrefixOPD
category: diffusion-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'on-policy self-distillation with bounded intermediate clean-output targets (DiffusionOPSD default)'
  reason: 'DiffusionOPSD remains that first hop; PrefixOPD is sparse prefix-query diffusion OPD'
  use_instead: method:diffusion-opsd
- when: 'teacher-free flow matching multi-objective alignment (Self-OPD)'
  reason: 'Self-OPD is teacher-free pull-push; PrefixOPD distills diffusion specialists on student trajectories'
  use_instead: method:self-opd
assumptions:
- 'Diffusion specialists into one student. Low-noise generation queries plus step-1 prefix editing rollouts and initialization-referenced target extrapolation. Project https://worldbench.github.io/Rethinking-OPD-DM/. No public GitHub as of 2026-12-01.'
last_reviewed: '2026-12-01'
papers:
- paper:prefixopd
recipes:
- recipe:prefixopd
claims:
- benchmark: 'PrefixOPD vs full-rollout diffusion OPD'
  metric: 'active train time / T2I / eight-route editing / three-route diagnostic'
  value: '−44.5% active time; T2I +3.7%; eight-route +9.3%; diagnostic +15.5%; equal-compute up to +17.4%'
  baseline: 'full-rollout distillation / equal-compute baselines'
  date: '2026-12-01'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.39838'
  notes: 'Skips 81.8% of editing forwards. Query count explains 83.0% of equal-data sparse vs dense lead. Narrow single-route RL +28.2% teacher scores but −42.5% student held-out editing. Project page only (`code_status: none`). Does not replace DiffusionOPSD / Self-OPD.'
tags:
- diffusion-alignment
- opd
- t2i
- active
---

# PrefixOPD

## Method Overview
On-policy distillation of diffusion specialists is selective: teacher scores do not track student task gains, and sparse queries win at equal wall-clock. PrefixOPD pairs low-noise generation queries with step-1 prefix editing rollouts and initialization-referenced target extrapolation, skipping most editing forwards while keeping the full-rollout stop-gradient update.

## When to Use
- Multi-specialist diffusion OPD when full-rollout teacher forwards dominate train time.

## When NOT to Use
Image-level reward OPSD remains DiffusionOPSD. Teacher-free flow matching remains Self-OPD.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does **not** replace `method:diffusion-opsd` or `method:self-opd`.

## Gotchas & Failure Modes
- Narrow single-route RL without cross-route regularization can raise teacher scores and crash student editing.
- Project page only; no GitHub as of 2026-12-01.
