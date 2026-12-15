---
id: method:scout-opd
type: method
title: SCOUT-OPD
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'same-tokenizer single-teacher matching distillation (OPD default)'
  reason: 'OPD remains reverse-KL matching; SCOUT-OPD tilts teacher targets at Q2 prefixes from student continuation outcomes'
  use_instead: method:opd
- when: 'adapting the OPD teacher on student prefixes / off-policy teacher (SCOUT; not SCOUT-OPD)'
  reason: 'MUST NOT reuse slug scout. method:scout (2609.38360) RL-adapts the teacher on student prefixes; SCOUT-OPD (2612.21617) keeps a frozen teacher and corrects targets at Q2 prefixes'
  use_instead: method:scout
- when: 'verifier-grounded dense OPD via teacher implicit reward (OPDVR)'
  reason: 'OPDVR gates reverse-KL by verifier ReLU; SCOUT-OPD scouts student continuations at Q2 prefixes'
  use_instead: method:opdvr
assumptions:
- 'Frozen white-box teacher. Q2 = high student entropy, low student–teacher KL. Code ddll8/SCOUT-OPD (`code_status: released`). MUST NOT reuse slug scout. Distinct from SCOUT / OPD / OPDVR.'
last_reviewed: '2026-12-15'
papers:
- paper:scout-opd
recipes:
- recipe:scout-opd
claims:
- benchmark: 'Macro-6 math (MATH500 / AMC23 / OlympiadBench / HMMT60 / AIME24 / AIME25), Qwen3-8B teacher'
  metric: 'Macro-6 Pass@8 / Avg@8 vs vanilla OPD'
  value: '0.6B/1.7B/4B Pass@8 +2.95/+4.20/+4.66 pp (34.27/45.54/55.15); Avg@8 +1.69/+1.74/+2.13 pp (18.24/27.41/37.95); 1.7B 2.0–7.6× cheaper vs SPOT/OPDVR/GC-OPD; ~0.004% tokens corrected'
  baseline: vanilla OPD / SPOT / GC-OPD / OPDVR / EOPD
  date: '2026-12-15'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.21617
  notes: 'Does not replace OPD or SCOUT. MUST NOT reuse slug scout. 1.7B three-seed 27.17±0.22 Avg@8 / 45.72±0.72 Pass@8. +3.9% compute vs vanilla OPD.'
tags:
- distillation
- opd
- active
---

# SCOUT-OPD

## Method Overview
At batch-global prefixes where the student is high-entropy and already close to the teacher (Q2), scout K teacher candidates with n student continuations and tilt the teacher target toward tokens with higher estimated continuation success, under a Hoeffding risk cap. Mass-preserving sparse reverse-KL difference on those prefixes only.

## When to Use
- White-box OPD where teacher Top-1 is unreliable at shared-uncertainty prefixes.

## When NOT to Use
Default reverse-KL matching remains `method:opd`. Teacher-side RL on student prefixes remains `method:scout`. Verifier ReLU gating remains `method:opdvr`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:student-distillation`. MUST NOT reuse slug `scout`. Distinct from SCOUT / OPD / OPDVR. Does **not** replace OPD or SCOUT.

## Gotchas & Failure Modes
- **code: released** ddll8/SCOUT-OPD as of 2026-12-15.
- MUST NOT reuse slug `scout` (`method:scout` is 2609.38360 teacher RL).
- M=4 prefixes/batch and n=4 continuations peak; larger budgets drop accuracy. Q2/B4 beats Q1/Q3/Q4 and per-response R4.
