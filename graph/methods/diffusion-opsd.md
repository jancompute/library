---
id: method:diffusion-opsd
type: method
title: "DiffusionOPSD (On-Policy Self-Distillation for Diffusion Models)"
category: "diffusion-alignment"
status: sota
sota_for:
  - task:posttrain-diffusion
supersedes: []
do_not_use_for:
  - when: 'on-policy endpoint-distillation of remaining velocity (VaRL; not DiffusionOPSD default)'
    reason: 'DiffusionOPSD remains on-policy self-distill; VaRL distills remaining trajectory from frozen full rollouts'
    use_instead: method:varl
  - when: 'instantaneous trajectory distribution matching for diffusion RL (iTDM; not DiffusionOPSD default)'
    reason: 'DiffusionOPSD remains on-policy self-distill; iTDM is instantaneous TDM that restores baseline invariance under CFG / off-policy rollouts'
    use_instead: method:itdm
  - when: 'endpoint-only fake-score DMD for few-step distill (eDMD; not DiffusionOPSD default)'
    reason: 'DiffusionOPSD remains reward OPSD; eDMD trains a fake score only on student finals'
    use_instead: method:edmd
  - when: 'code-as-privilege video OPSD (PhysOPSD; not DiffusionOPSD default)'
    reason: 'DiffusionOPSD remains T2I reward OPSD; PhysOPSD is video with compiled physics as privilege'
    use_instead: method:physopsd
  - when: 'few-step average-velocity diffusion RL (FewStepRL; not DiffusionOPSD default)'
    reason: 'DiffusionOPSD remains on-policy self-distill; FewStepRL ports hosts onto average-velocity few-step models'
    use_instead: method:fewsteprl
  - when: 'few-step shadow-posterior RL (Shadow Posterior Matching; not DiffusionOPSD default)'
    reason: 'DiffusionOPSD remains on-policy self-distill; SPM is few-step black-box RL'
    use_instead: method:shadow-posterior-matching
  - when: 'RL post-training in diffusion transformers is activation steering'
    reason: 'Gotcha: most measured diffusion-RL gain is a constant activation shift; does not retarget DiffusionOPSD'
    use_instead: paper:diffusion-rl-is-steering
  - when: 'intrinsic distribution matching / EMA moment constraint on DMD (IDM)'
    reason: 'DiffusionOPSD remains reward OPSD; IDM is few-step DMD plus EMA moments'
    use_instead: method:idm
  - when: "likelihood-free RL fine-tune of diffusion/flow policies (DoobPO)"
    reason: "DiffusionOPSD remains on-policy self-distill; DoobPO uses a Doob h-transform because action likelihoods are intractable"
    use_instead: "method:doobpo"
  - when: "distributional regularization for diffusion/flow reward FT (DFR)"
    reason: "DiffusionOPSD remains on-policy self-distill; DFR adds distributional rewards to reverse-KL FT"
    use_instead: "method:dfr"
  - when: "flow-model RL via proximal velocity matching (~100 updates vs Flow-GRPO ~4k)"
    reason: "DiffusionOPSD remains image-policy OPSD; MEND is flow RL by proximal velocity matching"
    use_instead: "method:mend"
  - when: "signed advantages + Lagrange velocity-drift budget for flow RL (SIFR)"
    reason: "DiffusionOPSD remains image-policy OPSD; SIFR is signed-advantage flow RL"
    use_instead: "method:sifr"
papers:
  - paper:varl
  - paper:itdm
  - paper:diffusion-rl-is-steering
  - paper:physopsd
  - paper:fewsteprl
  - paper:sifr
  - paper:mend
  - paper:diffusion-opsd
recipes:
  - recipe:diffusion-opsd
claims:
  - benchmark: "SD 3.5-M & Z-Image-Turbo (10 Evaluators: ImageReward, HPSv3, DeQA, etc.)"
    metric: "held-out reward score & GPU-hours"
    value: "Best in 19/20 reward-matched settings; up to +44.0% over strongest baseline; 40-63% GPU-hr reduction vs DiffusionNFT"
    baseline: "DiffusionNFT / ReFL / FlowGRPO"
    date: "2026-08-27"
    verified: true
    notes: "Translates image-level reward gradients into bounded positive/negative clean-output targets for intermediate denoising queries."
last_reviewed: '2026-12-02'
tags:
  - diffusion
  - post-training
  - distillation
  - alignment
  - diffusion-opsd
  - sota
---

# DiffusionOPSD (On-Policy Self-Distillation for Diffusion Models)

## Method Overview
DiffusionOPSD adapts on-policy distillation principles to diffusion model alignment:
1. **Behavior Rollout & Anchor Collection**: A frozen behavior policy generates on-policy trajectories and provides query states and clean-output anchors.
2. **Bounded Target Construction**: Converts endpoint reward gradients into bounded positive and negative clean-output targets around the anchor predictions.
3. **Finite Target Fitting**: The trainable model updates against the constructed clean-output targets under a finite optimization budget.
4. **Behavior EMA Refresh**: Updates the behavior policy via exponential moving average (EMA) to continually supply refreshed on-policy rollouts.

## When to Use
- When post-training text-to-image diffusion or rectified flow models to maximize aesthetic, human preference, or task-specific reward functions.
- When RL-style policy gradient methods (such as DiffusionNFT or FlowGRPO) suffer from training instability, slow convergence, or high GPU compute cost.

## Relation to Existing SOTA
- Extends the on-policy distillation concept from language models (`method:opd`) to generative diffusion models without affecting language distillation defaults.
