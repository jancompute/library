---
id: task:posttrain-diffusion
type: task
title: "Diffusion Post-Training and Reward Alignment"
domain: "diffusion"
summary: "Aligning text-to-image diffusion and flow models with human preferences and task-specific reward functions using on-policy trajectory guidance."
current_sota:
  - method: method:diffusion-opsd
    as_of: "2026-08-27"
    benchmark: "SD 3.5-M / Z-Image-Turbo (10 Evaluators)"
    metric: "held-out reward score & GPU-hours"
    value: "Best in 19/20 reward-matched settings; 40-63% GPU-hr reduction"
    notes: "DiffusionOPSD (2608.24646) converts image-level rewards into bounded intermediate clean-output targets."
  - method: method:self-opd
    as_of: "2026-08-28"
    benchmark: "Flow Matching Visual Alignment (Single & Mixed Reward Benchmarks)"
    metric: "reward score and multi-objective Pareto front"
    value: "Outperforms Flow-GRPO, Flow-OPD, and DiffusionNFT without external task-specific teachers"
    notes: "Self-OPD (2608.26872) provides teacher-free per-step pull-push distillation for flow matching multi-objective alignment."
methods:
  - method:flowrdm
  - method:care-opd-flow
  - method:harmony
  - method:diffusionpond
  - method:varl
  - method:prefixopd
  - method:serf
  - method:itdm
  - method:edmd
  - method:physopsd
  - method:fewsteprl
  - method:shadow-posterior-matching
  - method:sifr
  - method:idm
  - method:doobpo
  - method:dfr
  - method:schedule-free-diffusion
  - method:scope-t2i
  - method:rpo
  - method:forkgrpo
  - method:representation-guidance
  - method:semicat
  - method:diffusionart
  - method:mend
  - method:diffusion-opsd
  - method:self-opd
  - method:canvasanneal
  - method:rewardverse
  - method:a2d
redirects:
  - when: "flow post-train as representation distribution matching (FlowRDM; not DiffusionOPSD default / not DiffusionART)"
    to: "method:flowrdm"
  - when: "calibrated reward-extrapolation multi-teacher OPD of flow-matching (CARE-OPD-flow; not prefix-replay CARE-OPD / not DiffusionOPSD default)"
    to: "method:care-opd-flow"
  - when: "weight-free dominance-volume multi-reward on a DiffusionNFT host (Harmony; not DiffusionOPSD default)"
    to: "method:harmony"
  - when: "online few-step diffusion RL via positive/negative distribution matching (DiffusionPOND; not FewStepRL host port / not DiffusionOPSD default)"
    to: "method:diffusionpond"
  - when: "on-policy endpoint-distillation of remaining velocity from frozen full rollouts (VaRL; not DiffusionOPSD default / not SERF)"
    to: "method:varl"
  - when: "prefix-sparse diffusion OPD / step-1 prefix editing rollouts (PrefixOPD; not DiffusionOPSD default / not Self-OPD)"
    to: "method:prefixopd"
  - when: "simple endpoint reward finetuning / re-noise endpoints then regress velocity (SERF; not DiffusionOPSD default)"
    to: "method:serf"
  - when: "instantaneous trajectory distribution matching for diffusion RL (iTDM; not DiffusionOPSD default)"
    to: "method:itdm"
  - when: "endpoint-only fake-score DMD for few-step distill (eDMD; not DiffusionOPSD default)"
    to: "method:edmd"
  - when: "code-as-privilege video OPSD (PhysOPSD; not DiffusionOPSD default)"
    to: "method:physopsd"
  - when: "few-step average-velocity diffusion RL (FewStepRL; not DiffusionOPSD default)"
    to: "method:fewsteprl"
  - when: "few-step shadow-posterior RL (Shadow Posterior Matching; not DiffusionOPSD default / not FewStepRL)"
    to: "method:shadow-posterior-matching"
  - when: "RL post-training in diffusion transformers is activation steering"
    to: "paper:diffusion-rl-is-steering"
  - when: "intrinsic distribution matching / EMA moment constraint on DMD (IDM)"
    to: "method:idm"
  - when: "likelihood-free RL fine-tune of diffusion/flow policies (DoobPO)"
    to: "method:doobpo"
  - when: "distributional regularization for diffusion/flow reward FT (DFR)"
    to: "method:dfr"
  - when: "Schedule-Free / LR decay vs EMA (not reward alignment)"
    to: "method:schedule-free-diffusion"
  - when: "semantic-span-bounded GRPO prompt rewriting for T2I (SCOPE)"
    to: "method:scope-t2i"
  - when: "online diffusion RL via attention routing (RPO; not score-function noise)"
    to: "method:rpo"
  - when: "aggregation-first reward tilting for diffusion RL (~12× fewer GPU-hrs vs DiffusionNFT / Flow-GRPO-Fast)"
    to: "method:diffusionart"
  - when: "recycle an AR post-training weight delta onto a converted dLLM (not image/flow alignment)"
    to: "task:diffusion-lm-ar-delta-recycle"
  - when: "flow-model RL via proximal velocity matching (~100 updates vs Flow-GRPO ~4k)"
    to: "method:mend"
  - when: "lossless multi-token / diffusion-augmented AR serving, not image-policy alignment"
    to: "task:diffusion-augmented-ar"
  - when: "training a stable video reward model / rubric-guided RM PO"
    to: "method:rewardverse"
  - when: "pixel-space DiT / flow-matching image pretrain (Representation Guidance)"
    to: "task:pixel-diffusion-pretrain"
  - when: "continuous diffusion language model pretrain (not image/flow alignment)"
    to: "task:continuous-diffusion-lm-pretrain"
  - when: "dLLM RL that forks from high-entropy intermediate states (ForkGRPO)"
    to: "method:forkgrpo"
  - when: "signed advantages + Lagrange velocity-drift budget for flow RL (SIFR)"
    to: "method:sifr"
