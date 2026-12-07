---
id: method:cbs-grpo
type: method
title: CBS-GRPO
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'single-turn dense math/code Pass@1 RLVR (CISPO)'
  reason: 'CISPO remains Pass@1; CBS-GRPO is a GRPO batch-scaling measurement, not a loss'
  use_instead: method:cispo
- when: 'rollout batch size vs sqrt-LR rule; two clocks of progress vs failure'
  reason: 'two-clocks-rlvr is a sqrt-LR vs batch clock gotcha; CBS-GRPO measures prompt vs rollout CBS'
  use_instead: paper:two-clocks-rlvr
- when: 'adaptive sampling until ≥1 correct on math/code prompts (NGU)'
  reason: 'NGU reallocates rollouts until a prompt has a success; CBS-GRPO scales B vs K'
  use_instead: method:ngu
- when: 'RLVR cold-start silent-group prompt prior (ThinkPrior)'
  reason: 'ThinkPrior is a zero-rollout Beta difficulty prior; CBS-GRPO is batch geometry'
  use_instead: method:thinkprior
assumptions:
- 'On-policy GRPO on a dense math policy. Distinct from CISPO / two-clocks-rlvr / NGU / ThinkPrior. No public GitHub as of 2026-12-07.'
last_reviewed: '2026-12-07'
papers:
- paper:cbs-grpo
recipes:
- recipe:cbs-grpo
claims:
- benchmark: 'Qwen2.5-Math-1.5B-Instruct DAPO / AIME 1983–2024 steps to 50% mean@1'
  metric: 'fitted CBS (prompts vs rollouts)'
  value: 'B*≈3.6k prompts (N*≈58k seq); K*≈60 rollouts (N*≈7.7k seq)'
  baseline: 'B=128, K=16 (157 steps); double-prompts 87 steps vs double-rollouts 125'
  date: '2026-12-07'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.07110'
  notes: 'Scale prompts, not rollouts, below CBS. Fastest LR ~sqrt(B) along prompts. Distinct from CISPO / two-clocks-rlvr. No public code.'
tags:
- grpo
- batch-size
- rlvr
- active
---

# CBS-GRPO

## Method Overview
CBS-GRPO measures the critical batch size for on-policy GRPO along two axes. Increasing the number of prompts reduces between-prompt and within-prompt gradient noise; increasing generations per prompt reduces only within-prompt noise. Below the CBS, steps-to-target scale approximately inversely with batch size.

## When to Use
- Choosing GRPO prompt vs rollout batch geometry, or how far to scale parallel GRPO compute.

## When NOT to Use
Pass@1 remains `method:cispo`. Sqrt-LR vs batch clocks remain `paper:two-clocks-rlvr`. Adaptive sampling until a success remains `method:ngu`. Silent-group priors remain `method:thinkprior`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:math-code-rl-dense`. Distinct from CISPO / two-clocks-rlvr / NGU / ThinkPrior. Does **not** replace CISPO.

## Gotchas & Failure Modes
- Do not treat CBS as a new RLVR loss. Scale prompts first; doubling K saturates earlier.
- No public GitHub as of 2026-12-07.
