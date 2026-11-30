---
id: method:mopa
type: method
title: MOPA
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'same-tokenizer single-teacher matching distillation (OPD default)'
  reason: 'OPD remains that first hop; MOPA fuses verifier + discrepancy + teacher-adaptation'
  use_instead: method:opd
- when: 'OPD + RLVR ReLU correctness gating (OPDVR)'
  reason: 'OPDVR gates reverse-KL by verifier correctness; MOPA is three-signal Bayesian fusion'
  use_instead: method:opdvr
- when: 'verifier-grounded dense OPD via teacher implicit reward (VOPD)'
  reason: 'VOPD extrapolates a teacher implicit reward; MOPA fuses three explicit signals'
  use_instead: method:vopd
- when: 'single-turn dense math/code Pass@1 RLVR'
  reason: 'CISPO remains Pass@1; MOPA is a distill host, not the CISPO loss'
  use_instead: method:cispo
assumptions:
- 'veRL host. τ=0.25, w_V=1, w_O=1/8, w_D=1/32. One response per prompt. Paper γOPD / Open-MOPD is not the library 83.4% bake-off. No public GitHub as of 2026-11-30.'
last_reviewed: '2026-11-30'
papers:
- paper:mopa
recipes:
- recipe:mopa
claims:
- benchmark: 'Qwen3-4B same-size teacher-norm avg vs γOPD'
  metric: 'normalized average accuracy'
  value: '104.06 vs γOPD +1.60'
  baseline: 'γOPD'
  date: '2026-11-30'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.37385'
  notes: '1.7B 78.62. Multi-teacher TotalAvg 105.76 vs γOPD +1.38. 79.9% of tokens with three nonzero signals conflict. Paper γOPD is not the library Open-MOPD 83.4% bake-off. No public code.'
- benchmark: 'Qwen3-4B vs STAPO RLVR (G=8)'
  metric: 'normalized average accuracy / pass rate'
  value: '+6.76 accuracy / +2.65 pass rate'
  baseline: 'STAPO'
  date: '2026-11-30'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.37385'
  notes: 'MOPA uses one response per prompt; STAPO uses eight.'
tags:
- distillation
- opd
- rlvr
- active
---

# MOPA

## Method Overview
MOPA maps verifier outcome, teacher–student discrepancy, and teacher-adaptation onto a common probabilistic scale and takes a Bayesian posterior mean as the surrogate advantage. Direction fusion governs the 79.9% of tokens where the three nonzero signals disagree.

## When to Use
- Student distillation when verifier, teacher logp, and teacher-adaptation all exist and conflict at most tokens.

## When NOT to Use
Single-teacher matching remains OPD. OPD+RLVR ReLU gating remains OPDVR. Teacher implicit-reward OPD remains VOPD. Pass@1 RLVR remains CISPO.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does **not** replace `method:opd`, `method:open-mopd`, `method:opdvr`, `method:vopd`, or `method:cispo`.

## Gotchas & Failure Modes
- Paper Open-MOPD / γOPD is not the library 83.4% bake-off.
- Direct addition of the three signals lets scale dominate.
- No public train code as of 2026-11-30.
