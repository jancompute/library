---
id: method:learned-rotations-grpo
type: method
title: Learned Rotations GRPO
category: training-systems
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: production post-train stack (SGLang / Megatron / LoRA RL / OPD)
  reason: Miles remains the production engine; this is orthogonal coding for low-bandwidth PP-GRPO
  use_instead: method:miles
- when: dense BF16 anchor plus sparse consecutive-step deltas (CoRoll)
  reason: CoRoll stores mixed-version weight deltas; this compresses activations/grads in PP-GRPO
  use_instead: method:coroll
- when: bit-exact delta-compressed weight sync (NeMo-DCR)
  reason: NeMo-DCR is trainer/sampler weight sync; this is pipeline activation/grad coding
  use_instead: method:nemo-dcr
- when: colocated on-policy GPU reclaim (TIDE)
  reason: TIDE reclaims GPUs; this is communication compression
  use_instead: method:tide
- when: FP4 RL train-side vs rollout-side quantization mismatch (TRACE / TRIAGE)
  reason: TRACE/TRIAGE align train–rollout numerics; this is PP payload coding
  use_instead: method:trace
- when: single-turn dense math/code Pass@1 RLVR
  reason: CISPO remains Pass@1; this is a systems compressor on GRPO
  use_instead: method:cispo
assumptions:
- 'Pipeline-parallel GRPO over low-bandwidth links. Qwen2.5-Math-1.5B, 4 stages. No public GitHub as of 2026-12-17 (`code_status: none`). Distinct from Miles / CoRoll / NeMo-DCR / TIDE / TRACE.'
last_reviewed: '2026-12-17'
papers:
- paper:learned-rotations-grpo
recipes:
- recipe:learned-rotations-grpo
claims:
- benchmark: 'Qwen2.5-Math-1.5B MATH-500 avg@8, 4 simulated PP stages, 300 steps'
  metric: avg@8 vs original basis / uncompressed GRPO
  value: '62.4% vs original basis 21.2% vs uncompressed GRPO 63.0% at 11.46× payload; packed 2.81× under emulated 20 Mbit/s'
  baseline: original basis / uncompressed GRPO
  date: '2026-12-17'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.25732
  notes: 'Does not replace Miles. No public code. Hybrid quantization without the learned basis collapses reward variation.'
tags:
- training-systems
- grpo
- compression
- active
---

# Learned Rotations GRPO

## Method Overview
Learn orthogonal coding bases that concentrate PP-GRPO activations and activation-gradients into high-precision coordinates, then refine to keep next-token predictions. Distinct from CoRoll mixed-version storage, NeMo-DCR weight sync, TIDE GPU reclaim, TRACE/TRIAGE numerics.

## When to Use
- Pipeline-parallel GRPO on low-bandwidth links where hybrid quantization kills reward variation.

## When NOT to Use
Production engine remains `method:miles`. Mixed-version deltas remain `method:coroll`. Train–rollout FP4 mismatch remains `method:trace`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:frontier-rl-posttrain-stack`. Does **not** replace Miles.

## Gotchas
- No public code as of 2026-12-17.
- Original (unlearned) basis at 11.46× is not a fair compressor: 21.2% vs 63.0%.
