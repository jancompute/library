---
id: task:parameter-efficient-fine-tuning
type: task
title: "Parameter-Efficient Fine-Tuning (PEFT) & Low-Rank Adaptation"
domain: "efficiency"
summary: "Adapting large base models to downstream domain tasks with minimal trainable parameter updates and negligible compute overhead."
current_sota:
  - method: method:lr-matters-lora
    as_of: "2026-08-26"
    benchmark: "Single GPU PEFT / MMLU / GSM8k"
    metric: "accuracy vs parameter overhead"
    value: "Vanilla LoRA + rsLoRA + LR sweep SOTA (NOT DoRA)"
    notes: "Vanilla LoRA + rsLoRA + LR sweep (2602.04998, 2601.22708). 4-bit must: AQLoRA-Q (2608.23816) or AutoQRA (2602.22268)."
  - method: method:aqlora-q
    as_of: "2026-08-26"
    benchmark: "4-Bit Single GPU PEFT"
    metric: "speed and accuracy retention"
    value: "4-Bit SOTA Speed/Recipe Default"
    notes: "AQLoRA-Q (2608.23816) or AutoQRA (2602.22268)."
methods:
  - method:curvdelta
  - method:scalar-peft
  - method:deletion-tuning
  - method:lambdamix
  - method:stage-lora
  - method:sama
  - method:proland
  - method:simplex-lora
  - method:lr-matters-lora
  - method:aqlora-q
  - method:autoqra
  - method:scale
  - method:lora-unified-study
  - method:lords
  - method:beft
  - method:super-tuning
  - method:qlora
  - method:delora
  - method:dora
  - method:galore
  - method:lora
  - method:nora
  - method:gradcodes
  - method:ace-moe-peft
  - method:anlr-lora
  - method:iso-lora
  - method:dco
  - method:read-lora
last_reviewed: '2026-12-09'
redirects:
  - when: "scale and placement dominate PEFT method and precision under a consumer-GPU budget (not rsLoRA + LR sweep)"
    to: "paper:peft-scale-placement"
  - when: "LoRA RLVR rank collapse / structure over scale (not rsLoRA + LR sweep / not CISPO default)"
    to: "paper:lora-rlvr-rank-collapse"
  - when: "K-FAC low-curvature sequential PEFT (CurvDelta / CurvLoRA; not LoRA quality default)"
    to: "method:curvdelta"
  - when: "frozen activation-derived basis plus layer scalars (SCALAR; not LoRA quality default)"
    to: "method:scalar-peft"
  - when: "gate-projection binary-mask deletion (Deletion Tuning; not LoRA quality default)"
    to: "method:deletion-tuning"
  - when: "stage-specific LoRA SFT/RL spectral updates (Stage-LoRA; not LoRA quality default)"
    to: "method:stage-lora"
  - when: "Kronecker PEFT with quadratic rank (SaMA; not LoRA quality default)"
    to: "method:sama"
  - when: "LoRA Stiefel landing / Muon-style ProLand rather than LoRA quality default"
    to: "method:proland"
  - when: "simplex-projected LoRA rank allocation after a short warm-up (SimplexLoRA)"
    to: "method:simplex-lora"
  - when: "instruct FT under a behavioral-drift budget / layer-selective freeze of instruct models rather than LoRA quality"
    to: "task:instruct-sft-alignment"
  - when: "stacking independently trained LoRA adapters / sequential skill add without an inference router"
    to: "task:lora-skill-composition"
  - when: "preference-conditioned jointly trained per-objective LoRA GRPO (LambdaMix; not LoRA quality default)"
    to: "method:lambdamix"
tags:
  - efficiency
  - peft
  - low-rank
  - lora
---

# Parameter-Efficient Fine-Tuning (PEFT) & Low-Rank Adaptation

## Problem Definition
Adapting multi-billion parameter base models to downstream tasks with minimal trainable parameters on single GPU hardware.

## SOTA Recommendation (as of 2026-09-01)

