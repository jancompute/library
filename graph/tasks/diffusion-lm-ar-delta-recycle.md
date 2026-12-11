---
id: task:diffusion-lm-ar-delta-recycle
type: task
title: "Diffusion-LM Recycle of Autoregressive Post-Training Deltas"
domain: "diffusion"
summary: "Reuse an autoregressive post-training weight delta on a converted discrete diffusion LM instead of (or before) running diffusion post-training from scratch."
scope: "Adding an AR post-training delta onto a converted dLLM base, and composing that recycle with direct diffusion post-training. First hop is A2D. Not image/flow reward alignment, not discrete-DLM canvas RL, not AR multi-token serving."
out_of_scope:
  - "Text-to-image / flow reward alignment (DiffusionOPSD / Self-OPD)"
  - "Discrete DLM curriculum RL with a teacher canvas (CanvasAnneal)"
  - "Lossless multi-token / diffusion-augmented AR serving (Uno)"
  - "Dense AR Pass@1 RLVR (CISPO)"
  - "Continuous diffusion language model pretrain (SemiCat / DoubleCat)"
redirects:
  - when: "AR→blockwise semi-continuous DLM conversion (SC-dLLM; not A2D / not JustOPD / not Lafa)"
    to: "method:sc-dllm"
  - when: "resolution-lifted policy optimization / shared completion-fiber potential (ReLPO; not ForkGRPO / not A2D / not JustOPD)"
    to: "method:relpo"
  - when: "insert/delete Levenshtein post-train on a masked dLLM (not lookahead-edit LED / not AR-delta recycle)"
    to: "method:levenshtein-edit-dlm"
  - when: "GRPO unmask/retain/remask policy on a frozen dLLM (ReMaRL; not AR-delta recycle / not TDLM / not ForkGRPO)"
    to: "method:remar"
  - when: "full-block unbiased ELBO for masked dLLM post-train (SEBO; not AR-delta recycle)"
    to: "method:sebo"
  - when: "LoRA-only AR to masked DLM conversion (BYOD; not a weight-delta recycle)"
    to: "method:byod"
  - when: "cross-budget self-distillation for masked dLLMs (HiLo-RD)"
    to: "method:hilo-rd"
  - when: "unified discrete-diffusion cross-paradigm OPD (NLD-Uni)"
    to: "method:nld-uni"
  - when: "temporal self-conditioning inside a frozen masked dLLM (TDLM)"
    to: "method:tdlm"
  - when: "dLLM unmasking-schedule distillation (dSpark)"
    to: "method:dspark"
  - when: "denoising token credit assignment for dLLM RL (DTCA)"
    to: "method:dtca"
  - when: "masked dLLM lookahead-edit SFT (LED; not AR-delta recycle)"
    to: "method:led"
  - when: "calibration-free dLLM quantization (not AR-delta recycle)"
    to: "method:soloq"
  - when: "aligning text-to-image diffusion or flow models with rewards"
    to: "task:posttrain-diffusion"
  - when: "curriculum RL for a discrete diffusion LM (canvas anneal), not AR-delta recycle"
    to: "method:canvasanneal"
  - when: "lossless multi-token / diffusion-augmented AR serving"
    to: "task:diffusion-augmented-ar"
  - when: "single-turn dense math/code Pass@1 RLVR"
    to: "task:math-code-rl-dense"
  - when: "continuous diffusion language model pretrain (self-conditioning / SemiCat), not AR-delta recycle"
    to: "task:continuous-diffusion-lm-pretrain"
  - when: "AR→discrete-dLLM on-policy distillation (JustOPD), not a weight-delta recycle"
    to: "method:justopd"
  - when: "16x DLM-vs-AR pretrain compute gap under ELBO vs exact likelihood"
    to: "paper:dlm-ar-compute-gap"
  - when: "dLLM RL that forks from high-entropy intermediate states (ForkGRPO)"
    to: "method:forkgrpo"
current_sota:
  - method: method:a2d
    as_of: "2026-10-07"
    benchmark: "AR post-training delta added to a converted dLLM base"
    metric: "approach to direct diffusion post-training; composition with it"
    value: "AR delta on converted dLLM approaches direct diffusion PT and composes with it; AR/diffusion deltas nearly orthogonal"
    notes: "A2D (2610.08108). Method status active. Does not replace DiffusionOPSD / Self-OPD / CanvasAnneal."
methods:
  - method:sc-dllm
  - method:relpo
  - method:levenshtein-edit-dlm
  - method:remar
  - method:sebo
  - method:byod
  - method:hilo-rd
  - method:nld-uni
  - method:tdlm
  - method:dspark
  - method:dtca
  - method:led
  - method:forkgrpo
  - method:justopd
  - method:semicat
  - method:soloq
  - method:a2d
  - method:canvasanneal
  - method:diffusion-opsd
  - method:self-opd
  - method:uno
