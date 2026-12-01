---
id: method:fork-preference-distillation
type: method
title: Fork Preference Distillation
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'same-tokenizer single-teacher matching distillation (OPD default)'
  reason: 'OPD remains that first hop; FPD is a sampled-token fork BT plug-in'
  use_instead: method:opd
- when: 'branch-and-resample OPD at uncertain / teacher-disagreement tokens (BranchOPD)'
  reason: 'BranchOPD resamples student continuations; FPD keeps the sampled token and adds BT at forks'
  use_instead: method:branchopd
- when: 'maximal-coupling-routed teacher supervision / TRB accept-correction (SAKI)'
  reason: 'SAKI routes accept vs teacher top-1 NLL; FPD is soft-label BT over two fork candidates'
  use_instead: method:saki
- when: 'pairwise log-odds transport vs sampled reverse-KL (RouteOPD)'
  reason: 'RouteOPD transports log-odds; FPD is Bradley-Terry at specialist/foil forks'
  use_instead: method:routeopd
assumptions:
- 'Sampled-token OPD host. Specialist teacher plus frozen foil (cross-domain specialist). Qwen3-1.7B / 4B. No public GitHub as of 2026-12-01.'
last_reviewed: '2026-12-01'
papers:
- paper:fork-preference-distillation
recipes:
- recipe:fork-preference-distillation
claims:
- benchmark: 'Qwen3-1.7B students vs 4B/8B teachers, seven-benchmark average'
  metric: 'average accuracy vs vanilla sampled-token OPD'
  value: '+3.0 / +8.4 at matched steps'
  baseline: 'vanilla sampled-token OPD'
  date: '2026-12-01'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.39843'
  notes: 'Qwen3-4B three-domain specialists +4.6; FPD stable 240 updates vs vanilla degenerates ~180. Two-token model: vanilla Θ(1/(ε log(1/ε))) vs FPD O(log(1/ε)/λ). No public code.'
tags:
- distillation
- opd
- sampled-token
- active
---

# Fork Preference Distillation

## Method Overview
Sampled-token OPD scores only the token the student actually sampled. At decision forks — prefixes where a strong teacher and a frozen foil rank different next tokens first — FPD adds a soft-label Bradley-Terry loss matching the strong teacher's conditional odds over the two candidates, even when the student samples neither.

## When to Use
- Sampled-token OPD when the student rarely tries the teacher's preferred alternative.

## When NOT to Use
Single-teacher matching remains OPD. Branch-and-resample remains BranchOPD. Coupling-routed accept/correct remains SAKI. Pairwise log-odds transport remains RouteOPD.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does **not** replace `method:opd`, `method:branchopd`, `method:saki`, or `method:routeopd`.

## Gotchas & Failure Modes
- Needs a foil policy (cross-domain specialist in the paper).
- No public train code as of 2026-12-01.
