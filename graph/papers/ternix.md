---
id: paper:ternix
type: paper
title: 'Ternix: Learning and Deploying Ternary Language Models with Shared Scaling'
authors:
- Guoxiang Xu
- Guozhen Ji
- Qi Sun
- Cheng Zhuo
year: 2026
month: 11
arxiv_id: '2611.36480'
url: https://arxiv.org/abs/2611.36480
methods:
- method:ternix
cites:
- paper:scaleq-158
- paper:sparse-bitnet
tags:
- ternary
- quantization
- cpu-deploy
- active
---

# Ternix: Learning and Deploying Ternary Language Models with Shared Scaling

## Abstract Summary
Ternix-9B jointly learns ternary connections and shared group plus source scales across all 427 text tensors by online distillation from Qwen3.5-9B. CPU inference uses compact encoding, table-lookup matmul, and phase-specific scheduling. Distinct from ScaleQ-1.58 (post-train ternarization of an existing checkpoint) and Sparse-BitNet (native 1.58-bit pretrain). Ternix.cpp is not public; Quiet-Intelligence/TernixEngine is unrelated.

## Key Contributions
1. Shared group+source scales on every text tensor under online distill.
2. Packed CPU kernels with table lookup rather than GPU QAT recovery.
3. 9B ternary checkpoint at 2.53 GB.

## Empirical Highlights
Mean 50.16% on seven full benchmarks (76.9% of BF16 teacher 65.25). Decode 32.19 tok/s on Intel Core Ultra 5 and 51.85 tok/s on Apple M6. Does not retarget ScaleQ-1.58 or Sparse-BitNet. `code_status: none` as of 2026-11-30.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.36480`
- Code: `none found (`code_status: none`).`
