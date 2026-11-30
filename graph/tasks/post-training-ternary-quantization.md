---
id: task:post-training-ternary-quantization
type: task
title: "Post-Training Ternary Quantization of Existing LLMs"
domain: "compression"
summary: "Converting existing pre-trained FP16 foundation models to ternary 1.58-bit representations without pretraining from scratch."
redirects:
  - when: "ternary 9B via online distill from a same-size teacher (Ternix; not ScaleQ-1.58 default)"
    to: "method:ternix"
current_sota:
  - method: method:scaleq-158
    as_of: "2026-08-26"
    benchmark: "Post-Training Ternarization Benchmark"
    metric: "perplexity recovery & throughput"
    value: "Default SOTA for ternarizing existing models"
    notes: "ScaleQ-1.58 (2608.01078)."
methods:
  - method:ternix
  - method:scaleq-158
  - method:sparse-bitnet
  - method:sherry
last_reviewed: '2026-11-30'
tags:
  - compression
  - quantization
  - ternary
  - ptq
---

# Post-Training Ternary Quantization of Existing LLMs

## SOTA Recommendation (as of 2026-08-26)
- **Primary Method**: **ScaleQ-1.58** (`method:scaleq-158`, 2608.01078).
- **Optional ternary 9B via online distill (not this first hop)**: `method:ternix` (`arXiv:2611.36480`). Shared group+source scales on all 427 text tensors from Qwen3.5-9B. Mean 50.16% (76.9% of BF16 65.25); 2.53 GB; 32.19 tok/s Ultra 5 / 51.85 Apple M6. Distinct from ScaleQ-1.58 / Sparse-BitNet. No public code. Does not replace ScaleQ-1.58.
