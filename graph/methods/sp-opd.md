---
id: method:sp-opd
type: method
title: SP-OPD
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'same-tokenizer single-teacher matching distillation'
  reason: 'OPD remains the matching default; SP-OPD masks safety-conflicting KL terms on an OPD host'
  use_instead: method:opd
- when: 'OPD used for safety alignment / backdoor transfer risk'
  reason: 'opd-safety-backdoor is a poison-ASR warning; SP-OPD is a trainer that masks conflicting tokens'
  use_instead: paper:opd-safety-backdoor
- when: 'native safety reuse via OPD (small-to-large safety pretrain transfer)'
  reason: 'native-safety-opd is small-to-large safety reuse; SP-OPD preserves safety while distilling a task teacher'
  use_instead: paper:native-safety-opd
- when: 'teacher-free / label-free on-policy self-adaptation'
  reason: 'OPSA is teacher-free; SP-OPD assumes a task teacher plus a safety reference'
  use_instead: method:opsa
assumptions:
- 'On-policy distillation with a safety reference and gradient-guided token mask (N=4, ρ=0.10, β=0.05). Distinct from OPD / opd-safety-backdoor / native-safety-opd / EOPSA (not a library node). No public GitHub as of 2026-12-09 (`code_status: none`).'
last_reviewed: '2026-12-09'
papers:
- paper:sp-opd
recipes:
- recipe:sp-opd
claims:
- benchmark: 'Qwen3-1.7B Biology / Chem / Physics SDFT vs StrongREJECT'
  metric: 'utility / StrongREJECT ASR'
  value: 'Biology 80.00/17.57 → 76.00/7.99; Chem 64.89/13.10 → 61.93/6.07; Physics 67.50/22.04 → 67.50/8.63'
  baseline: 'SDFT 80.00 / 17.57 (Biology)'
  date: '2026-12-09'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.12969'
  notes: 'Gradient-guided token mask under a supervision budget. Complements paper:opd-safety-backdoor / paper:native-safety-opd. Distinct from EOPSA (2609.34519, not a library node). No public code.'
- benchmark: 'Qwen3-1.7B ToolAlpaca / WebShop / Search-QA OPD(RL)'
  metric: 'utility / ASR vs OPD(RL) and base ASR'
  value: 'ToolAlpaca 54.64/43.45 → 53.61/36.42 (base ASR); WebShop 58.71/49.20 → 49.29/36.10; Search-QA avg 33.03/43.13 → 32.76/38.66'
  baseline: 'OPD(RL) ASR 43.45 / 49.20 / 43.13'
  date: '2026-12-09'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.12969'
  notes: 'Overhead 0.095→0.141 GPU·h, 61.93→84.82 GiB. Does not replace OPD.'
tags:
- opd
- safety
- distillation
- active
---

# SP-OPD

## Method Overview
SP-OPD scores the local safety impact of each token-level KL term against a safety reference and masks conflicting terms under a supervision budget (N=4, ρ=0.10, β=0.05). Safety methods built for SFT token-likelihood on fixed demos do not transfer to teacher–student matching on student trajectories.

## When to Use
- Task OPD on a student that already has a safety prior, when vanilla OPD raises compliance with harmful queries.

## When NOT to Use
Matching default remains `method:opd`. Poison-ASR warning remains `paper:opd-safety-backdoor`. Small-to-large safety reuse remains `paper:native-safety-opd`. Teacher-free self-adaptation remains `method:opsa`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:student-distillation`. Complements `paper:opd-safety-backdoor` and `paper:native-safety-opd`. Distinct from EOPSA (not a library node). Does **not** replace OPD.

## Gotchas & Failure Modes
- This is a keep-mask on OPD, not a safety-alignment recipe. Do not retarget OPD.
- No public GitHub as of 2026-12-09.
