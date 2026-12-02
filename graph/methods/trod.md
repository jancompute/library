---
id: method:trod
type: method
title: TROD
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'video annotation-as-rollout / fine-grained video perception RL (OraRL)'
  reason: 'OraRL remains that first hop; TROD is time-reversal OPD, not annotation-as-rollout'
  use_instead: method:orarl
- when: 'same-tokenizer single-teacher matching distillation'
  reason: 'OPD remains matching; TROD is Video-LLM pull/push on a reversed clip'
  use_instead: method:opd
- when: 'code-as-privilege video OPSD (PhysOPSD; not gold-solution VISTA)'
  reason: 'PhysOPSD uses compiled physics as privilege; TROD uses temporal reversal'
  use_instead: method:physopsd
assumptions:
- 'Frozen teacher, paired forward/reversed clips, no directional labels. Distinct from OraRL / OPD / PhysOPSD / CV-OPD / Where-OPD. No public GitHub as of 2026-12-02.'
last_reviewed: '2026-12-02'
papers:
- paper:trod
recipes:
- recipe:trod
claims:
- benchmark: 'Qwen2.5-VL-7B eight temporal measures'
  metric: 'average score'
  value: '47.8 → 51.7; SFT teacher 52.5; ArrowRL+TROD 54.5'
  baseline: 'base 47.8 / CRPO / Temple / TC-GRPO / ArrowRL 52.1'
  date: '2026-12-02'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.01875'
  notes: 'Linear probe 72% vs native readout 55% on RTime. Distinct from OraRL / PhysOPSD. No public code.'
tags:
- distillation
- video-mllm
- opd
- active
---

# TROD

## Method Overview
TROD trains a Video-LLM student to amplify the direction-sensitive component of a frozen teacher's next-token distribution. On a clip it matches the teacher; on the reversed clip it diverges. Shared, direction-invariant mass is retained. No directional labels, rewards, or architecture changes.

## When to Use
- Video-LLM post-train when the weakness is temporal direction rather than object/action recognition.

## When NOT to Use
Video RL first hop remains `method:orarl`. Matching default remains `method:opd`. Code-as-privilege video remains `method:physopsd`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:rl-video-mllm` with mentions on `task:privileged-teacher-opsd` and `task:student-distillation`. Distinct from OraRL / OPD / PhysOPSD / CV-OPD / Where-OPD. Does **not** replace OraRL or OPD.

## Gotchas & Failure Modes
- Relies on the teacher already encoding direction in hidden states.
- No public train code as of 2026-12-02.
