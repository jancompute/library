---
id: method:opse
type: method
title: OPSE
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'needs-driven synthesizer then OPD then GRPO after one 1024-problem cold-start (SENS; not J-Zero / not OPSE)'
  reason: 'OPSE writes problem–hint pairs for privileged OPSD; SENS synthesizes interpreter-verified integer tasks then OPD then GRPO'
  use_instead: method:sens
- when: 'data-free Challenger-Solver-Judge co-evolution (J-Zero default)'
  reason: 'J-Zero remains that first hop; OPSE is synthesizer GRPO plus privileged OPSD of self-written hints'
  use_instead: method:j-zero
- when: 'on-policy self-training from self-generated QA pairs (no external teacher or labeled set)'
  reason: 'OP-self-training distills self-generated QA; OPSE writes problem–hint pairs for privileged OPSD'
  use_instead: method:op-self-training
- when: 'teacher-free / label-free on-policy self-adaptation (OPSA)'
  reason: 'OPSA is entropy-adaptive negative advantages with no teacher; OPSE uses a hinted self-teacher'
  use_instead: method:opsa
- when: 'unlabeled existing math problems with majority-vote pseudo-solutions'
  reason: 'u-OPSD uses an existing unlabeled set; OPSE writes its own problems'
  use_instead: method:u-opsd
- when: 'privileged-teacher OPSD / gold-solution self-distillation (VISTA)'
  reason: 'VISTA remains gold-solution OPSD; OPSE has no gold and synthesizes hints'
  use_instead: method:vista
assumptions:
- 'No external problems or answers. Synthesizer GRPO then privileged OPSD. Distinct from J-Zero / OP-self-training / OPSA / LongZero / u-OPSD. Code GasolSun36/OPSE as of 2026-12-02.'
last_reviewed: '2026-12-02'
papers:
- paper:opse
recipes:
- recipe:opse
claims:
- benchmark: 'Qwen3-4B four competition-math mean, one / three rounds'
  metric: 'average accuracy'
  value: '55.7% → 59.0% (1 round) → 62.6% (3 rounds)'
  baseline: 'R-Zero / G-Zero ≤0.7; curated DeepMath OPSD / GRPO ≤0.3'
  date: '2026-12-02'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.00577'
  notes: 'One round +1.5–3.3 pts across Qwen3-4B / OLMo-3-7B / Ministral-3-8B. Distinct from J-Zero. Code GasolSun36/OPSE.'
tags:
- self-evolution
- opsd
- data-free
- active
---

# OPSE

## Method Overview
A synthesizer initialized from the model writes a problem and a hint. GRPO rewards hint-induced teacher–student forward KL only when the hint keeps the majority answer and raises its share of completed responses. Distillation keeps pairs with the lowest mean KL over the first tokens of unhinted student responses. The distilled student seeds the next round.

## When to Use
- Zero external problems, including no gold solutions, when you want privileged OPSD of self-written hints.

## When NOT to Use
Data-free first hop remains `method:j-zero`. Unlabeled existing math remains `method:u-opsd`. Gold-solution OPSD remains `method:vista`. Teacher-free negative advantages remain `method:opsa`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:data-free-self-evolution` with a mention on `task:privileged-teacher-opsd`. Distinct from J-Zero / OP-self-training / OPSA / LongZero / u-OPSD. Does **not** replace J-Zero or VISTA.

## Gotchas & Failure Modes
- Majority-answer gating can strengthen consensus around a wrong answer.
- R-Zero / G-Zero are paper baselines, not library nodes.
