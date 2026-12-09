---
id: method:blade
type: method
title: BLADE
category: compression
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'deployed checkpoint must stay NF4/INT4/MXFP4 with no high-precision adapter'
  reason: 'GradCodeS remains the fully low-bit FT first hop; BLADE discovers N:M masks, not quantization codes'
  use_instead: method:gradcodes
- when: 'native FP4 forward/backward hardware training from scratch'
  reason: 'Quartet-II remains NVFP4 hardware training; BLADE is block-local N:M mask discovery'
  use_instead: method:quartet-ii
- when: '2:4 semi-structured sparsity vs dropping to the next lower precision'
  reason: 'sparsity-24-vs-quant is the gotcha that 2:4 is the worse next step if a lower precision exists; BLADE is a mask-search recipe'
  use_instead: paper:sparsity-24-vs-quant
- when: 'memory must fit a 4-bit stack but a mixed-precision adapter at inference is acceptable'
  reason: 'AQLoRA-Q remains 4-bit PEFT; BLADE is N:M sparsity, not PEFT'
  use_instead: method:aqlora-q
assumptions:
- 'Block-local N:M mask discovery with error compensation. Lion transfers for the mask stage. Distinct from GradCodeS / Quartet-II / MaskLLM (not a library node). Pair with paper:sparsity-24-vs-quant. No public GitHub as of 2026-12-09 (`code_status: none`).'
last_reviewed: '2026-12-09'
papers:
- paper:blade
recipes:
- recipe:blade
claims:
- benchmark: 'LLaMA-2-7B 2:4 vs MaskLLM'
  metric: 'GPU memory / GPU-h to match MaskLLM 2:4'
  value: '~26× less GPU mem / 49× fewer GPU-h (25.9 vs 1280 A100-h)'
  baseline: 'MaskLLM 1280 A100-h'
  date: '2026-12-09'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.12170'
  notes: 'Block-local Gumbel-softmax keep-patterns plus re-optimize surviving weights. Distinct from GradCodeS / Quartet-II. No public code. Mention on task:fp4-hardware-training.'
- benchmark: '4:8 vs strongest baseline; Qwen3-0.6B/4B / GPT-OSS-20B 4:8 MLP thinking-mode retention'
  metric: 'accuracy vs strongest 4:8 / fraction of dense thinking-mode'
  value: '+2.0–3.5 pp vs strongest baseline; 78 / 85 / 92% dense vs 59 / 81 / 88% one-shot'
  baseline: 'one-shot 4:8 and strongest learned 4:8'
  date: '2026-12-09'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.12170'
  notes: '4:8 models beat MaskLLM 2:4. Pair with paper:sparsity-24-vs-quant. Does not replace GradCodeS or Quartet-II.'
tags:
- sparsity
- n-m
- compression
- active
---

# BLADE

## Method Overview
BLADE recasts whole-model N:M as a sequence of block-local solves. Each block trains against the dense model's outputs on already-compressed upstream activations, then Gumbel-softmax searches per-group keep-patterns and re-optimizes surviving weights under the frozen mask. Only Lion transfers for the mask stage.

## When to Use
- Hardware N:M masks when MaskLLM is too expensive or OOMs at 4:8, and dropping precision is not the next step.

## When NOT to Use
Fully low-bit FT remains `method:gradcodes`. Native FP4 remains `method:quartet-ii`. If a lower precision exists, read `paper:sparsity-24-vs-quant` before choosing 2:4. 4-bit PEFT remains `method:aqlora-q`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:full-lowbit-finetune` with a mention on `task:fp4-hardware-training`. Distinct from GradCodeS / Quartet-II / MaskLLM (not a library node). Does **not** replace GradCodeS or Quartet-II.

## Gotchas & Failure Modes
- This is N:M sparsity, not quantization codes. Do not retarget GradCodeS.
- No public GitHub as of 2026-12-09.
