---
id: method:chalice
type: method
title: CHALICE
category: quantization
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'native FP4 forward/backward hardware training from scratch'
  reason: 'CHALICE is hardware-legal PTQ of codes and scales, not native FP4 training'
  use_instead: method:quartet-ii
- when: 'dual-scale calibration-free W+A PTQ for AR LLMs (not native FP4 training)'
  reason: 'DualQuant is calibration-free dual-scale W+A PTQ; CHALICE searches hardware-legal codes and scales'
  use_instead: method:dualquant
- when: 'activation-residual compensation for W+A PTQ (ResCom; not native FP4 training)'
  reason: 'ResCom is residual compensation; CHALICE is code/scale search'
  use_instead: method:rescom
- when: 'Hessian-aware hierarchical FP4 scale-code search (SoScale; not native FP4 training)'
  reason: 'SoScale is Hessian-aware hierarchical search; CHALICE is a different hardware-legal code/scale recipe'
  use_instead: method:soscale
assumptions:
- 'Hardware-legal MXFP4/NVFP4 PTQ of codes and scales. Not native FP4 training. Distinct from Quartet-II / DualQuant / ResCom / SoScale. No public GitHub as of 2026-12-04.'
last_reviewed: '2026-12-04'
papers:
- paper:chalice
recipes:
- recipe:chalice
claims:
- benchmark: 'Qwen3.5 MXFP4/NVFP4 PTQ blocks; WikiText-2 RTN ablation'
  metric: 'Avg lead count / WikiText-2 PPL / calibration layer loss'
  value: 'leads Avg in 4/10 blocks including both Qwen3.5-9B; Wiki2 9.283->8.805; layer loss 3.82->3.13'
  baseline: 'RTN / block-decoupled codes and scales'
  date: '2026-12-04'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.04850'
  notes: 'Leads AIME25 in 3/10 blocks. Attention 1.71-2.60x / routed 4.69-11.92x vs block-decoupled. Distinct from Quartet-II / DualQuant / ResCom / SoScale. No public code.'
tags:
- fp4
- ptq
- mxfp4
- nvfp4
- active
---

# CHALICE

## Method Overview
CHALICE is hardware-legal code and scale optimization for MXFP4/NVFP4 post-training quantization. It jointly searches legal codebook entries and per-block scales instead of rounding independently, then applies the closed-form scale given those codes.

## When to Use
- MXFP4/NVFP4 PTQ of an existing checkpoint when native FP4 training is not the job.

## When NOT to Use
Native FP4 training remains `method:quartet-ii`. Calibration-free dual-scale W+A remains `method:dualquant`. Residual compensation remains `method:rescom`. Hessian-aware hierarchical search remains `method:soscale`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:fp4-hardware-training`. Distinct from Quartet-II / DualQuant / ResCom / SoScale. Does **not** replace Quartet-II.

## Gotchas & Failure Modes
- This is PTQ, not native FP4 training. Do not retarget Quartet-II.
- No public GitHub as of 2026-12-04.
