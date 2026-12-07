---
id: method:case
type: method
title: CASE
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'single-turn dense math/code Pass@1 RLVR (CISPO)'
  reason: 'CISPO remains Pass@1; CASE is a competence-boundary data plug-in on GRPO'
  use_instead: method:cispo
- when: 'escaping the RLVR zero-advantage trap with recursive calibrated problem synthesis (MagicBeanStalk)'
  reason: 'MagicBeanStalk synthesizes calibrated children from always-fail seeds; CASE keeps mixed-outcome groups and teacher-writes intermediates'
  use_instead: method:magicbeanstalk
- when: 'adaptive sampling until ≥1 correct on math/code prompts (NGU)'
  reason: 'NGU reallocates rollouts until a success; CASE rewrites the prompt set'
  use_instead: method:ngu
- when: 'RLVR cold-start silent-group prompt prior (ThinkPrior)'
  reason: 'ThinkPrior is a zero-rollout Beta prior; CASE is error-targeted generation after rollouts'
  use_instead: method:thinkprior
assumptions:
- 'GRPO with an executable verifier plus a teacher that can write intermediate problems. Distinct from MagicBeanStalk / NGU / ThinkPrior. Code: ElaineZhao92/CASE (`code_status: released`).'
last_reviewed: '2026-12-07'
papers:
- paper:case
recipes:
- recipe:case
claims:
- benchmark: 'Qwen-3.5-9B code/math/finance OOD'
  metric: 'pass@1 vs base'
  value: '+7.69 pp OOD pass@1'
  baseline: 'Untrained Qwen-3.5-9B'
  date: '2026-12-07'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.06757'
  notes: 'Mixed-outcome selection plus teacher-generated verified intermediates. Distinct from MagicBeanStalk / NGU / ThinkPrior.'
tags:
- grpo
- curriculum
- rlvr
- active
---

# CASE

## Method Overview
CASE (Competence-Aware Selection with Error-targeted generation) keeps mixed-outcome GRPO groups and, for all-fail prompts, uses a teacher to write verified intermediate problems on the competence boundary. The resulting mix is trained with GRPO and executable rewards.

## When to Use
- GRPO training where all-fail groups starve the update and you can query a teacher for easier verified intermediates.

## When NOT to Use
Pass@1 remains `method:cispo`. Recursive calibrated children from always-fail seeds remain `method:magicbeanstalk`. Sampling until a success remains `method:ngu`. Zero-rollout difficulty priors remain `method:thinkprior`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:math-code-rl-dense`. Distinct from MagicBeanStalk / NGU / ThinkPrior / Frontier-OPD. Does **not** replace CISPO.

## Gotchas & Failure Modes
- Requires a teacher that can write executable intermediates, not just a verifier.
- Code: github.com/ElaineZhao92/CASE as of 2026-12-07.
