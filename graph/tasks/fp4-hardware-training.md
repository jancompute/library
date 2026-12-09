---
id: task:fp4-hardware-training
type: task
title: "Native FP4 Hardware Training"
domain: "compression"
summary: "End-to-end 4-bit floating-point forward and backward pass training on modern GPU accelerators."
redirects:
  - when: "native NVFP4 sparse activation residual + activation-aware rounding (ResRound; not Quartet-II default / not CHALICE PTQ)"
    to: "method:resround"
  - when: "block-local N:M mask discovery (BLADE; not native FP4 training / not GradCodeS)"
    to: "method:blade"
  - when: "hardware-legal FP4 PTQ codes/scales (CHALICE; not native FP4 training / not DualQuant / not ResCom / not SoScale)"
    to: "method:chalice"
  - when: "Hessian-aware hierarchical FP4 scale-code search (SoScale; not native FP4 training)"
    to: "method:soscale"
  - when: "nGPT looped 4B NVFP4 recipe (Dory; not Quartet-II default)"
    to: "method:dory"
  - when: "MXFP8/NVFP4 Blackwell attention train kernels (FLAMIA; not Quartet-II default)"
    to: "method:flamia"
  - when: "MXFP4 MoE LLM train recipe that closes the gap to BF16 (ALTO)"
    to: "method:alto-mxfp4"
  - when: "MXFP4 MoE LLM train recipe that closes the gap to BF16 (ALTO)"
    to: "method:alto-mxfp4"
  - when: "activation-residual compensation for W+A PTQ (ResCom; not native FP4 training)"
    to: "method:rescom"
  - when: "2:4 semi-structured sparsity vs dropping to the next lower precision"
    to: "paper:sparsity-24-vs-quant"
  - when: "NVFP4 pretrain recipe ingredients at 8B / 30B-A3B (not Quartet-II default)"
    to: "method:nvfp4-pretrain-recipe"
  - when: "dual-scale calibration-free W+A PTQ for AR LLMs (not native FP4 training)"
    to: "method:dualquant"
  - when: "calibration-free dLLM quantization (SoloQ; mask/step activation shift)"
    to: "method:soloq"
  - when: "FP4 RL train-side vs rollout-side quantization mismatch (TRACE / TRIAGE)"
    to: "task:fp4-rl-train-rollout-alignment"
  - when: "mixed-precision scaling law for which forward/backward pass to keep high precision"
    to: "method:mixed-precision-scaling"
current_sota:
  - method: method:quartet-ii
    as_of: "2026-08-26"
    benchmark: "NVFP4 Hardware Training Benchmarks"
    metric: "training throughput & numerical stability"
    value: "Default SOTA for NVFP4 hardware training"
    notes: "Quartet-II NVFP4 (2601.22813) / MXFP4 (2605.09825) / Kimi-K3 QAT."
  - method: method:mxfp4-mi355x
    as_of: "2026-08-26"
    benchmark: "Microscaled FP4 Benchmark"
    metric: "numerical stability"
    value: "Co-Default SOTA for microscaling FP4"
    notes: "MXFP4 (2605.09825)."
methods:
  - method:resround
  - method:blade
  - method:chalice
  - method:soscale
  - method:dory
  - method:flamia
  - method:rescom
  - method:alto-mxfp4
  - method:alto-mxfp4
  - method:nvfp4-pretrain-recipe
  - method:mixed-precision-scaling
  - method:dualquant
  - method:soloq
  - method:quartet-ii
  - method:mxfp4-mi355x
  - method:kimi-k3
  - method:gradcodes
  - method:kbbq
  - method:trace
  - method:triage
last_reviewed: '2026-12-09'
tags:
  - compression
  - quantization
  - fp4
  - hardware-training
---

# Native FP4 Hardware Training

## SOTA Recommendation (as of 2026-08-26)

