---
id: method:duet
type: method
title: DUET
category: quantization
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'fully low-bit fine-tune in quantized code space (GradCodeS default)'
  reason: 'GradCodeS remains the 4-bit code-space first hop; DUET is binary/ternary updates without an FP master'
  use_instead: method:gradcodes
- when: 'native 1.58-bit pretraining from scratch (Sparse-BitNet)'
  reason: 'Sparse-BitNet remains the 2026 BitNet line; DUET is discrete updates without master weights'
  use_instead: method:sparse-bitnet
- when: 'error-diffusion residual buffers for binary-weight on-device training'
  reason: 'Error diffusion keeps a residual buffer; DUET allocates a transition budget then TopK'
  use_instead: method:error-diffusion
- when: 'post-training ternarization of existing pre-trained LLMs (ScaleQ-1.58)'
  reason: 'ScaleQ-1.58 is PTQ ternarization; DUET trains ternary/binary weights in place'
  use_instead: method:scaleq-158
assumptions:
- 'Binary or ternary weights, no FP32 master. Optimizer-state compression optional. HYU-VAIL/DUET is README-only (`code_status: announced`). Distinct from Sparse-BitNet / Error-Diffusion / Sigma-Delta / ScaleQ-1.58 / GradCodeS.'
last_reviewed: '2026-12-14'
papers:
- paper:duet
recipes:
- recipe:duet
claims:
- benchmark: 'Qwen3-235B-A22B ternary FT on 4×H200'
  metric: 'peak memory per GPU / commonsense avg'
  value: '102.9 GiB, 8.8× vs STE 908 GiB / 6.8× vs ECO 703 GiB; avg 90.15 vs ECO 89.87'
  baseline: 'STE with FP32 optimizer states / ECO'
  date: '2026-12-14'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.18371
  notes: 'Does not replace GradCodeS or Sparse-BitNet. Weight storage 13.2 GiB vs STE 218.5 GiB.'
- benchmark: 'Ternary Qwen3 Commonsense170K FT; Llama-3.2-1B 10B-token QAT'
  metric: 'average zero-shot accuracy'
  value: 'Qwen3 avg 86.56 vs ECO 85.53 / STE 86.24; QAT 52.0 vs ECO 49.7 / DQT 41.3 / STE 52.7; compressed ECO 42.6, DUET stays 52.0'
  baseline: ECO / STE / DQT
  date: '2026-12-14'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.18371
  notes: 'Binary Llama-200M C4 val loss 3.0646 vs STE 3.1596.'
tags:
- ternary
- binary
- quantization
- active
---

# DUET

## Method Overview
Train binary and ternary weights with no full-precision master. Match total target-update magnitude in expectation, stochastically round the transition count, and move the TopK largest-magnitude weights. Reset first moments after a transition. Compress optimizer states without the SR variance penalty that breaks ECO.

## When to Use
- Binary/ternary fine-tune, QAT, or from-scratch pretrain when FP masters will not fit.

## When NOT to Use
4-bit code-space FT remains `method:gradcodes`. Native 1.58-bit pretrain remains `method:sparse-bitnet`. Residual-buffer on-device binary remains `method:error-diffusion`. PTQ ternarization remains `method:scaleq-158`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:full-lowbit-finetune` with a mention on `task:1bit-extreme-quantization`. Distinct from Sparse-BitNet / Error-Diffusion / Sigma-Delta / ScaleQ-1.58 / GradCodeS. Does **not** replace GradCodeS or Sparse-BitNet.

## Gotchas & Failure Modes
- **code: announced** HYU-VAIL/DUET is README-only as of 2026-12-14. Models at huggingface.co/HYU-VAIL.
- Exclude outward moves at quantization boundaries. Channel-wise (row-wise) budgets.
- ECO with compressed moments drops 7.1 pp on 10B-token QAT; DUET does not.
