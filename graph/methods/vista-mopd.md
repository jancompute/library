---
id: method:vista-mopd
type: method
title: VISTA-MOPD
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'privileged same-size gold teacher OPSD (VISTA; not routing-preserving MOPD)'
  reason: 'Slug clash: method:vista is gold-solution OPSD (2608.28306); this VISTA is MOPD IS routing'
  use_instead: method:vista
- when: 'choosing the multi-teacher distillation algorithm'
  reason: 'Open-MOPD remains the 83.4% bake-off; VISTA-MOPD is a cheaper teacher-eval IS rewrite'
  use_instead: method:open-mopd
- when: 'token-level ExpertAlign routing over unlabeled multi-teacher pools (MOPD-Router)'
  reason: 'MOPD-Router trains a token router; VISTA-MOPD samples a subset of already-routed teachers'
  use_instead: method:mopd-router
- when: 'DRO domain-mixture scheduling for multi-teacher OPD (RDS-MOPD)'
  reason: 'RDS-MOPD schedules domain mix; VISTA-MOPD cuts teacher evals via IS'
  use_instead: method:rds-mopd
- when: 'choosing the single-teacher distillation algorithm'
  reason: 'OPD remains reverse-KL matching; VISTA-MOPD is multi-teacher IS'
  use_instead: method:opd
assumptions:
- 'MUST NOT reuse slug vista. Distinct from method:vista / Open-MOPD / MOPD-Router / RDS-MOPD. No public GitHub as of 2026-12-07.'
last_reviewed: '2026-12-07'
papers:
- paper:vista-mopd
recipes:
- recipe:vista-mopd
claims:
- benchmark: 'Qwen2.5 multi-teacher OPD'
  metric: 'exact-pool recovery vs teacher evals'
  value: '97.3% of exact-pool recovery at 1.50 vs 3 teacher evals'
  baseline: 'Exact-pool MOPD'
  date: '2026-12-07'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.07534'
  notes: 'MUST slug vista-mopd, not vista. Distinct from gold-solution VISTA / Open-MOPD / MOPD-Router / RDS-MOPD. No public code.'
tags:
- mopd
- distillation
- importance-sampling
- active
---

# VISTA-MOPD

## Method Overview
VISTA-MOPD (arXiv:2612.07534) is **not** gold-solution VISTA (`method:vista`, 2608.28306). It is routing-preserving importance sampling for multi-teacher OPD: at each token, always evaluate the routed teacher and p randomly drawn auxiliaries. The number of teacher forwards is 1+p, independent of the teacher pool size K.

## When to Use
- Multi-teacher OPD when teacher-eval cost, not the matching objective, is the bottleneck.

## When NOT to Use
Gold-solution privileged OPSD remains `method:vista`. Multi-teacher matching remains `method:open-mopd`. Token-level unlabeled routing remains `method:mopd-router`. DRO domain mix remains `method:rds-mopd`. Single-teacher matching remains `method:opd`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:student-distillation`. Distinct from method:vista / Open-MOPD / MOPD-Router / RDS-MOPD. Does **not** replace Open-MOPD or VISTA.

## Gotchas & Failure Modes
- Never reuse slug `vista`. Paper Open-MOPD in this work is not the library 83.4% bake-off.
- No public GitHub as of 2026-12-07.
