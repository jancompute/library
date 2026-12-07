---
id: method:dwc
type: method
title: DWC
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'choosing the single-teacher distillation algorithm'
  reason: 'OPD remains reverse-KL matching; DWC is a throughput rewrite of OPD (K-way FKL + windowed rollouts)'
  use_instead: method:opd
- when: 'adaptive per-trajectory OPD rollout horizon via first-passage (Flash-OPD)'
  reason: 'Flash-OPD stops full sequences early; DWC submits fixed windows without waiting for completion'
  use_instead: method:flash-opd
- when: 'shared-batch stochastic horizons OPD (SH-OPD; not Flash-OPD first-passage)'
  reason: 'SH-OPD samples one shared horizon per batch; DWC windows every trajectory'
  use_instead: method:sh-opd
- when: "forward-KL from teacher's highest-prob vocab fraction (Sparse Teacher Support; not reverse-KL OPD)"
  reason: 'Sparse Teacher Support keeps a teacher-top-k support; DWC samples a student candidate set'
  use_instead: method:sparse-teacher-support
- when: 'unbiased full-vocab reverse-KL under sparse Top-k / sampled-token OPD payloads (ResOPD)'
  reason: 'ResOPD residualizes the tail of reverse-KL; DWC is restricted forward KL plus windowed rollouts'
  use_instead: method:resopd
assumptions:
- 'White-box teacher OPD where student-sampled candidates can be scored. Distinct from Flash-OPD / SH-OPD / Sparse Teacher Support / ResOPD. Code: dwe-lab/DWC (`code_status: released`).'
last_reviewed: '2026-12-07'
papers:
- paper:dwc
recipes:
- recipe:dwc
claims:
- benchmark: 'Qwen3-4B-Instruct-2507 → Qwen3-1.7B DAPO-Math, 1×H100'
  metric: 'throughput / wall-clock / six-benchmark math avg'
  value: '+29.1% obs/GPU-s (3634 vs 2814); 1.61× (3.32 vs 5.36 h); 53.41%→55.02%'
  baseline: 'Full OPD'
  date: '2026-12-07'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.07748'
  notes: 'K-way FKL plus windowed rollouts. Distinct from Flash-OPD / SH-OPD / Sparse Teacher Support / ResOPD.'
tags:
- opd
- distillation
- throughput
- active
---

# DWC

## Method Overview
DWC trains OPD without full-vocabulary projections and without waiting for complete rollouts. At each token it matches a restricted forward KL over K student-sampled candidates. Along the trajectory it submits fixed-length windows, trims long tails with stochastic stopping, reuses prefixes, and holds actor weights across a lagged sync interval.

## When to Use
- Single-H100 / throughput-bound OPD where full-vocab KL and completion latency dominate.

## When NOT to Use
Single-teacher matching remains `method:opd`. First-passage horizons remain `method:flash-opd`. Shared-batch horizons remain `method:sh-opd`. Teacher-top-k FKL remains `method:sparse-teacher-support`. Sparse reverse-KL residuals remain `method:resopd`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:student-distillation`. Distinct from Flash-OPD / SH-OPD / Sparse Teacher Support / ResOPD. Does **not** replace OPD.

## Gotchas & Failure Modes
- Restricted FKL is not reverse-KL OPD. Do not drop the windowed-rollout half of the recipe.
- Code: github.com/dwe-lab/DWC as of 2026-12-07.
