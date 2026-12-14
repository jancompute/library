---
id: method:e2e-lowprec-rl
type: method
title: End-to-End Low-Precision Async RL (SR sync)
category: systems
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'stochastic rounding on FP32→BF16 RLVR shadow (BF16+SR; not NVFP4 weight-sync)'
  reason: 'BF16+SR is train-time SR of a BF16 shadow; this method SR-syncs master weights onto an NVFP4/MXFP8 release grid'
  use_instead: method:bf16-sr
- when: 'unbiased fp32 to bf16 export of the served copy (Fair Cast)'
  reason: 'Fair Cast is export-time unbiased BF16 cast; this method SR-syncs at every RL weight update including 4-bit'
  use_instead: method:fair-cast
- when: 'FP4 RL train-side vs rollout-side quantization mismatch (TRACE / TRIAGE)'
  reason: 'TRACE/TRIAGE remain the dual-active first hop for train–rollout grid mismatch; this method fixes hidden master-vs-served lag'
  use_instead: method:trace
- when: 'native NVFP4 RL execution alignment (miniTE)'
  reason: 'miniTE matches NVFP4 kernels; this method changes the rounding rule at weight sync'
  use_instead: method:minite
assumptions:
- 'Released NVFP4/MXFP8 checkpoint with FP32 masters. Async REINFORCE plus score centering. No public GitHub (`code_status: none`). MUST NOT reuse slug bf16-sr. Concurrent Gao and Gao 2026 is Fair Cast (16-bit). Distinct from TRACE / TRIAGE / BF16+SR / Fair Cast / miniTE.'
last_reviewed: '2026-12-14'
papers:
- paper:e2e-lowprec-rl
recipes:
- recipe:e2e-lowprec-rl
claims:
- benchmark: 'Inkling 2 Mini 26B TMax held-out mean@16 gain, steps 50–250'
  metric: 'gain over base (points)'
  value: 'FP4-SR 8.0±1.1 vs FP4-RN 3.3±0.7 vs BF16-RN as served 3.6±0.9; FP4-SR matches BF16-RN stochastic export 7.1±1.5'
  baseline: 'round-to-nearest release-format / BF16-RN'
  date: '2026-12-14'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.18291
  notes: '0 of 20.38e9 NVFP4 codes moved under RN after 250 updates at 1e-6. Engines 17.7 vs 48.6 GiB (2.75×). Does not replace TRACE/TRIAGE or Fair Cast.'
- benchmark: 'Same-master stochastic vs nearest export (Table 2)'
  metric: 'paired held-out gain difference'
  value: 'FP4-SR served 8.0 vs nearest export of the same masters 2.3 (+5.7); 0/47 nearest-vs-SR pairs favor nearest'
  baseline: 'round-to-nearest export of the same masters'
  date: '2026-12-14'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.18291
  notes: 'KL to masters: nearest remains 60–77% as far as the untrained model; SR 20–25%.'
tags:
- nvfp4
- stochastic-rounding
- rlvr
- active
---

# End-to-End Low-Precision Async RL (SR sync)

## Method Overview
Post-train a released NVFP4/MXFP8 model end to end in that format. Round-to-nearest at weight sync drops small RL updates: masters learn, served 4-bit weights never change. Stochastic rounding of the masters at each sync, with a per-weight threshold, makes the served copy unbiased. Straight-through gradients.

## When to Use
- RL on a model that ships in NVFP4/MXFP8 when you want the released codes, not a BF16 conversion or a frozen-quant adapter.

## When NOT to Use
BF16 shadow SR remains `method:bf16-sr`. Export-time unbiased BF16 remains `method:fair-cast`. Train–rollout grid mismatch remains `method:trace` / `method:triage`. Native NVFP4 kernels remain `method:minite`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:fp4-rl-train-rollout-alignment` with a mention on `task:agentic-async-rl`. Distinct from TRACE / TRIAGE / BF16+SR / Fair Cast / miniTE. MUST NOT reuse slug `bf16-sr`. Does **not** replace TRACE / TRIAGE.

## Gotchas & Failure Modes
- **code: none** as of 2026-12-14.
- Concurrent Gao and Gao (2026) is `method:fair-cast` (16-bit export). In 16-bit, nearest-throughout plus a final stochastic cast can slightly beat SR-throughout.
- Visible trainer–engine mismatch is a separate problem; this method is hidden master-vs-served lag.
