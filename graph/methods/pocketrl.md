---
id: method:pocketrl
type: method
title: PocketRL
category: optimizer
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'single-turn dense math/code Pass@1 RLVR'
  reason: 'CISPO remains Pass@1; PocketRL is a 24GB RLVR memory stack'
  use_instead: method:cispo
- when: 'full-param memory-efficient pretrain subspace (SCALE)'
  reason: 'SCALE remains the pretrain subspace default; ActGRA is activation-fitted QR for RLVR'
  use_instead: method:scale
- when: 'low-rank gradient sketches + predicted-KL step control for RL memory'
  reason: 'LoGRA is random sketches; ActGRA fits a QR basis to activations'
  use_instead: method:logra
assumptions:
- '7B on one RTX 5090, 27B on four. ActGRA rank 128. Shared 16-bit train/infer weights plus a remainder byte. Code dualverse-ai/pocketrl as of 2026-11-30.'
last_reviewed: '2026-11-30'
papers:
- paper:pocketrl
recipes:
- recipe:pocketrl
claims:
- benchmark: '7B RLVR persistent memory on one RTX 5090'
  metric: 'GiB'
  value: '113 → 18 (−84%)'
  baseline: 'full-precision RLVR host'
  date: '2026-11-30'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.37942'
  notes: 'ActGRA rank 128 retains 45% of the gradient vs 7% for random. Code dualverse-ai/pocketrl.'
- benchmark: 'MATH-500 at update 500'
  metric: 'accuracy'
  value: '79.9±0.6 vs LoGRA 77.6±0.4'
  baseline: 'LoGRA'
  date: '2026-11-30'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.37942'
  notes: 'Competitive 7B run <$4.71 and <8 hours on one 5090. 100 steps 7B one H100 1.8h vs TRL 4.6h. Does not retarget CISPO or SCALE.'
tags:
- efficiency
- rlvr
- actgra
- active
---

# PocketRL

## Method Overview
PocketRL trains RLVR under a 24GB budget by projecting each layer's gradient and optimizer state onto a QR basis fitted to that layer's input activations (ActGRA), then keeping a 16-bit remainder so small updates survive. Train and inference share the same 16-bit weights.

## When to Use
- 7B RLVR on one consumer GPU, or 27B on four, when LoGRA random sketches drop too much of the gradient.

## When NOT to Use
Pass@1 loss remains CISPO. Full-param pretrain subspace remains SCALE. Random-sketch RL memory remains LoGRA.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does **not** replace `method:cispo`, `method:scale`, or `method:logra`.

## Gotchas & Failure Modes
- Rank 128 is the paper default; random projections at the same rank retain ~7% of the gradient.
- Remainder byte is required so 16-bit shared weights do not stall.
- Not a CISPO bake-off.
