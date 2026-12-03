---
id: method:diffusionpond
type: method
title: DiffusionPOND
category: diffusion-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'few-step average-velocity diffusion RL (FewStepRL; not DiffusionOPSD default)'
  reason: 'FewStepRL ports existing RL hosts onto average-velocity few-step models; DiffusionPOND is online distribution matching over positive/negative rollouts'
  use_instead: method:fewsteprl
- when: 'aligning text-to-image diffusion or flow models with rewards (DiffusionOPSD default)'
  reason: 'DiffusionOPSD remains that first hop; DiffusionPOND is online few-step matching without a teacher'
  use_instead: method:diffusion-opsd
- when: 'teacher-free flow matching multi-objective alignment (Self-OPD)'
  reason: 'Self-OPD remains teacher-free flow matching; DiffusionPOND is few-step positive/negative distribution matching'
  use_instead: method:self-opd
- when: 'simple endpoint reward finetuning / re-noise endpoints then regress velocity (SERF; not DiffusionOPSD default)'
  reason: 'SERF re-noises endpoints then regresses velocity; DiffusionPOND matches positive vs negative few-step rollouts'
  use_instead: method:serf
- when: 'on-policy endpoint-distillation of remaining velocity from frozen full rollouts (VaRL; not DiffusionOPSD default / not SERF)'
  reason: 'VaRL distills remaining velocity from frozen full rollouts; DiffusionPOND has no teacher trajectory'
  use_instead: method:varl
- when: 'prefix-sparse diffusion OPD / step-1 prefix editing rollouts (PrefixOPD; not DiffusionOPSD default / not Self-OPD)'
  reason: 'PrefixOPD is prefix-sparse editing; DiffusionPOND is online few-step matching'
  use_instead: method:prefixopd
- when: 'few-step shadow-posterior RL (Shadow Posterior Matching; not DiffusionOPSD default / not FewStepRL)'
  reason: 'SPM is shadow-posterior few-step RL; DiffusionPOND is positive/negative distribution matching'
  use_instead: method:shadow-posterior-matching
assumptions:
- 'Online few-step diffusion RL via positive/negative distribution matching. No teacher, reward-gradient, or likelihood. Distinct from FewStepRL / DiffusionOPSD / Self-OPD / SERF / VaRL / PrefixOPD / SPM. Code Tencent-TEXCH/DiffusionPOND as of 2026-12-03.'
last_reviewed: '2026-12-03'
papers:
- paper:diffusionpond
recipes:
- recipe:diffusionpond
claims:
- benchmark: 'SD3.5-M-Turbo NFE=4; Wan2.1 1.3B VBench; Wan2.1 14B Gemini-judged; MiniMax-H3 33B NFE=6'
  metric: 'few-step lead count / VBench / Gemini-judged vs 4-step init / 50-step base'
  value: 'leads 6/7; VBench 84.25; +20.1% / +10.9%'
  baseline: '4-step init / 50-step base / competing few-step RL'
  date: '2026-12-03'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.03900'
  notes: 'Also reinforces autoregressive video models. Distinct from FewStepRL host port. Code released.'
tags:
- diffusion
- few-step
- online-rl
- distribution-matching
- active
---

# DiffusionPOND

## Method Overview
DiffusionPOND trains few-step diffusion models with online RL. Positive and negative rollouts define a distribution-matching objective. The update does not use a teacher, a reward gradient, or a likelihood.

## When to Use
- Few-step diffusion / flow / autoregressive video RL when a teacher, reward gradient, or likelihood is unavailable and online matching of positive vs negative rollouts is acceptable.

## When NOT to Use
Diffusion first hops remain `method:diffusion-opsd` and `method:self-opd`. Host-port few-step remains `method:fewsteprl`. Endpoint remaining-velocity distill remains `method:varl`. Endpoint re-noise remains `method:serf`. Shadow-posterior few-step remains `method:shadow-posterior-matching`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:posttrain-diffusion`. Distinct from FewStepRL / DiffusionOPSD / Self-OPD / SERF / VaRL / PrefixOPD / SPM. Does **not** replace DiffusionOPSD or Self-OPD.

## Gotchas & Failure Modes
- Not a FewStepRL host port; do not drop an existing GRPO/Flow-GRPO trainer onto average-velocity few-step models and call it DiffusionPOND.
- Headline 6/7 lead is on SD3.5-M-Turbo NFE=4, not a locked bake-off against DiffusionOPSD.
