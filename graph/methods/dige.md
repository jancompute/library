---
id: method:dige
type: method
title: DIGE
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'privileged same-size gold teacher OPSD (VISTA default)'
  reason: 'VISTA remains gold-solution privileged OPSD; DIGE decouples token imitation from reasoning-step information then runs teacher-free RLVR'
  use_instead: method:vista
- when: 'same-tokenizer single-teacher matching distillation (OPD default)'
  reason: 'OPD remains reverse-KL matching; DIGE is privileged-teacher then RLVR, not vanilla OPD'
  use_instead: method:opd
- when: 'single-turn dense math/code Pass@1 RLVR (CISPO)'
  reason: 'CISPO remains Pass@1 RLVR; DIGE Stage II is teacher-free RLVR after privileged Stage I'
  use_instead: method:cispo
assumptions:
- 'Stage I: GT as privileged info to a larger teacher (Qwen3-30B-A3B-Instruct-2507); token-level imitation plus reasoning-step information (teacher belief in GT) with discounted future-info returns. Stage II: teacher-free RLVR. Implemented on verl+vLLM; no dedicated GitHub (`code_status: none`). Distinct from VISTA / OPD / CISPO.'
last_reviewed: '2026-12-15'
papers:
- paper:dige
recipes:
- recipe:dige
claims:
- benchmark: 'Qwen3-4B/8B non-thinking, nine-bench avg (AIME24/25/26 / AMC23 / GPQA-D / HMMT25-Feb / MATH-500 / MMLU-Pro / LCB v6)'
  metric: 'avg vs GRPO / OPD / G-OPD'
  value: '4B 39.27→63.60 vs GRPO 57.82 / OPD 57.61 / G-OPD 58.90; 8B 42.25→64.02 vs GRPO 52.24 / OPD 60.44 / G-OPD 61.08; Stage I 60.29 / 61.94'
  baseline: GRPO / OPD / G-OPD
  date: '2026-12-15'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.20878
  notes: 'Does not replace VISTA or CISPO. Paper OPD/G-OPD numbers are not the library 83.4% bake-off. No public GitHub (`code_status: none`).'
tags:
- distillation
- opsd
- rlvr
- active
---

# DIGE

## Method Overview
Granularity-decoupled privileged OPD then teacher-free RLVR. Stage I conditions the teacher on the gold solution: token-level reverse-KL imitation, plus a reasoning-step information signal (teacher belief that the student prefix still reaches the gold) with discounted future-info returns. Stage II drops the teacher and runs RLVR.

## When to Use
- A stronger teacher that sees the gold answer, then a second teacher-free RLVR stage.

## When NOT to Use
Privileged gold-solution OPSD remains `method:vista`. Matching distillation remains `method:opd`. Pass@1 RLVR remains `method:cispo`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:privileged-teacher-opsd` with mentions on `task:student-distillation` / `task:math-code-rl-dense`. Distinct from VISTA / OPD / CISPO. Does **not** replace VISTA or CISPO.

## Gotchas & Failure Modes
- **code: none** as of 2026-12-15 (verl+vLLM host; no dedicated GitHub).
- Paper OPD / G-OPD numbers are not the library 83.4% bake-off.
- Stage I already beats GRPO / OPD / G-OPD; Stage II is the extra lift.