last_reviewed: '2026-12-11'
tags:
  - diffusion
  - post-training
  - alignment
  - generative-models
---

# Diffusion Post-Training and Reward Alignment

## Problem Definition
Aligning generative diffusion and flow models with downstream reward functions (aesthetic quality, text-image alignment, human preference ratings). Endpoint rewards create a structural mismatch because feedback is only observed on decoded final images, while the model operates across multi-step denoising trajectories.

## SOTA Recommendation (as of 2026-09-14)
- **Optional representation distribution matching (not this first hop)**: `method:flowrdm` (`arXiv:2612.16508`). SD3.5-M total reward 2.014→3.215 vs DiffusionART 3.100 / DiffusionNFT 3.121; FLUX.1-dev 3.198 vs 3.106 / 2.995. Code vita-epfl/FlowRDM. Distinct from DiffusionOPSD / Self-OPD / DiffusionART / MEND / DiffusionPOND. Does not replace DiffusionOPSD or Self-OPD.
- **Optional calibrated reward-extrapolation flow OPD (not this first hop; not prefix-replay CARE-OPD)**: `method:care-opd-flow` (`arXiv:2612.16783`). SD3.5-M LoRA r=32 dense Pick / OCR / GenEval 23.70 / 95.09 / 97.00 in 4.1h vs teachers 23.70 / 93.77 / 95.08. MUST NOT reuse slug `care-opd`. GitHub tankuccino/CARE-OPD 404. Distinct from CARE-OPD prefix-replay / LMOPD / Open-MOPD / DiffusionOPSD / PrefixOPD / Harmony. Does not replace DiffusionOPSD or Open-MOPD.
- **Related weight-free multi-reward (not this first hop)**: `method:harmony` (`arXiv:2612.11922`) on `task:multi-reward-rlvr`. SD3.5-M DiffusionNFT PickScore 23.83 / ImageReward 1.41 vs CorrGRPO-norm 22.64 / 1.19. Code announced ma-xu/Harmony. Distinct from DiffusionOPSD / Self-OPD / DiffusionPOND. Does not replace DiffusionOPSD or Self-OPD.
- **Optional online few-step positive/negative matching (not this first hop)**: `method:diffusionpond` (`arXiv:2612.03900`). Online distribution matching of positive vs negative few-step rollouts; no teacher, reward-gradient, or likelihood. SD3.5-M-Turbo NFE=4 leads 6/7; Wan2.1 1.3B VBench 84.25; 14B Gemini-judged +20.1% vs 4-step init / +10.9% vs 50-step base. Code Tencent-TEXCH/DiffusionPOND. Distinct from FewStepRL / DiffusionOPSD / Self-OPD / SERF / VaRL / PrefixOPD / SPM. Does not replace DiffusionOPSD or Self-OPD.
- **Optional on-policy endpoint-distillation of remaining velocity (not this first hop)**: `method:varl` (`arXiv:2611.40610`). Frozen full rollouts teach remaining trajectory; policy update through one local denoising step. FLUX.1-dev 0.4229 HPSv2.1 and 78.58 GenEval. Distinct from DiffusionOPSD / Self-OPD / SERF / iTDM / PrefixOPD. No public code. Does not replace DiffusionOPSD or Self-OPD.
- **Optional prefix-sparse diffusion OPD (not this first hop)**: `method:prefixopd` (`arXiv:2611.39838`). Low-noise generation queries plus step-1 prefix editing; skips 81.8% of editing forwards. −44.5% active train time; T2I +3.7%; eight-route editing +9.3%; diagnostic +15.5%; equal-compute up to +17.4%. Project worldbench.github.io/Rethinking-OPD-DM/. Distinct from DiffusionOPSD / Self-OPD. No GitHub. Does not replace DiffusionOPSD or Self-OPD.
- **Optional simple endpoint reward finetuning (not this first hop)**: `method:serf` (`arXiv:2611.36026`). Re-noise endpoints then regress velocity toward reference plus reward gradient. No BTT. ~3 GPU hours; ~13× faster than Adjoint Matching. GenEval 67.37% after HPSv2.1 vs base 63.34%. Code francescoshox/simple-endpoint-reward-finetuning. Distinct from DiffusionOPSD / Self-OPD / MEND / iTDM / eDMD. Does not replace DiffusionOPSD or Self-OPD.
- **Optional instantaneous TDM diffusion RL (not this first hop)**: `method:itdm` (`arXiv:2611.30986`). Auxiliary denoiser restores baseline invariance under CFG / off-policy. GenEval2 ~3× faster, scales to 0.87; FLUX.3 5.6B. Code Luo-Yihong/iTDM. HF Daily leftover. Distinct from MEND / DiffusionART. Does not replace DiffusionOPSD or Self-OPD.
- **Optional endpoint-only few-step DMD (not this first hop)**: `method:edmd` (`arXiv:2611.17194`). Fake score trained only on student finals; no real images. SD3-M peak HPSv3++ 11.171 vs D-DMD 10.841; FLUX.2-klein-4B 12.699 vs DMD2 11.337. Code Westlake-AGI-Lab/eDMD. Does not replace DiffusionOPSD, Self-OPD, or IDM.
- **Optional code-as-privilege video OPSD (not this T2I default)**: `method:physopsd` (`arXiv:2611.12411`). Executable physics code as privileged teacher context. UniVideo 13B / OmniWeaving 8.3B VideoPhy-2 $+4.2$ / $+4.1$ at 3K samples vs SFT 80K / RL 21K. Code aigc3d/PhysOPSD. Mention on `task:privileged-teacher-opsd`. Does not replace DiffusionOPSD, Self-OPD, or VISTA.
- **Optional few-step average-velocity RL (not this first hop)**: `method:fewsteprl` (`arXiv:2611.08240`). Ports FlowGRPO / AWM / DiffusionNFT / DiffusionOPSD / ReFL onto average-velocity few-step models. HF leftover below watermark. No public code. Does not replace DiffusionOPSD or Self-OPD.
- **Optional few-step shadow-posterior RL (not this first hop)**: `method:shadow-posterior-matching` (`arXiv:2611.25998`). 4-step SD3.5-M GenEval 0.94 / OCR 0.96 / PickScore 23.84 vs 0.86 / 0.95 / 23.36. Code shadow-posterior/code. Distinct from FewStepRL / eDMD / `method:bpo`. Does not replace DiffusionOPSD or Self-OPD.
- **Gotcha (diffusion RL is activation steering)**: `paper:diffusion-rl-is-steering` (`arXiv:2611.26627`). Constant steering vectors (0.29M vs 18.8M LoRA) recover 90.0–96.3% of six image RL reward gains. Does not retarget DiffusionOPSD or Self-OPD.
- **Optional signed flow RL (not this first hop)**: `method:sifr` (`arXiv:2611.09175`). Signed advantages plus Lagrange velocity-drift budget. SD3.5-M / FLUX.2 Klein / Cosmos 3 Super T2I 64B; 12 backbone–reward pairs. No public code. Does not replace DiffusionOPSD or Self-OPD.
- **Primary Method (Reward/Self-Distill with Behavior Policy)**: **DiffusionOPSD** (`method:diffusion-opsd`, `paper:diffusion-opsd` `arXiv:2608.24646`) for on-policy self-distillation with bounded intermediate clean-output targets.
- **Teacher-Free Flow Matching / Multi-Objective Alignment**: **Self-OPD** (`method:self-opd`, `paper:self-opd` `arXiv:2608.26872`) for stochastic SDE branching vs deterministic self-reference and reward-level multi-objective fusion without task-specific teachers.
- **Niche discrete-diffusion-LM curriculum RL (not this first hop)**: `method:canvasanneal` (`arXiv:2609.13060`) anneals a teacher-trace canvas on LLaDA-8B. MATH500 +6.0 / +2.0 / +0.4 vs diffu-GRPO. Does not replace DiffusionOPSD, Self-OPD, or Uno.
- **Active aggregation-first diffusion RL (not this first hop)**: `method:diffusionart` (`arXiv:2610.12572`) ~12× fewer GPU-hrs vs DiffusionNFT / Flow-GRPO-Fast on HunyuanVideo-13B. Code vanzll/DiffusionART. Beside MEND / Flow-GRPO / DiffusionNFT. Does not replace DiffusionOPSD or Self-OPD.
- **Active video-RM / RGPO plug-in (not generator alignment)**: `method:rewardverse` (`arXiv:2609.22947`) dynamic rubric + two-stage RGPO for video reward models. EvalVerse Joint mean PLCC 0.554 / SRCC 0.446. Does not replace DiffusionOPSD or Self-OPD. Does not retarget OraRL.
- **Not This Task (AR-delta recycle onto a converted dLLM)**: `method:a2d` on `task:diffusion-lm-ar-delta-recycle` (`arXiv:2610.08108`). Does not replace DiffusionOPSD / Self-OPD / CanvasAnneal.
- **Not This Task**: lossless AR multi-token serving is `method:uno` on `task:diffusion-augmented-ar`. Does not replace this image/flow post-train default.
- **Not this task (pixel-space DiT pretrain)**: `method:representation-guidance` on `task:pixel-diffusion-pretrain` (`arXiv:2610.12978`). Does not replace DiffusionOPSD / Self-OPD.
- **Not this task (continuous diffusion LM)**: `method:semicat` on `task:continuous-diffusion-lm-pretrain` (`arXiv:2610.13834`). Does not replace DiffusionOPSD / Self-OPD.

- **Optional T2I span-pooled GRPO**: `method:scope-t2i` (`arXiv:2610.22264`). +9.48% GeneVal / +7.62% T2I-CompBench vs GRPO. Code MAC-AutoML/SCOPE. Distinct from `method:scope-opsd`. Does not replace DiffusionOPSD / Self-OPD.
- **Optional attention-routing diffusion RL**: `method:rpo` (`arXiv:2610.22282`). Nearly 4x vs Flow-GRPO-style. Distinct from skipped 2610.17767. Does not replace DiffusionART / MEND.
- **Optional distributional reward FT regularizer**: `method:dfr` (`arXiv:2610.24897`). MMD / Frechet / DreamSim vs reverse-KL velocity penalty. SD3.5-M +29% diversity, 36-41x vs Flow-GRPO. Does not replace DiffusionOPSD, Self-OPD, or MEND.