last_reviewed: '2026-12-11'
tags:
  - diffusion
  - post-training
  - dllm
  - weight-delta
---

# Diffusion-LM Recycle of Autoregressive Post-Training Deltas

## Problem Definition
Discrete diffusion LMs converted from AR checkpoints often lag the AR post-trained sibling. Training the dLLM from scratch is expensive. This task owns **recycling the AR post-training weight delta** onto the converted dLLM, and whether that delta composes with a later diffusion post-train.

This is **not** image/flow reward alignment and not CanvasAnneal.

## Evaluation Protocol
- **Primary Benchmarks**: converted dLLM vs direct diffusion post-training vs AR-delta recycle vs recycle-then-diffusion; orthogonality of AR vs diffusion deltas.
- **Evaluation Pitfalls**: Do not treat this as Uno serving or as DiffusionOPSD image alignment.

## SOTA Recommendation (as of 2026-10-07)
- **Related AR→blockwise semi-continuous conversion (not this recycle hop)**: `method:sc-dllm` (`arXiv:2612.16310`) on `task:continuous-diffusion-lm-pretrain`. Qwen2.5-Instruct 1.5B / 7B overall 46.8 / 63.89 vs Fast-dLLM v2 45.0 / 60.3. Code xyangzhou/SC-dLLM. Distinct from A2D / JustOPD / BYOD / Lafa / SemiCat. Does not replace A2D.
- **Optional Levenshtein insert/delete dLLM post-train (not this recycle hop)**: `method:levenshtein-edit-dlm` (`arXiv:2611.23750`). LLaDA2.1-Mini 16B conf-guided 54.86→57.10 / conf-free 27.52→47.19; block 128 36.97→51.34. Distinct from `method:led` (lookahead-edit SFT). Code inclusionAI/LLaDA2.X. Does not replace A2D.
- **Optional frozen-dLLM remask policy (not this recycle hop)**: `method:remar` (`arXiv:2611.22576`). ~0.3M GRPO unmask/retain/remask on frozen LLaDA. GSM8K NFE8 53.60 vs P2′ τ=1 28.76 / calibrated τ=0.25 42.30. Code EgorShibaev/remarl. Distinct from TDLM / ForkGRPO. Mention on `task:continuous-diffusion-lm-pretrain`. Does not replace A2D.
- **Optional full-block MDLM ELBO (not this recycle hop)**: `method:sebo` (`arXiv:2611.17754`, AACL-IJCNLP 2026). Evaluate every denoising block once. LLaDA-8B-Instruct GSM8K 82.26 / MATH-500 38.00 / Sudoku 91.39 vs SPG 72.73; +12.79 avg. GitHub githubhyz/See_Every_Block_Once empty. Does not replace A2D, JustOPD, or ForkGRPO.
- **Primary (this task only)**: **A2D** (`method:a2d`, `paper:a2d` `arXiv:2610.08108`). Status `active`. Listed here as first hop; method `sota_for` stays empty.
- **Not This Task**: `method:diffusion-opsd` / `method:self-opd` remain image/flow post-train; `method:canvasanneal` remains discrete-DLM canvas RL.
- **Related dLLM inference PTQ (not this recycle hop)**: `method:soloq` (`arXiv:2610.07121`) on `task:fp4-hardware-training`. Calibration-free 4-bit / NVFP4 for existing dLLMs. Does not replace A2D.
- **Not this task (continuous diffusion LM pretrain)**: `method:semicat` on `task:continuous-diffusion-lm-pretrain` (`arXiv:2610.13834`). Discrete-dLLM questions stay here.
- **Optional AR→dLLM on-policy distillation (not this recycle hop)**: `method:justopd` (`arXiv:2610.17397`). Dream-7B / Qwen3-14B; L=256 GSM8K 77.03→81.80. No public code. Does not replace A2D or OPD.
- **Gotcha (16× compute protocol)**: `paper:dlm-ar-compute-gap` (`arXiv:2610.17590`). ELBO MDM 17.8× vs DUEL 12.8×; E2D2 b=4 3.0×. Older 16× claims used ELBO/full-sequence. Does not retarget A2D or SemiCat.
- **Optional dLLM fork RL (not this recycle hop)**: `method:forkgrpo` (`arXiv:2610.19408`). GSM8K/MATH-500/HumanEval/MBPP 90.4/46.6/51.8/49.0 vs JustGRPO; ForkGRPO-fast 2.49×. No dedicated repo. Does not replace A2D, JustOPD, or CanvasAnneal.
- **Optional MDM lookahead-edit SFT**: `method:led` (`arXiv:2610.23122`). +11.4 / +7.7 vs MDM SFT on 7B/8B. Does not replace A2D or JustOPD.

