---
id: method:opsd-recentering
type: method
title: OPSD Recentering
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'privileged same-size gold teacher OPSD (VISTA default)'
  reason: 'VISTA remains the privileged-teacher first hop; this is a training-free residual-stream offset after OPSD'
  use_instead: method:vista
- when: 'negative-condition divergence (NSD)'
  reason: 'NSD diverges from a negative condition; recentering subtracts a residual-stream offset at inference'
  use_instead: method:nsd
- when: 'steered-teacher OPSD against reference hallucination (Steer-Teacher)'
  reason: 'Steer-Teacher trains a steered teacher; recentering is training-free at inference'
  use_instead: method:steer-teacher
- when: 'privileged teachers as thinking switches / reverse alignment (TRA)'
  reason: 'TRA reverses a gold-solution teacher; recentering recovers a shifted thinking model after OPSD'
  use_instead: method:teacher-reversal-alignment
assumptions:
- 'Training-free residual-stream offset subtract after privileged OPSD on thinking models. Distinct from VISTA / NSD / Steer-Teacher / TRA. No public GitHub as of 2026-12-04.'
last_reviewed: '2026-12-04'
papers:
- paper:opsd-recentering
recipes:
- recipe:opsd-recentering
claims:
- benchmark: 'Qwen3 1.7B/4B/8B + OLMo 3 7B privileged OPSD thinking models'
  metric: 'full-budget recovery / short-budget retained gain / hallucination drop'
  value: 'recovered full-budget accuracy; retained 58-95% of OPSD short-budget gain; hallucination -56-75%'
  baseline: 'privileged OPSD without recentering'
  date: '2026-12-04'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.04920'
  notes: 'Training-free inference offset. Distinct from VISTA / NSD / Steer-Teacher / TRA. No public code.'
tags:
- opsd
- thinking-models
- residual-stream
- inference
- active
---

# OPSD Recentering

## Method Overview
Privileged OPSD on thinking models can shift residual-stream activations. OPSD Recentering estimates that offset and subtracts it at inference, recovering full-budget accuracy while keeping most of the short-budget OPSD gain and cutting hallucination.

## When to Use
- After privileged OPSD on a thinking model when short-budget or hallucination regressions appear.

## When NOT to Use
Privileged-teacher default remains `method:vista`. Negative-condition divergence remains `method:nsd`. Steered-teacher remains `method:steer-teacher`. Thinking-switch reversal remains `method:teacher-reversal-alignment`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:privileged-teacher-opsd`. Distinct from VISTA / NSD / Steer-Teacher / TRA. Does **not** replace VISTA.

## Gotchas & Failure Modes
- Training-free. Do not treat this as a new OPSD trainer.
- No public GitHub as of 2026-12-04.
