---
id: method:sens
type: method
title: SENS
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'zero-data on-policy self-evolution / Challenger-Solver-Judge (J-Zero default)'
  reason: 'J-Zero remains the data-free first hop; SENS needs one cold-start GRPO on 1024 DAPO then synthesizes finite-integer tasks from teacher–student KL'
  use_instead: method:j-zero
- when: 'zero-data on-policy self-evolution / synthesizer GRPO plus privileged OPSD of self-written hints (OPSE)'
  reason: 'OPSE synthesizes hints then privileged OPSD; SENS synthesizes interpreter-verified integer tasks then OPD then GRPO'
  use_instead: method:opse
- when: 'privileged same-size gold teacher OPSD (VISTA)'
  reason: 'VISTA is gold-solution OPSD; SENS has no gold solution after cold start'
  use_instead: method:vista
assumptions:
- 'One cold-start GRPO on 1024 DAPO math, then nine external-data-free rounds: teacher–student token KL → synthesizer GRPO → OPD → GRPO. Closed finite-integer grammar with a fixed interpreter. No GitHub (`code_status: none`). Distinct from J-Zero / OPSE / VISTA.'
last_reviewed: '2026-12-15'
papers:
- paper:sens
recipes:
- recipe:sens
claims:
- benchmark: 'Qwen3-4B non-thinking, six math benches avg@16 competitions / avg@4 MATH500'
  metric: 'six-bench avg vs cold-start teacher T1 / base S1'
  value: 'T10 68.05 vs T1 43.77 (+24.28) vs S1 40.99; AIME24 28.96%→60.42%; coding transfer +2.32 vs T1'
  baseline: 'cold-start teacher T1 / base S1'
  date: '2026-12-15'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.20551
  notes: 'Does not replace J-Zero. One 1024-problem DAPO GRPO is the only external bank. 36,864 candidates verified; 2,304 OPD + 2,304 RL tasks over nine rounds. 8×A100 80GB.'
tags:
- self-evolution
- opd
- rlvr
- active
---

# SENS

## Method Overview
Self-Evolution via Needs-Driven Synthesis. After one cold-start GRPO on 1024 DAPO math problems, each round locates teacher–student token KL, trains a synthesizer with GRPO to emit finite-integer tasks that a fixed interpreter can verify, then OPD then GRPO on those tasks. No external problem bank after the cold start.

## When to Use
- You can afford one labeled GRPO seed set, then want closed-loop synthesis without further external math.

## When NOT to Use
Zero-external-data Challenger-Solver-Judge remains `method:j-zero`. Hinted privileged OPSD remains `method:opse`. Gold-solution OPSD remains `method:vista`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:data-free-self-evolution` with a mention on `task:student-distillation`. Distinct from J-Zero / OPSE / VISTA. Does **not** replace J-Zero.

## Gotchas & Failure Modes
- **code: none** as of 2026-12-15.
- Not zero-data: 1024 DAPO problems plus 64 GRPO steps produce T1.
- Grammar is finite-integer arithmetic only (no geometry, trig, logs). Interpreter enumerates |X(z)| ≤ 20,000.
