---
id: method:varl
type: method
title: VaRL
category: diffusion-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'online few-step diffusion RL via positive/negative distribution matching (DiffusionPOND; not remaining-velocity distill)'
  reason: 'VaRL distills remaining velocity from frozen full rollouts; DiffusionPOND has no teacher trajectory'
  use_instead: method:diffusionpond
- when: 'aligning text-to-image diffusion or flow models with rewards (DiffusionOPSD default)'
  reason: 'DiffusionOPSD remains that first hop; VaRL is endpoint-distillation of remaining velocity from frozen full rollouts'
  use_instead: method:diffusion-opsd
- when: 'teacher-free flow matching multi-objective alignment (Self-OPD)'
  reason: 'Self-OPD remains teacher-free; VaRL uses frozen full rollouts as teacher'
  use_instead: method:self-opd
- when: 'simple endpoint reward finetuning / re-noise endpoints then regress velocity (SERF; not DiffusionOPSD default)'
  reason: 'SERF re-noises endpoints then regresses velocity; VaRL distills remaining trajectory from frozen full rollouts'
  use_instead: method:serf
- when: 'instantaneous trajectory distribution matching for diffusion RL (iTDM; not DiffusionOPSD default)'
  reason: 'iTDM is instantaneous TDM; VaRL is one-step local policy plus remaining-path distill'
  use_instead: method:itdm
assumptions:
- 'Frozen full rollouts, student remaining velocity, one local denoising step. Distinct from DiffusionOPSD / Self-OPD / SERF / iTDM / PrefixOPD. No public GitHub as of 2026-12-02.'
last_reviewed: '2026-12-03'
papers:
- paper:varl
recipes:
- recipe:varl
claims:
- benchmark: 'FLUX.1-dev HPSv2.1 / GenEval; Wanx-T2V-14B 20-step GSB'
  metric: 'HPSv2.1 / GenEval / aesthetic-motion GSB'
  value: '0.4229 / 78.58; 44.33% / 33.33% over pretrained'
  baseline: 'pretrained FLUX.1-dev / Wanx-T2V-14B'
  date: '2026-12-02'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.40610'
  notes: 'Teacher+student average is competitive at 4-step / 8-step without extra distill. Distinct from DiffusionOPSD / SERF. No public code. HF Daily leftover 2026-12-01.'
tags:
- diffusion
- rl-alignment
- active
---

# VaRL

## Method Overview
VaRL freezes full diffusion rollouts as a teacher. The student velocity learns the remaining trajectory. Policy updates go through one local denoising step plus a differentiable reward.

## When to Use
- Diffusion / flow reward post-train when full-horizon rollouts can be frozen and the student only needs remaining-path supervision.

## When NOT to Use
Diffusion first hops remain `method:diffusion-opsd` and `method:self-opd`. Endpoint re-noise remains `method:serf`. Instantaneous TDM remains `method:itdm`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:posttrain-diffusion`. Distinct from DiffusionOPSD / Self-OPD / SERF / iTDM / PrefixOPD. Does **not** replace DiffusionOPSD or Self-OPD.

## Gotchas & Failure Modes
- Needs frozen full rollouts; not a teacher-free method.
- No public train code as of 2026-12-02.
