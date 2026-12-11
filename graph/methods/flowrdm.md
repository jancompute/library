---
id: method:flowrdm
type: method
title: FlowRDM
category: diffusion-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'on-policy self-distillation with bounded intermediate clean-output targets (images)'
  reason: 'DiffusionOPSD remains that hop; FlowRDM is representation matching, not OPSD targets'
  use_instead: method:diffusion-opsd
- when: 'teacher-free flow matching multi-objective alignment'
  reason: 'Self-OPD remains teacher-free flow alignment'
  use_instead: method:self-opd
- when: 'aggregation-first reward tilting for diffusion RL (~12× fewer GPU-hrs vs DiffusionNFT / Flow-GRPO-Fast)'
  reason: 'DiffusionART is the linear-kernel special case; FlowRDM matches in learned features'
  use_instead: method:diffusionart
- when: 'online few-step diffusion RL via positive/negative distribution matching (DiffusionPOND)'
  reason: 'DiffusionPOND is few-step pos/neg matching; FlowRDM is representation MMD'
  use_instead: method:diffusionpond
- when: 'flow-model RL via proximal velocity matching (~100 updates vs Flow-GRPO ~4k)'
  reason: 'MEND is proximal velocity matching'
  use_instead: method:mend
assumptions:
- 'Black-box rewards. Groups share a prompt or a visited state. Code vita-epfl/FlowRDM (`code_status: released`). Distinct from DiffusionOPSD / Self-OPD / DiffusionART / MEND / DiffusionPOND.'
last_reviewed: '2026-12-11'
papers:
- paper:flowrdm
recipes:
- recipe:flowrdm
claims:
- benchmark: 'SD3.5-Medium / FLUX.1-dev multi-reward total reward vs DiffusionART / DiffusionNFT'
  metric: 'sum of four normalized scores'
  value: 'SD3.5-M 2.014→3.215 (+59.7%) vs DiffusionART 3.100 / DiffusionNFT 3.121 peak; FLUX 3.198 vs DiffusionART 3.106 / DiffusionNFT 2.995'
  baseline: 'base / DiffusionART / DiffusionNFT'
  date: '2026-12-11'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.16508
  notes: 'Does not replace DiffusionOPSD or Self-OPD. SD3.5-M 500 updates / 128 GPU-h.'
- benchmark: 'Wan2.2-TI2V-5B VideoReward at ~200 GPU-h; Cosmos3 Physics-IQ Verified'
  metric: 'VideoReward; Physics-IQ Verified'
  value: 'Wan2.2 0.52 vs DiffusionART 0.22; Cosmos3-Super / Nano 67.8 / 63.7 vs 65.5 / 61.8'
  baseline: DiffusionART / public Cosmos3
  date: '2026-12-11'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.16508
  notes: 'Driving 1.89→2.75 km; humanoid 33% fewer env steps vs FPO++ / Gaussian PPO.'
tags:
- diffusion
- flow
- post-training
- active
---

# FlowRDM

## Method Overview
Match a group's samples to their reward-weighted distribution in a fixed representation. The matching direction replaces DiffusionART's latent group direction. Linear kernel on latents recovers DiffusionART.

## When to Use
- Flow / diffusion post-train with a black-box reward when you can group by prompt (or by visited state in control) and want sample-to-sample matching rather than a single mean direction.

## When NOT to Use
Image OPSD targets → `method:diffusion-opsd`. Teacher-free flow multi-objective → `method:self-opd`. Linear-kernel aggregation-first → `method:diffusionart`. Few-step pos/neg matching → `method:diffusionpond`. Proximal velocity matching → `method:mend`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:posttrain-diffusion`. Distinct from DiffusionOPSD / Self-OPD / DiffusionART / MEND / DiffusionPOND. Does **not** replace DiffusionOPSD or Self-OPD.

## Gotchas & Failure Modes
- **code: released** vita-epfl/FlowRDM as of 2026-12-11.
- Cosmos3 67.8 / 63.7 uses consensus sample selection; in-loop Nano/Super means are 60.84 / 63.64.
- Adjoint pass 1.5× per update without a score gain in the 50-update ablation; the paper uses regression.
