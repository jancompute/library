---
id: method:progress-aware-opd
type: method
title: Delta-OPD
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'same-tokenizer single-teacher matching distillation (OPD default)'
  reason: 'OPD remains that first hop; Δ-OPD switches FKL/RKL from answer-readiness progress'
  use_instead: method:opd
- when: 'multi-turn agent OPD at pivotal early mistakes (PivotOPD)'
  reason: 'PivotOPD is reverse-KL prevent + forward-KL recovery; Δ-OPD gates by answer-readiness, not pivotal mistakes'
  use_instead: method:pivotopd
- when: 'prefix-replay OPD (CARE-OPD)'
  reason: 'CARE-OPD replays prefixes; Δ-OPD stays on student trajectories and switches KL'
  use_instead: method:care-opd
- when: 'state-grounded on-policy distillation (State-OPD)'
  reason: 'State-OPD matches interaction state; Δ-OPD measures answer-readiness change'
  use_instead: method:state-opd
- when: 'short-horizon lookahead at teacher-student action disagreements (LookAheadOPD)'
  reason: 'LookAheadOPD looks ahead on environment actions; Δ-OPD is multimodal answer-readiness, not env lookahead'
  use_instead: method:lookaheadopd
- when: 'outcome-only long-horizon agent RL with a programmatic checker (CANOPY)'
  reason: 'CANOPY remains coverage RL; Δ-OPD is a distill plug-in'
  use_instead: method:canopy
assumptions:
- 'Student-generated trajectories only. Reverse KL on progressing steps; forward KL on low-progress. Mask low-progress continuation on verified-success traces. Code in supplementary (`code_status: none`).'
last_reviewed: '2026-12-01'
papers:
- paper:progress-aware-opd
recipes:
- recipe:progress-aware-opd
claims:
- benchmark: 'Qwen3.5-4B OmniGAIA vs standard OPD'
  metric: 'accuracy / budget-exhaustion rate'
  value: '40.8%→45.4% / 15.3%→9.8% (rel −35.9%)'
  baseline: 'standard OPD'
  date: '2026-12-01'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.40952'
  notes: 'Also VideoDR / VisualSimpleQA; Qwen3.5-2B. Where FKL is applied matters beyond frequency. Mention on task:outcome-only-long-horizon-agent-rl. Supplementary code only.'
tags:
- distillation
- opd
- multimodal
- active
---

# Delta-OPD

## Method Overview
Uniform OPD can keep compact multimodal agents searching or calling tools without updating the answer (low-progress continuation). Δ-OPD measures step-wise change in answer readiness — student support for the reference answer — then keeps reverse KL on progressing steps and applies forward KL on low-progress steps. Verified-success traces mask low-progress continuation once readiness exceeds the trajectory's successful-answer reference.

## When to Use
- Long-horizon multimodal OPD when the student loops on tools without changing its answer.

## When NOT to Use
Text matching remains OPD. Pivotal-mistake multi-turn remains PivotOPD. Prefix replay remains CARE-OPD. Matched interaction state remains State-OPD. Env-action lookahead remains LookAheadOPD. Checker coverage RL remains CANOPY.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does **not** replace `method:opd`, `method:pivotopd`, `method:care-opd`, `method:state-opd`, `method:lookaheadopd`, or `method:canopy`.

## Gotchas & Failure Modes
- Needs a reference answer to define readiness.
- Code is supplementary only (`code_status: none`) as of 2026-12-01.
