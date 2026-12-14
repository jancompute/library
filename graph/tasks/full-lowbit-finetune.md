---
id: task:full-lowbit-finetune
type: task
title: "Fully Low-Bit Fine-Tuning in Quantized Code Space"
domain: "efficiency"
summary: "Adapt an already-quantized model while keeping every targeted checkpoint in the same low-bit representation, with no high-precision residual adapter at inference."
scope: "Deployment-faithful fine-tuning over quantization codes and scales (NF4 / INT4 / MXFP4) so the optimized state is the deployed state."
out_of_scope:
  - "4-bit PEFT that keeps a high-precision LoRA adapter at inference (AQLoRA-Q / QLoRA)"
  - "Native FP4 hardware training from scratch (Quartet-II / MXFP4 pretrain)"
  - "24GB quality LoRA in BF16/FP16 (vanilla LoRA + rsLoRA + LR sweep)"
  - "Post-training ternarization of an existing SOTA LLM (ScaleQ-1.58)"
redirects:
  - when: "discrete binary/ternary updates without FP master (DUET; not GradCodeS default / not Sparse-BitNet)"
    to: "method:duet"
  - when: "block-local N:M mask discovery (BLADE; not GradCodeS default / not Quartet-II)"
    to: "method:blade"
  - when: "closed-loop teacher steering for quantized agents (SteerDistill; not GradCodeS default)"
    to: "method:steerdistill"
  - when: "train native SwiGLU gate as top-k FFN router (SGA-Sparse)"
    to: "method:sga-sparse"
  - when: "forward-only block-spectral phone specialists (FuRA-S; mixed adapter OK)"
    to: "method:fura-s"
  - when: "message-passing post-training quantization that does not commit a block before neighbors (MPQ)"
    to: "method:mpq"
  - when: "QAT recovery via self-generated trajectories (Right On Q)"
    to: "method:right-on-q"
  - when: "E8-QAT 2-bit QAT with implicit lattice codebooks"
    to: "method:e8-qat"
  - when: "ultra-low-bit QAT recovery via on-policy reverse-KL (OnlineQAT)"
    to: "method:onlineqat"
  - when: "memory must fit a 4-bit stack but a mixed-precision adapter at inference is acceptable"
    to: "task:4bit-peft-quantization"
  - when: "native FP4 forward/backward hardware training from scratch"
    to: "task:fp4-hardware-training"
  - when: "quality LoRA on 24GB without a fully quantized checkpoint constraint"
    to: "task:lora-quality-tuning"
last_reviewed: '2026-12-14'
current_sota:
  - method: method:gradcodes
    as_of: "2026-09-01"
    benchmark: "Llama-3.2-1B-Instruct GSM8K fully 4-bit"
    metric: "GSM8K accuracy"
    value: "GradCodeS Full 41.63 vs PV-Tuning 36.92 vs QLoRA-4Merge 24.79 vs Base-4 25.85"
    notes: "GradCodeS (2608.30908). Does not replace AQLoRA-Q as 4-bit PEFT default or Quartet-II as NVFP4 hardware training."
methods:
  - method:duet
  - method:blade
  - method:steerdistill
  - method:sga-sparse
  - method:fura-s
  - method:mpq
  - method:right-on-q
  - method:e8-qat
  - method:onlineqat
  - method:gradcodes
  - method:aqlora-q
  - method:autoqra
  - method:qlora
  - method:quartet-ii
tags:
  - efficiency
  - quantization
  - 4bit
  - low-bit
  - code-space
  - gradcodes
---

# Fully Low-Bit Fine-Tuning in Quantized Code Space

## Problem Definition
Fine-tune targeted transformer weights that must remain in a chosen low-bit datatype (NF4, INT4, or MXFP4) at every accepted checkpoint. Only datatype-permitted scale metadata is extra. Mixed-precision adapters and post-hoc requantization are out of scope because they make the optimized state differ from the deployed state.

## Evaluation Protocol & Benchmarks
- **Primary Benchmarks**: GSM8K accuracy, AlpacaEval win rate, MASSIVE en-US exact match on Qwen3-0.6B and Llama-3.2-1B/3B-Instruct under fully 4-bit deployment.
- **Evaluation Pitfalls**: Do not compare against QLoRA-16A or other mixed-precision adapters as if they were fully 4-bit. Do not treat this as native FP4 pretraining.

## SOTA Recommendation (as of 2026-09-01)
- **Optional discrete binary/ternary updates without FP master (not this deployed-checkpoint hop)**: `method:duet` (`arXiv:2612.18371`). Transition budget then TopK. Qwen3-235B-A22B ternary FT 4×H200 102.9 GiB/GPU, 8.8× vs STE 908 / 6.8× vs ECO 703; avg 90.15 vs ECO 89.87. Mention on `task:1bit-extreme-quantization`. Distinct from GradCodeS / Sparse-BitNet / Error-Diffusion / ScaleQ-1.58. GitHub HYU-VAIL/DUET README-only. Does not replace GradCodeS.
- **Optional block-local N:M (not this deployed-checkpoint hop)**: `method:blade` (`arXiv:2612.12170`). Matches MaskLLM 2:4 at ~26× less GPU mem / 49× fewer GPU-h (25.9 vs 1280 A100-h LLaMA-2-7B); 4:8 +2.0–3.5 pp; Qwen3-0.6B/4B / GPT-OSS-20B 4:8 MLP 78/85/92% dense thinking vs 59/81/88% one-shot. Mention on `task:fp4-hardware-training`. Pair with `paper:sparsity-24-vs-quant`. Distinct from GradCodeS / Quartet-II. No public code. Does not replace GradCodeS.
- **Optional closed-loop agent QAT (not this deployed-checkpoint hop)**: `method:steerdistill` (`arXiv:2611.13410`). W4A16 within $1$ of BF16; $\tau^2$ vs QeRL $+1.84$ pp at $67\%$ fewer GPU-h. Code air-embodied-brain/SteerDistill. Does not replace GradCodeS.
- **Optional SwiGLU-gate sparse FFN (not this deployed-checkpoint hop)**: `method:sga-sparse` (`arXiv:2611.11223`). $75$–$85\%$ FFN sparsity, $0.2$–$2.7$pp of dense; PTQ degrades so continued-QAT/joint-QAT; $2.5$-bit-eq matches dense $3$-bit QAT. No public code. Does not replace GradCodeS.
- **Optional forward-only phone specialists (not this deployed-checkpoint hop)**: `method:fura-s` (`arXiv:2611.04797`) on `task:4bit-peft-quantization`. Does not replace GradCodeS.
- **Primary Method**: **GradCodeS** (`method:gradcodes`, `paper:gradcodes` `arXiv:2608.30908`) for code-space surrogate gradients plus guided discrete search.
- **Not This Task**: `method:aqlora-q` remains the 4-bit PEFT speed/recipe default; `method:quartet-ii` remains NVFP4 hardware training.
- **Optional ultra-low-bit QAT recovery (not this first hop)**: `method:onlineqat` (`arXiv:2610.09346`) block-wise QAT then on-policy reverse-KL vs a full-precision teacher. Qwen3-1.7B 57.28 W3A16 / 32.52 W2A16. No public code. Does not replace GradCodeS, OPD, or Quartet-II.