- **Optional native NVFP4 residual+rounding (not this training default)**: `method:resround` (`arXiv:2612.11732`). GPT-2 345M / Llama 1.24B recover 30.7% / 40.0% of the TE-NVFP4 vs BF16 final-5% val-loss gap; Llama 2 7B / Llama 3.1 8B 1.33× / 1.30× BF16 throughput, 96.6% / 96.3% of TE-NVFP4. Distinct from Quartet-II / DualQuant / ResCom / SoScale / CHALICE. Code lhn-zhng/ResRound. Does not replace Quartet-II.
- **Related block-local N:M (not this training default)**: `method:blade` (`arXiv:2612.12170`) on `task:full-lowbit-finetune`. MaskLLM 2:4 at ~26× less GPU mem / 49× fewer GPU-h. Distinct from GradCodeS / Quartet-II. No public code. Does not replace Quartet-II.
- **Optional hardware-legal FP4 PTQ codes/scales (not this training default)**: `method:chalice` (`arXiv:2612.04850`). Leads Avg in 4/10 blocks including both Qwen3.5-9B; WikiText-2 RTN 9.283→8.805. Distinct from Quartet-II / DualQuant / ResCom / SoScale. No public code. Does not replace Quartet-II.
- **Optional Hessian-aware FP4 scale search (not this training default)**: `method:soscale` (`arXiv:2611.16426`). Qwen3-14B W4A4 retains 97.17%/99.20%/99.40% of BF16 avg under MXFP4/NVFP4/HiF4. Distinct from DualQuant / ResCom. No public code. Does not replace Quartet-II.
- **Optional nGPT looped 4B NVFP4 recipe (not this hardware default)**: `method:dory` (`arXiv:2611.03998`) on `task:elastic-depth-looped-lm`. 4.5T of 6T tokens in NVFP4. Does not replace Quartet-II.
- **Optional Blackwell attention kernels**: `method:flamia` (`arXiv:2611.03344`). 1.10–1.40× B200 / 1.06–1.42× B300. Code yandex-research/flamia-blackwell-attention. Does not replace Quartet-II.
- **Primary Method**: **Quartet-II NVFP4** (`method:quartet-ii`, 2601.22813) / **MXFP4** (`method:mxfp4-mi355x`, 2605.09825) / **Kimi-K3 QAT**. Unchanged.
- **Fully low-bit fine-tune of an already-quantized checkpoint**: `method:gradcodes` on `task:full-lowbit-finetune`. Not native FP4 hardware training.
- **Optional W4A4 noise-law / spectrum-flattening note**: `method:kbbq` (`arXiv:2609.08135`). Active PTQ-style inference niche. Does not replace Quartet-II or MXFP4.
- **Optional calibration-free W+A PTQ (not this training default)**: `method:dualquant` (`arXiv:2610.13767`) dual-scale reconstruction MSE; matches or exceeds SmoothQuant without calibration; packed W4A4 up to 2.61× memory cut. No public code. Does not replace Quartet-II, KBBQ, or AQLoRA-Q.
- **Optional calibration-free dLLM PTQ (not this training default)**: `method:soloq` (`arXiv:2610.07121`) rotation PTQ for full-sequence and block-diffusion LMs; NVFP4 up to 2.61× peak-memory / 2.24× e2e. GitHub Intelligent-Computing-Lab-Panda/SoloQ 404. Does not replace Quartet-II or A2D.
- **Not this task (FP4 RL train–rollout mismatch)**: `task:fp4-rl-train-rollout-alignment` / `method:trace` (`arXiv:2610.07767`) + `method:triage` (`arXiv:2610.07043`). Dual-active. Does not replace Quartet-II.

- **Optional mixed-precision scaling law (not this training default)**: `method:mixed-precision-scaling` (`arXiv:2610.17637`). Separates capacity vs optimization-error of forward/backward quantization. Fwd-only NVFP4 +0.94–1.22% vs bwd-only +0.32–0.72% on 430M Qwen3 at 12.8B tokens. No public code. Does not replace Quartet-II / MXFP4.
- **Optional NVFP4 pretrain recipe ablation**: `method:nvfp4-pretrain-recipe` (`arXiv:2610.24343`, ICML 2026 AdaptFM). Selective high-precision layers; stacked recipe vs NVIDIA 2025 / Quartet-II / TetraJet. Does not replace Quartet-II.
