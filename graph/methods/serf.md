---
id: method:serf
type: method
title: SERF
category: diffusion-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'on-policy endpoint-distillation of remaining velocity (VaRL; not SERF endpoint re-noise)'
  reason: 'SERF re-noises endpoints then regresses velocity; VaRL distills remaining trajectory from frozen full rollouts'
  use_instead: method:varl
- when: 'aligning text-to-image diffusion or flow models with rewards (DiffusionOPSD default)'
  reason: 'DiffusionOPSD remains the first hop; SERF is endpoint re-noise then velocity regression'
  use_instead: method:diffusion-opsd
- when: 'teacher-free flow matching multi-objective alignment (Self-OPD)'
  reason: 'Self-OPD remains that first hop; SERF is first-order endpoint reward FT'
  use_instead: method:self-opd
- when: 'flow-model RL via proximal velocity matching (MEND)'
  reason: 'MEND is proximal velocity matching; SERF regresses toward reference plus endpoint reward gradient'
  use_instead: method:mend
assumptions:
- 'SD3.5-M LoRA, PickScore / HPSv2.1, ~3 GPU hours. As few as 5 ODE steps per training rollout. Code francescoshox/simple-endpoint-reward-finetuning as of 2026-11-30.'
last_reviewed: '2026-12-02'
papers:
- paper:varl
- paper:serf
recipes:
- recipe:serf
claims:
- benchmark: 'SD3.5-M HPSv2.1 vs Adjoint Matching'
  metric: 'wall-clock to comparable HPSv2.1'
  value: '~13× faster; ~3 GPU hours'
  baseline: 'Adjoint Matching'
  date: '2026-11-30'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.36026'
  notes: 'No BTT. Code francescoshox/simple-endpoint-reward-finetuning.'
- benchmark: 'GenEval overall after HPSv2.1'
  metric: 'accuracy'
  value: '67.37% vs frozen base 63.34%'
  baseline: 'frozen SD3.5-M'
  date: '2026-11-30'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.36026'
  notes: 'PickScore train 69.00% vs AM 70.75%. Lowest FID / highest CLIPScore at matched optimized reward vs RSM / VGG-Flow / DRaFT-LV / AM.'
tags:
- diffusion
- reward-alignment
- active
---

# SERF

## Method Overview
SERF generates a sample, computes its endpoint reward gradient, independently re-noises the sample, and regresses velocity toward the reference velocity shifted by that gradient. No backpropagation through the sampling chain.

## When to Use
- First-order reward FT of a flow/diffusion model when BTT or adjoint matching is too expensive.

## When NOT to Use
DiffusionOPSD remains the first hop for reward alignment. Self-OPD remains teacher-free multi-objective flow matching. MEND remains proximal velocity matching.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does **not** replace `method:diffusion-opsd`, `method:self-opd`, `method:mend`, `method:itdm`, or `method:edmd`.

## Gotchas & Failure Modes
- Needs a differentiable reward.
- Five ODE steps work in the paper; fewer is untested.
- Not a DiffusionOPSD bake-off.
