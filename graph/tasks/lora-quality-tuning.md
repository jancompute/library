---
id: task:lora-quality-tuning
type: task
title: "LoRA Quality Tuning on Single GPU"
domain: "efficiency"
summary: "Maximizing accuracy and representation retention during single-GPU low-rank adaptation without parameter bloat."
current_sota:
  - method: method:lr-matters-lora
    as_of: "2026-08-26"
    benchmark: "Single GPU PEFT / MMLU / GSM8k"
    metric: "accuracy vs parameter overhead"
    value: "Matches/exceeds DoRA"
    notes: "Vanilla LoRA + rsLoRA + LR sweep (2602.04998, 2601.22708) NOT DoRA."
methods:
  - method:curvdelta
  - method:scalar-peft
  - method:deletion-tuning
  - method:stage-lora
  - method:sama
  - method:proland
  - method:simplex-lora
  - method:lora-init-asymmetric
  - method:normtune
  - method:mupace
  - method:topa
  - method:regra
  - method:dt-lora
  - method:lr-matters-lora
  - method:lora-unified-study
  - method:super-tuning
  - method:dora
  - method:delora
  - method:lora
  - method:nora
  - method:anlr-lora
  - method:iso-lora
  - method:read-lora
last_reviewed: '2026-12-09'
redirects:
  - when: "scale and placement dominate PEFT method and precision under a consumer-GPU budget (not rsLoRA + LR sweep)"
    to: "paper:peft-scale-placement"
  - when: "LoRA RLVR rank collapse / structure over scale (not rsLoRA + LR sweep / not CISPO default)"
    to: "paper:lora-rlvr-rank-collapse"
  - when: "K-FAC low-curvature sequential PEFT (CurvDelta / CurvLoRA; not rsLoRA + LR sweep)"
    to: "method:curvdelta"
  - when: "frozen activation-derived basis plus layer scalars (SCALAR; not rsLoRA + LR sweep)"
    to: "method:scalar-peft"
  - when: "gate-projection binary-mask deletion (Deletion Tuning; not rsLoRA + LR sweep)"
    to: "method:deletion-tuning"
  - when: "stage-specific LoRA SFT/RL spectral updates (Stage-LoRA; not rsLoRA + LR sweep)"
    to: "method:stage-lora"
  - when: "Kronecker PEFT with quadratic rank (SaMA; not rsLoRA + LR sweep)"
    to: "method:sama"
  - when: "LoRA Stiefel landing / Muon-style ProLand (not rsLoRA + LR sweep)"
    to: "method:proland"
  - when: "simplex-projected LoRA rank allocation after a short warm-up (SimplexLoRA)"
    to: "method:simplex-lora"
  - when: "task format / LR confound in LoRA vs full FT (not rsLoRA + LR sweep)"
    to: "paper:lora-task-format"
  - when: "LoRA initialization for robust asymmetric learning rates (not rsLoRA + LR sweep)"
    to: "method:lora-init-asymmetric"
  - when: "norm-guided PEFT for reasoning-intensive tasks (NormTune)"
    to: "method:normtune"
  - when: "MuPACE Muon for LoRA (meta-learned global step size)"
    to: "method:mupace"
  - when: "block-wise Toeplitz adaptation (ToPA; not rsLoRA + LR sweep)"
    to: "method:topa"
  - when: "rank measures of fine-tuning updates need a noise baseline"
    to: "paper:rank-noise-baseline"
  - when: "stacking independently trained LoRA adapters / sequential skill add without an inference router"
    to: "task:lora-skill-composition"
  - when: "dynamic tangent LoRA branch via residual-gradient SVD (not rsLoRA + LR sweep)"
    to: "method:dt-lora"
  - when: "two-stage residual-gradient complementary LoRA (ReGRA)"
    to: "method:regra"
tags:
  - efficiency
  - peft
  - lora
  - quality
---

# LoRA Quality Tuning on Single GPU

## SOTA Recommendation (as of 2026-09-01)

