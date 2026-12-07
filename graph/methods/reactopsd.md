---
id: method:reactopsd
type: method
title: ReActOPSD
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'privileged same-size gold teacher OPSD (VISTA)'
  reason: 'VISTA remains gold-solution OPSD; ReActOPSD conditions the teacher on a reconsideration marker plus the student action continuation'
  use_instead: method:vista
- when: 'action-level OPD without teacher token probabilities (ActionOPD)'
  reason: 'ActionOPD is action-level matching without teacher logp; ReActOPSD is privileged OPSD against lock-in'
  use_instead: method:actionopd
- when: 'multi-turn agent OPD at pivotal mistakes (PivotOPD)'
  reason: 'PivotOPD is reverse-KL prevent plus forward-KL recover at early mistakes; ReActOPSD is reconsideration-conditioned OPSD'
  use_instead: method:pivotopd
- when: 'outcome-only long-horizon agent RL (CANOPY coverage)'
  reason: 'CANOPY remains sparse-outcome coverage; ReActOPSD is privileged OPSD of action lock-in'
  use_instead: method:canopy
assumptions:
- 'A teacher that can be shown a reconsideration marker plus the student continuation. Distinct from VISTA / ActionOPD / PivotOPD. Project page only (`code_status: announced`).'
last_reviewed: '2026-12-07'
papers:
- paper:reactopsd
recipes:
- recipe:reactopsd
claims:
- benchmark: 'Qwen2.5-1.5B / 3B ALFWorld vs GRPO+OPSD'
  metric: 'success rate'
  value: '1.5B 90.71% (+20.71); 3B 84.29% (+12.14); unseen 83.58 vs 70.90; lock-in 53% vs 27%'
  baseline: 'GRPO+OPSD'
  date: '2026-12-07'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.07712'
  notes: 'WebShop 71.43%/70.71%; Search-QA 35.89%/40.44%; EmbodiedBench Nav 83.33%; GenEvolve 46.43→49.23. Distinct from VISTA / ActionOPD / PivotOPD. code_status: announced.'
tags:
- opsd
- agentic
- distillation
- active
---

# ReActOPSD

## Method Overview
ReActOPSD trains against reasoning-induced action lock-in. The teacher sees a reconsideration marker and the student's action continuation, so it can stay on-distribution after a wrong prefix. Training is Stage-1 SFT then Stage-2 GRPO+OPSD with local teacher hints.

## When to Use
- Multi-turn agent privileged OPSD where later tokens stay committed to an early wrong action.

## When NOT to Use
Gold-solution OPSD remains `method:vista`. Action-level matching without teacher logp remains `method:actionopd`. Pivotal-mistake prevent/recover remains `method:pivotopd`. Sparse-outcome coverage remains `method:canopy`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:privileged-teacher-opsd` with a mention on `task:outcome-only-long-horizon-agent-rl`. Distinct from VISTA / ActionOPD / PivotOPD. Does **not** replace VISTA or CANOPY.

## Gotchas & Failure Modes
- Project page only as of 2026-12-07 (`code_status: announced`). No train repo.
- Do not confuse with ReAct prompting; this is an OPSD trainer.
