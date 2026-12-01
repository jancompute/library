---
id: method:muon-logo
type: method
title: Muon-LoGo
category: optimizer
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'choosing the ~7B dense pretrain optimizer (Muon2 default)'
  reason: 'Muon2 remains that first hop; Muon-LoGo is on-demand full ortho for sharded MoE updates'
  use_instead: method:muon2
- when: 'fast Muon polar-factor polynomial circuits (Polar Switch)'
  reason: 'Polar Switch is the orthogonalization circuit; Muon-LoGo decides when to pay full-matrix communication'
  use_instead: method:polar-switch
- when: 'Muon MoE routed-expert loss-spike attenuation (EnergyCal)'
  reason: 'EnergyCal damps routed-expert Newton-Schulz; Muon-LoGo switches blockwise vs full ortho'
  use_instead: method:energycal
assumptions:
- 'Tensor-parallel sharded matrices. Monitors CV of spectral norms across shards; full ortho when the calibrated score exceeds a threshold. EACL 2027 Findings. Code shenjiarun/Megatron-LM/tree/adaptivemuon.'
last_reviewed: '2026-12-01'
papers:
- paper:muon-logo
recipes:
- recipe:muon-logo
claims:
- benchmark: '0.4B MoE vs Full Muon / Blockwise Muon'
  metric: 'final val loss / full-orthogonalization communication'
  value: 'within 0.5% of Full Muon val loss; 65.0% less full-ortho comm'
  baseline: 'Full Muon / Blockwise Muon'
  date: '2026-12-01'
  verified: true
  evidence_level: peer-reviewed
  source_url: 'https://arxiv.org/abs/2611.39929'
  notes: 'EACL 2027 Findings. Also 0.4B dense. Paper GitHub shenjiarun-2026/Megatron-LM redirects; working tree is shenjiarun/Megatron-LM/tree/adaptivemuon. Mention on task:pretrain-moe-frontier. Does not replace Muon2.'
tags:
- optimizer
- muon
- moe
- active
---

# Muon-LoGo

## Method Overview
Full distributed Muon orthogonalization communicates the whole matrix when weights are sharded; blockwise Muon skips that communication and drops cross-shard structure. Muon-LoGo monitors the coefficient of variation of spectral norms across tensor-parallel shards, calibrates against recent per-matrix statistics, and pays full orthogonalization only when the score exceeds a threshold.

## When to Use
- Sharded MoE pretrain where routing changes update statistics across experts and a full-Muon comm tax is too high.

## When NOT to Use
The ~7B optimizer remains Muon2. Polar-factor circuits remain Polar Switch. Routed-expert spike damping remains EnergyCal.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does **not** replace `method:muon2`, `method:polar-switch`, or `method:energycal`.

## Gotchas & Failure Modes
- 0.4B dense/MoE scale; not a 7B bake-off.
- Threshold depends on score calibration.
