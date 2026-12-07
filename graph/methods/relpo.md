---
id: method:relpo
type: method
title: ReLPO
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'recycle an AR post-training weight delta onto a converted dLLM (A2D)'
  reason: 'A2D recycles a weight delta; ReLPO is RL on an AR–diffusion LM via a shared completion-fiber potential'
  use_instead: method:a2d
- when: 'dLLM RL that forks from high-entropy intermediate states (ForkGRPO)'
  reason: 'ForkGRPO forks GRPO rollouts; ReLPO lifts a shared critic over resolutions'
  use_instead: method:forkgrpo
- when: 'AR→discrete-dLLM on-policy distillation (JustOPD)'
  reason: 'JustOPD distills AR logits; ReLPO is RL on the hybrid backbone'
  use_instead: method:justopd
- when: 'curriculum RL for a discrete diffusion LM (canvas anneal)'
  reason: 'CanvasAnneal is canvas curriculum; ReLPO is a resolution-lifted critic'
  use_instead: method:canvasanneal
- when: 'GRPO unmask/retain/remask policy on a frozen dLLM (ReMaRL)'
  reason: 'ReMaRL is a frozen-dLLM remask policy; ReLPO trains an AR–diffusion critic'
  use_instead: method:remar
assumptions:
- 'An AR–diffusion LM with multiple resolutions / completion fibers. Distinct from ForkGRPO / CanvasAnneal / A2D / JustOPD / ReMaRL. No public GitHub as of 2026-12-07.'
last_reviewed: '2026-12-07'
papers:
- paper:relpo
recipes:
- recipe:relpo
claims:
- benchmark: 'Evo AR–diffusion backbone vs eight RL baselines'
  metric: 'paper overall score'
  value: '52.5→59.7 vs strongest baseline 56.4; separate potentials 57.7; conventional critic 58.7'
  baseline: 'Untrained Evo; eight RL baselines'
  date: '2026-12-07'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.06768'
  notes: 'Improves every of six diffusion / AR–diffusion backbones. Distinct from ForkGRPO / A2D / JustOPD / CanvasAnneal / ReMaRL. No public code.'
tags:
- diffusion-lm
- rl
- grpo
- active
---

# ReLPO

## Method Overview
ReLPO (Resolution-Lifted Policy Optimization) trains AR–diffusion language models with one shared potential over completion fibers (RLOV) instead of a conventional token critic or separate per-resolution potentials.

## When to Use
- RL post-train of an AR–diffusion / multi-resolution language model.

## When NOT to Use
AR-delta recycle remains `method:a2d`. Entropy-fork dLLM RL remains `method:forkgrpo`. AR→dLLM OPD remains `method:justopd`. Canvas curriculum remains `method:canvasanneal`. Frozen remask GRPO remains `method:remar`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:diffusion-lm-ar-delta-recycle`. Distinct from ForkGRPO / CanvasAnneal / A2D / JustOPD / ReMaRL. Does **not** replace A2D.

## Gotchas & Failure Modes
- Not image/flow RL and not dense AR CISPO.
- No public GitHub as of 2026-12-07.
