---
id: method:dsd
type: method
title: DSD
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: same-tokenizer single-teacher matching distillation (OPD default)
  reason: DSD is a sign-stratified keep-mask on reverse-KL OPD, not a new distill default
  use_instead: method:opd
- when: usefulness keep-mask only (min/max A_t) without sign-stratified ranking
  reason: Sparse OPD Supervision ranks by usefulness globally; DSD ranks independently inside each sign
  use_instead: method:sparse-opd-supervision
- when: sparse OPD token selection by gradient-estimation reliability (IER)
  reason: IER-OPD ranks SNR of the reverse-KL gradient; DSD balances positive vs negative A_t
  use_instead: method:ier-opd
- when: sampled-token OPD entropy reweight (IDA-OPD)
  reason: IDA-OPD reweights A_y by entropy expansion; DSD drops tokens by signed rank
  use_instead: method:ida-opd
- when: colocated on-policy GPU reclaim (TIDE)
  reason: MUST NOT reuse slug tide. Library TIDE is GPU reclaim; DSD paper TIDE is an OPD token-filter baseline
  use_instead: method:tide
- when: verifiable labels exist and the goal is Pass@1 RLVR
  reason: Labeled dense RLVR stays CISPO
  use_instead: method:cispo
assumptions:
- 'Host is reverse-KL / sampled-token OPD with A_t = log π_T(y_t|h_t) − log π_θ(y_t|h_t). Paper: ρ=0.4, veRL. Code baidu-frontier-research/DSD (`code_status: released`). Paper TIDE is not method:tide.'
last_reviewed: '2026-12-17'
papers:
- paper:dsd
recipes:
- recipe:dsd
claims:
- benchmark: '1.5B math Avg / 14B→4B math / Qwen3-14B code / Coder-30B-A3B'
  metric: avg vs vanilla OPD
  value: '1.5B math 35.22 vs OPD 33.24 (+5.96%) / paper TIDE 33.69 / teacher 34.41; 14B→4B 22.46 vs 22.06 (+1.81%); Qwen3-14B code 55.47 vs 53.89; Coder-30B-A3B 55.79 vs 54.73'
  baseline: vanilla full-token OPD / paper TIDE / teacher
  date: '2026-12-17'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.26111
  notes: 'Does not replace OPD. MUST NOT confuse paper TIDE with method:tide. Global |A_t| at 40% keeps 27.22% positive vs 47.31% negative.'
tags:
- distillation
- opd
- keep-mask
- active
---

# DSD

## Method Overview
Direction-Stratified Distillation. Partition OPD tokens by $\mathrm{sign}(A_t)$, rank $|A_t|$ independently, keep fraction $\rho$ from each side. Default $\rho=0.4$. Distinct from global $|A_t|$ ranking, IER-OPD, IDA-OPD, and library TIDE.

## When to Use
- Reverse-KL OPD where a global $|A_t|$ keep-mask over-weights negative corrections.

## When NOT to Use
Default matching remains `method:opd`. Usefulness-only mask remains `method:sparse-opd-supervision`. Gradient-SNR ranking remains `method:ier-opd`. GPU reclaim remains `method:tide`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:student-distillation`. Does **not** replace OPD.

## Gotchas
- Paper TIDE is an OPD token-filter baseline, not `method:tide`.
- Code: baidu-frontier-research/DSD as of 2026-12-17.