- **Gotcha (scale and placement dominate method/precision)**: `paper:peft-scale-placement` (`arXiv:2612.11733`). GSM8K effect sizes scale +12.10 / placement +5.80 / method +2.20 / rank +1.70 / precision +0.80; adapted 1.5B 71.40±0.27 vs unadapted 7B 68.50±0.42. Complements `paper:lora-task-format`. Does not retarget lr-matters-lora.
- **Gotcha (LoRA RLVR rank collapse)**: `paper:lora-rlvr-rank-collapse` (`arXiv:2611.27148`). Qwen3-8B DeepMath-Hard \(r=64\) 73.1% → \(r=128\) 4.7% / \(r=256\) 2.3%. Do not revive DoRA. Code Shrimpstanot/structure-over-scale. Does not retarget lr-matters-lora or CISPO.
- **Optional K-FAC low-curvature PEFT (not this quality default)**: `method:curvdelta` (`arXiv:2611.24654`). Gemma-3-1B math ALL 22.2 vs FT 19.4 / LoRA 17.5; Llama-2-7B math CurvLoRA ALL 40.1 vs Replay 40.2 / FT 33.4. Code xiaozi-max/curvdelta_learning. Mention on `task:parameter-efficient-fine-tuning`. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.
- **Optional scalar PEFT (not this quality default)**: `method:scalar-peft` (`arXiv:2611.17784`). Freeze an activation-derived basis; train layer-specific scalars. Qwen2.5-7B commonsense 88.9 vs LoRA r=8 88.8 at ~1/25 params; LLaMA3-8B 87.3 vs 87.4; mem −20%, throughput +6%. No public code. Mention on `task:parameter-efficient-fine-tuning`. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.
- **Optional gate-projection deletion (not this quality default)**: `method:deletion-tuning` (`arXiv:2611.10866`). Binary mask, writes no new values; Llama-3-8B GSM8K $83.55$ vs FFT $83.24$ at $8.4$ MB. Code agentic-learning-ai-lab/deleting-weights. HF Daily leftover. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.
- **Optional SFT/RL spectral LoRA (not this quality default)**: `method:stage-lora` (`arXiv:2611.08414`). SFT flattens full $B$ with SGD-style $\mathcal{M}$; RL flattens only the orthogonal-to-subspace Adam component. GSM8K Llama-3.2-1B/3B SFT $22.82$ / $45.72$ vs Adam $22.24$ / $42.99$; RL $10.00$ / $47.66$ vs $7.61$ / $42.36$. No public code. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.
- **Optional Kronecker PEFT (not this quality default)**: `method:sama` (`arXiv:2611.04462`, NeurIPS 2026). Quadratic rank vs LoRA. No public code. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.
- **Optional Stiefel-landing LoRA (not this quality default)**: `method:proland` (`arXiv:2611.00236`). Highest average among compared methods on 11 GLUE/decoder tasks. No public code. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.
- Use **Vanilla LoRA + rsLoRA + LR sweep** (`method:lr-matters-lora`, 2602.04998, 2601.22708) — NOT DoRA. Unchanged.
- **Recommended upgrade candidate** for RLVR-stable adapters: `method:nora` (`arXiv:2608.31036`). Status active; not a first-hop replacement of the LR-sweep quality default.
- **Optional anisotropic per-rank LR**: `method:anlr-lora` (`arXiv:2609.05885`). Active beside NoRA. Does not replace the LR sweep.
- **Active optimizer-shape / effective-rank note**: `method:iso-lora` (`arXiv:2609.12123`). AdamW vs SGD/Muon effective rank. Does not replace the LR-sweep quality default.
- **Not this task (stack independently trained adapters)**: `method:read-lora` on `task:lora-skill-composition` (`arXiv:2609.31600`). Does not retarget the LR-sweep quality default.
- **Optional dynamic-tangent LoRA (not this quality default)**: `method:dt-lora` (`arXiv:2610.17730`). VTAB-1K 76.2 vs LoRA 75.7; COCO r=16 avg 46.6 (+8.2). GitHub Snipine/DT-LoRA announced. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.
- **Optional two-stage residual-gradient LoRA (not this quality default)**: `method:regra` (`arXiv:2610.19700`). RoBERTa-base GLUE 84.74 vs LoRA r=8 83.21 / r=16 83.97. Code Fanyao-Li/ReGRA. Distinct from DT-LoRA. Does not replace the LR-sweep quality default.
- **Optional block-wise Toeplitz PEFT**: `method:topa` (`arXiv:2610.22883`). Code scongl/ToPA. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.
- **Gotcha (rank-of-update)**: `paper:rank-noise-baseline` (`arXiv:2610.22438`). Counting rank sits near noise; stable rank does not. Does not retarget the LR sweep.

