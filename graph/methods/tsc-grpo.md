---
id: method:tsc-grpo
type: method
title: TSC-GRPO
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'single-turn dense math/code Pass@1 RLVR (CISPO default)'
  reason: 'CISPO remains Pass@1; TSC is a before-generation prompt curriculum on a GRPO host'
  use_instead: method:cispo
- when: 'adaptive sampling until ≥1 correct on math/code prompts (NGU)'
  reason: 'NGU keeps sampling a prompt until ≥1 correct; TSC predicts which prompts will have varied rewards'
  use_instead: method:ngu
- when: 'zero-rollout Beta difficulty prior (ThinkPrior)'
  reason: 'ThinkPrior is a silent-group prompt prior; TSC is online Thompson sampling of rollout variance'
  use_instead: method:thinkprior
- when: 'offline BAMDP GRPO rollout allocation (AdaRoll-GRPO)'
  reason: 'AdaRoll is offline allocation; TSC updates during training before generation'
  use_instead: method:adaroll-grpo
- when: 'factored ability-difficulty RLVR scheduler (FADE)'
  reason: 'FADE schedules ability vs difficulty; TSC predicts zero-variance groups'
  use_instead: method:fade
- when: 'conformal adaptive GRPO group size (C-GRPO)'
  reason: 'C-GRPO adapts group size; TSC selects which prompts to generate'
  use_instead: method:c-grpo
assumptions:
- 'GRPO/DAPO-style host. Online Thompson sampling of which prompts will produce varied rewards. Math, code, research-agent. No public GitHub as of 2026-12-01.'
last_reviewed: '2026-12-01'
papers:
- paper:tsc-grpo
recipes:
- recipe:tsc-grpo
claims:
- benchmark: 'math GRPO accuracy-rollout frontier vs uniform / DAPO'
  metric: 'accuracy gain / zero-variance groups / rollouts to matched accuracy'
  value: '~32% more accuracy gain; 55–96% fewer zero-variance groups; DAPO ~2× rollouts'
  baseline: 'uniform sampling / DAPO'
  date: '2026-12-01'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.39369'
  notes: 'Code +28% accuracy gain; 63% of uniform rollouts to best held-out. One-shot pre-train filter recovers 1/2–2/3 of TSC. Distinct from NGU / ThinkPrior / AdaRoll / FADE / C-GRPO / DataFlex-RL. No public code.'
tags:
- rl-alignment
- grpo
- curriculum
- active
---

# TSC-GRPO

## Method Overview
GRPO learns from a prompt only when sampled rewards differ. TSC predicts, before generation, which prompts will produce varied rewards, and updates that prediction during training. The goal is the accuracy–rollout frontier, not a new advantage estimator.

## When to Use
- GRPO/DAPO math/code (or graded-reward agent) when ~half the rollouts land in zero-variance groups.

## When NOT to Use
Pass@1 remains CISPO. Keep-sampling-until-correct remains NGU. Silent-group prior remains ThinkPrior. Offline BAMDP allocation remains AdaRoll. Ability-difficulty remains FADE. Adaptive group size remains C-GRPO.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does **not** replace `method:cispo`, `method:ngu`, `method:thinkprior`, `method:adaroll-grpo`, `method:fade`, `method:c-grpo`, or `method:dataflex-rl`.

## Gotchas & Failure Modes
- Uniform sampling plateaus as budget grows; TSC keeps improving when the target accuracy is high.
- Selecting prompts once before training is strictly weaker.
- No public train code as of 2026-12-01.
