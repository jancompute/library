---
id: method:stopped-sum
type: method
title: Stopped-sum
category: rl-algorithm
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'single-turn dense math/code Pass@1 RLVR (CISPO)'
  reason: 'CISPO remains Pass@1; stopped-sum is a sampling+baseline plug-in on a GRPO host'
  use_instead: method:cispo
- when: 'adaptive sampling until ≥1 correct (NGU)'
  reason: 'NGU keeps sampling until one correct; stopped-sum waits until both outcomes appear'
  use_instead: method:ngu
- when: 'zero-rollout Beta difficulty prior (ThinkPrior)'
  reason: 'ThinkPrior is a prompt prior before rollout; stopped-sum is a within-prompt stopping rule'
  use_instead: method:thinkprior
assumptions:
- 'GRPO/DAPO host. Stop until both outcomes + predictable baseline. DAPO refill is weight-neutral. Distinct from NGU / ThinkPrior / C-GRPO / CISPO. No public GitHub (`code_status: none`).'
last_reviewed: '2026-12-10'
papers:
- paper:stopped-sum
recipes:
- recipe:stopped-sum
claims:
- benchmark: 'Qwen2.5-Math-1.5B LoRA MATH500 vs GRPO / RA'
  metric: 'pass@1'
  value: 'hard 30k-cap 0.463 vs GRPO 0.382; uncapped +5.7 [+4.8,+6.7]; MATH L3–5 0.434 vs GRPO 0.373 vs RA 0.339'
  baseline: 'GRPO 0.382 / 0.373'
  date: '2026-12-10'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.14065'
  notes: 'B=24, c=8. Of 8.8 pp, 5.5 is the predictable baseline and 3.3 is stopping. Does not replace CISPO.'
tags:
- rlvr
- sampling
- dapo
- active
---

# Stopped-sum

## Method Overview
Stopped-sum keeps drawing rollouts for a prompt until both correct and incorrect outcomes are in the group, then applies a predictable baseline. DAPO's refill of uniform groups is shown to be weight-neutral; the intervention is the stopping rule, not the refill.

## When to Use
- Dense math GRPO/DAPO where all-correct / all-incorrect groups dominate and a LoRA run can afford extra samples on mixed prompts.

## When NOT to Use
Pass@1 default remains `method:cispo`. Sample-until-one-correct remains `method:ngu`. Zero-rollout prompt prior remains `method:thinkprior`. Conformal group size remains `method:c-grpo`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:math-code-rl-dense`. Distinct from CISPO / NGU / ThinkPrior / C-GRPO. Does **not** replace CISPO.

## Gotchas & Failure Modes
- Do not treat DAPO refill as the method; it is theoretically weight-neutral.
- Uncapped vs 30k-cap numbers are different budgets.
- No public GitHub as of 2026-12-10.
