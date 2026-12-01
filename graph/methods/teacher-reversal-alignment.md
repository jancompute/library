---
id: method:teacher-reversal-alignment
type: method
title: Teacher Reversal Alignment
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'privileged same-size gold teacher OPSD (VISTA default)'
  reason: 'VISTA remains that first hop; TRA drives the student away from the privileged teacher'
  use_instead: method:vista
- when: 'Negative Self-Distillation (NSD)'
  reason: 'NSD diverges from a self-generated negative condition; TRA reverses a solution-privileged teacher'
  use_instead: method:nsd
- when: 'steered-teacher OPSD against reference hallucination (Steer-Teacher)'
  reason: 'Steer-Teacher steers teacher activations; TRA reverses student-teacher alignment'
  use_instead: method:steer-teacher
- when: 'same-tokenizer single-teacher matching distillation (OPD default)'
  reason: 'OPD remains matching; TRA is a privileged-teacher reversal, not reverse-KL matching'
  use_instead: method:opd
assumptions:
- 'Non-thinking Qwen3 1.7B/4B/8B. LoRA only (base frozen). Target r ∝ p (p/q)^n. OpenThoughts-114k math. Code qiangqiang-he/thinking-switches.'
last_reviewed: '2026-12-01'
papers:
- paper:teacher-reversal-alignment
recipes:
- recipe:teacher-reversal-alignment
claims:
- benchmark: 'Qwen3-1.7B/4B/8B seven-bench mean Avg@16 vs OPSD'
  metric: 'mean Avg@16'
  value: '53.3 / 74.7 / 76.4 vs OPSD 36.7 / 51.7 / 62.2 (+16.6 / +23.0 / +14.2)'
  baseline: 'OPSD / Base'
  date: '2026-12-01'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.38946'
  notes: 'AIME24 Avg@16 41.0 / 67.1 / 73.8. 21/21 model–benchmark wins vs Base and OPSD. Length 5.58× / 3.75× / 3.80× base at 32k. Irrelevant solutions still help. Qwen3-4B-Instruct-2507 teaching 1.7B: privileged solutions 53.6%→51.2%. Complements paper:opsd-incorrect-pi. Mention on task:student-distillation. Code released.'
tags:
- distillation
- opsd
- privileged
- active
---

# Teacher Reversal Alignment

## Method Overview
A same-size privileged teacher that sees a gold solution is a weaker reasoner, not a knowledge source. Aligning with it shortens thinking. TRA builds a reversed target (r \propto p(p/q)^n) that favors tokens the student prefers relative to the privileged teacher, so the student moves away from that teacher.

## When to Use
- Privileged OPSD when gold-solution teachers suppress reasoning and you can train LoRA adapters.

## When NOT to Use
Gold-solution OPSD default remains VISTA. Self-generated negative-condition divergence remains NSD. Teacher activation steering remains Steer-Teacher. Frozen-teacher matching remains OPD.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does **not** replace `method:vista`, `method:nsd`, `method:steer-teacher`, or `method:opd`. Complements `paper:opsd-incorrect-pi`.

## Gotchas & Failure Modes
- LoRA only; full-parameter FT is not supported in the released trainer.
- Non-thinking mode; explicit think mode is off.
- Excess reversal can exhaust a 32k budget and truncate the answer.