- **Gotcha (scale and placement dominate method/precision)**: `paper:peft-scale-placement` (`arXiv:2612.11733`) on `task:lora-quality-tuning`. Scale +12.10 / placement +5.80 / method +2.20 / rank +1.70 / precision +0.80. Complements `paper:lora-task-format`. Does not retarget lr-matters-lora.
- **Gotcha (LoRA RLVR rank collapse)**: `paper:lora-rlvr-rank-collapse` (`arXiv:2611.27148`) on `task:lora-quality-tuning`. Qwen3-8B DeepMath-Hard \(r=64\) 73.1% → \(r=128\) 4.7%. Do not revive DoRA. Does not retarget lr-matters-lora or CISPO.
- **Optional K-FAC low-curvature PEFT (not this quality default)**: `method:curvdelta` (`arXiv:2611.24654`) on `task:lora-quality-tuning`. Gemma-3-1B math ALL 22.2 vs FT 19.4 / LoRA 17.5. Code xiaozi-max/curvdelta_learning. Does not replace the LR-sweep quality default.
- **Optional scalar PEFT (not this quality default)**: `method:scalar-peft` (`arXiv:2611.17784`) on `task:lora-quality-tuning`. Frozen activation-derived basis plus layer scalars. Does not replace the LR-sweep quality default.
- **Optional gate-projection deletion (not this quality default)**: `method:deletion-tuning` (`arXiv:2611.10866`) on `task:lora-quality-tuning`. Binary mask, writes no new values. Does not replace the LR-sweep quality default.
- **Optional preference-conditioned LoRA GRPO**: `method:lambdamix` (`arXiv:2611.09634`) on `task:multi-reward-rlvr`. Does not replace the LR-sweep quality default.
- **Optional SFT/RL spectral LoRA**: `method:stage-lora` (`arXiv:2611.08414`) on `task:lora-quality-tuning`. Does not replace the LR-sweep quality default.
- **Optional Kronecker PEFT**: `method:sama` (`arXiv:2611.04462`) on `task:lora-quality-tuning`. Does not replace the LR-sweep quality default.
- **Optional Stiefel-landing LoRA**: `method:proland` (`arXiv:2611.00236`) on `task:lora-quality-tuning`. Does not replace the LR-sweep quality default.
- **LoRA Quality 24GB**: **Vanilla LoRA + rsLoRA + LR sweep** (`method:lr-matters-lora`, 2602.04998, 2601.22708) — NOT DoRA. Unchanged. `method:nora` (`arXiv:2608.31036`) is a recommended RLVR-stable adapter upgrade, not a completed supersession of that default. `method:anlr-lora` (`arXiv:2609.05885`) is an optional per-rank LR plug-in. `method:iso-lora` (`arXiv:2609.12123`) is an active optimizer-shape / effective-rank note; does not replace the LR sweep. Drift-budget instruct layer-selective freeze is `method:dco` on `task:instruct-sft-alignment`, not a LoRA quality default.
- **MoE PEFT consolidation**: `method:ace-moe-peft` (`arXiv:2609.06072`, EMNLP 2026) groups expert adapters. Distinct from `method:ace` (agent memory). Does not replace the dense LoRA quality default.
- **LoRA Must 4-Bit**: **AQLoRA-Q** (`method:aqlora-q`, 2608.23816) or **AutoQRA** (`method:autoqra`, 2602.22268). Fully low-bit checkpoints with no high-precision adapter: `method:gradcodes` on `task:full-lowbit-finetune`.
- **Full-Parameter Memory-Efficient Pretrain**: **SCALE** (`method:scale`, 2506.16659) — not GaLore.
- **Not this task (stack independently trained adapters)**: `method:read-lora` on `task:lora-skill-composition` (`arXiv:2609.31600`). Canonical factors + read-only coupling, then fold. Does not retarget vanilla LoRA + rsLoRA + LR sweep or AQLoRA-Q.
