---
id: method:mincpsd
type: method
title: MinCPSD
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'privileged same-size gold teacher OPSD (VISTA; not black-box diagnosis)'
  reason: 'VISTA remains gold-solution OPSD; MinCPSD uses a black-box teacher only as a trajectory diagnostician'
  use_instead: method:vista
- when: 'same-tokenizer single-teacher matching distillation'
  reason: 'OPD remains reverse-KL matching to a white-box teacher; MinCPSD is logit-free black-box diagnosis plus placebo-calibrated self-teacher'
  use_instead: method:opd
- when: 'adaptive iterative error-to-repair guidance for OPSD (Air-OPD)'
  reason: 'Air-OPD repairs against a gold solution; MinCPSD writes non-spoiling guidance from a closed teacher'
  use_instead: method:air-opd
- when: 'root-cause diagnosis of the student failed reasoning then differentiated prefix/error distillation (RC-OPD)'
  reason: 'RC-OPD still uses privileged gold; MinCPSD never feeds a solution to the student'
  use_instead: method:rc-opd
assumptions:
- 'Thinking-enabled student. Black-box teacher with a reference solution used only to write non-spoiling guidance. Code jimmylihui/MinCPSD (`code_status: released`). Distinct from VISTA / RC-OPD / Air-OPD / OPD.'
last_reviewed: '2026-12-14'
papers:
- paper:mincpsd
recipes:
- recipe:mincpsd
claims:
- benchmark: 'AIME/HMMT all-fail set (41 problems Qwen3-4B/8B thinking fails 4 unforced runs)'
  metric: 'pass@4 of 41 after one round'
  value: '4B 2→13 vs OPSD 5 / SFT collapse; 8B 6→14 vs OPSD 11; three rounds 17 / 20 of 41'
  baseline: 'full-solution OPSD / SFT / unforced pass@4'
  date: '2026-12-14'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.17933
  notes: 'Does not replace VISTA. Leads in 3/4 LiveCodeBench settings. GPT-6 Luna as the closed teacher.'
tags:
- opsd
- black-box
- distillation
- active
---

# MinCPSD

## Method Overview
A closed teacher reads a failed thinking trace, locates the earliest wrong step (calculation) or earliest dead-end commitment (approach), and writes a few non-spoiling sentences. A frozen student copy conditioned on that note, calibrated against a same-problem placebo, is the self-teacher on unguided rollouts.

## When to Use
- Distilling a black-box reasoner into a thinking student on problems that fail all unforced runs.

## When NOT to Use
Gold-solution same-size OPSD remains `method:vista`. White-box reverse-KL matching remains `method:opd`. Gold-conditioned repair remains `method:air-opd` / `method:rc-opd`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:privileged-teacher-opsd` with a mention on `task:student-distillation`. Distinct from VISTA / RC-OPD / Air-OPD / OPD. Does **not** replace VISTA or OPD.

## Gotchas & Failure Modes
- **code: released** jimmylihui/MinCPSD as of 2026-12-14.
- Guidance must not leak intermediate values or the answer. Placebo calibration strips note-in-prompt drift.
- Evaluating a thinking student with thinking disabled confounds format elicitation with substance.
