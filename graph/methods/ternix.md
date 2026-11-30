---
id: method:ternix
type: method
title: Ternix
category: quantization
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'post-training ternarization of an existing checkpoint (ScaleQ-1.58)'
  reason: 'ScaleQ-1.58 remains that first hop; Ternix jointly learns ternary weights plus shared scales from a same-size teacher'
  use_instead: method:scaleq-158
- when: 'native 1.58-bit pretraining from scratch (Sparse-BitNet)'
  reason: 'Sparse-BitNet remains native 1-bit pretrain; Ternix is online distill into ternary 9B'
  use_instead: method:sparse-bitnet
assumptions:
- 'Qwen3.5-9B teacher. Shared group+source scales on all 427 text tensors. CPU table-lookup kernels. Ternix.cpp not public as of 2026-11-30. Quiet-Intelligence/TernixEngine is unrelated.'
last_reviewed: '2026-11-30'
papers:
- paper:ternix
recipes:
- recipe:ternix
claims:
- benchmark: 'Ternix-9B seven-benchmark mean vs Qwen3.5-9B BF16'
  metric: 'mean accuracy / checkpoint size'
  value: '50.16% (76.9% of 65.25); 2.53 GB'
  baseline: 'Qwen3.5-9B BF16 65.25'
  date: '2026-11-30'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.36480'
  notes: 'Decode 32.19 tok/s Intel Core Ultra 5 / 51.85 tok/s Apple M6. No public code.'
tags:
- compression
- ternary
- cpu-deploy
- active
---

# Ternix

## Method Overview
Ternix jointly learns ternary connections and shared group plus source scales by online distillation from a same-size BF16 teacher. CPU inference uses compact encoding, table-lookup matmul, and phase-specific scheduling.

## When to Use
- Deploying a ~9B ternary CPU checkpoint when ScaleQ-1.58 on an existing model is not the recipe and native BitNet pretrain is not in budget.

## When NOT to Use
Post-train ternarization of an existing LLM remains ScaleQ-1.58. Native 1.58-bit from scratch remains Sparse-BitNet.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does **not** replace `method:scaleq-158` or `method:sparse-bitnet`.

## Gotchas & Failure Modes
- Mean 50.16% is 76.9% of the BF16 teacher, not a bake-off win over ScaleQ-1.58.
- Ternix.cpp is not public as of 2026-11-30.
- Quiet-Intelligence/TernixEngine is a different project.
