---
id: method:lookaheadopd
type: method
title: LookAheadOPD
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'outcome-only long-horizon agent RL with a programmatic checker (CANOPY)'
  reason: 'CANOPY remains coverage RL; LookAheadOPD is progress-weighted agentic OPD'
  use_instead: method:canopy
- when: 'same-tokenizer single-teacher matching distillation (OPD default)'
  reason: 'OPD remains that first hop; LookAheadOPD weights teacher supervision by short-horizon env progress'
  use_instead: method:opd
- when: 'multi-turn agent OPD at pivotal early mistakes (PivotOPD)'
  reason: 'PivotOPD is reverse-KL prevent + forward-KL recovery; LookAheadOPD looks ahead on disagreed env actions'
  use_instead: method:pivotopd
- when: 'progress-aware FKL/RKL from answer-readiness (Delta-OPD)'
  reason: 'Δ-OPD is multimodal answer-readiness; LookAheadOPD is env-action lookahead on ALFWorld/ScienceWorld/WebShop'
  use_instead: method:progress-aware-opd
- when: 'prefix-replay OPD (CARE-OPD)'
  reason: 'CARE-OPD replays prefixes; LookAheadOPD forks short continuations at action disagreements'
  use_instead: method:care-opd
- when: 'state-grounded on-policy distillation (State-OPD)'
  reason: 'State-OPD matches interaction state; LookAheadOPD scores downstream task progress'
  use_instead: method:state-opd
assumptions:
- 'Multi-turn agentic OPD. Identifies teacher/student env-action disagreements, short-horizon lookahead on both continuations, then reweights the distill loss. ALFWorld / ScienceWorld / WebShop. No public GitHub as of 2026-12-01.'
last_reviewed: '2026-12-01'
papers:
- paper:lookaheadopd
recipes:
- recipe:lookaheadopd
claims:
- benchmark: 'ALFWorld / ScienceWorld / WebShop multi teacher-student configs'
  metric: 'agentic success vs OPD baselines'
  value: 'beats existing OPD baselines in most experiments; 4B student > 30B teacher'
  baseline: 'existing OPD baselines / 30B teacher'
  date: '2026-12-01'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.38242'
  notes: 'Teacher preferred action is not always better progress. Mention on task:student-distillation. No public code. Does not replace CANOPY or OPD.'
tags:
- distillation
- opd
- agent
- active
---

# LookAheadOPD

## Method Overview
Token-level OPD does not check whether the teacher's preferred action actually helps the episode. LookAheadOPD finds environment-level actions where teacher and student disagree, rolls a short horizon along each continuation, and uses those progress estimates to weight the distillation objective.

## When to Use
- Multi-turn agentic OPD on ALFWorld / ScienceWorld / WebShop when teacher-student action disagreements are common.

## When NOT to Use
Checker coverage RL remains CANOPY. Text matching remains OPD. Pivotal-mistake remains PivotOPD. Answer-readiness FKL/RKL remains Δ-OPD. Prefix replay remains CARE-OPD. Matched interaction state remains State-OPD.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does **not** replace `method:canopy`, `method:opd`, `method:pivotopd`, `method:progress-aware-opd`, `method:care-opd`, or `method:state-opd`.

## Gotchas & Failure Modes
- Extra short-horizon rollouts at disagreement points.
- Abstract does not publish per-bench point estimates.
- No public train code as of 2026-12-01.
