---
id: method:adaopd-style-gap
type: method
title: AdaOPD-Style
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'adaptive OPD for multi-turn agents / prefix replay of teacher histories (AdaOPD; not CARE-OPD / not ReOPD)'
  reason: 'method:adaopd (arXiv:2612.00078) is prefix replay of teacher histories; this AdaOPD mixes OPD and SFT from a medical-VLM language-style gap'
  use_instead: method:adaopd
- when: 'same-tokenizer single-teacher matching distillation'
  reason: 'OPD remains the matching default; AdaOPD-Style is a style-gap mix of reverse-KL OPD and SFT for medical VLMs'
  use_instead: method:opd
- when: 'GKD / generalized knowledge distillation'
  reason: 'GKD is the older on-policy distill cite; AdaOPD-Style is a style-gap mix on medical report teachers'
  use_instead: paper:gkd
assumptions:
- 'Teacher UniRG-CXR-8B, student Qwen3-VL-2B-Instruct. Mix reverse-KL OPD with SFT from a measured language-style gap (tau=1). Distinct slug from method:adaopd (2612.00078). Distinct from OPD / GKD. Code JornyWan/AdaOPD announced as of 2026-12-03.'
last_reviewed: '2026-12-03'
papers:
- paper:adaopd-style-gap
recipes:
- recipe:adaopd-style-gap
claims:
- benchmark: 'MIMIC-CXR 1/RadCliQ; UniRG-CXR-8B teacher, Qwen3-VL-2B-Instruct student'
  metric: '1/RadCliQ'
  value: '0.931 vs OPD 0.726'
  baseline: 'vanilla OPD / GKD'
  date: '2026-12-03'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.02892'
  notes: 'Language-style gap 3.05 nats/token; vanilla OPD collapses into repetition. Best 1/RadCliQ on MIMIC-CXR and IU X-ray among evaluated methods. 2.1h on 4xA40 vs OPD 1.8 / GKD 2.6. Distinct from prefix-replay AdaOPD 2612.00078. Code announced.'
tags:
- distillation
- opd
- medical-vlm
- style-gap
- active
---

# AdaOPD-Style

## Method Overview
AdaOPD-Style measures a language-style gap between a medical report teacher and a VLM student, then mixes reverse-KL OPD with SFT as a function of that gap. The reported run uses tau=1. Vanilla OPD on the same pair collapses into repetition.

## When to Use
- Medical VLM post-train when a same-family teacher writes in a different report style and vanilla OPD repeats.

## When NOT to Use
Prefix-replay AdaOPD remains `method:adaopd` (`arXiv:2612.00078`). Matching default remains `method:opd`. Do not reuse slug `adaopd`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:student-distillation`. Distinct from prefix-replay AdaOPD / OPD / GKD. Does **not** replace OPD or `method:adaopd`.

## Gotchas & Failure Modes
- Two papers share the AdaOPD name. This is `method:adaopd-style-gap` (`arXiv:2612.02892`). Prefix replay is `method:adaopd` (`arXiv:2612.00078`).
- Code announced (JornyWan/AdaOPD), not a full trainer release, as of 2026-12-03.
- IU X-ray ranking is claimed; this card does not quote an IU numeric that is not in the abstract.
