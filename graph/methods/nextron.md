---
id: method:nextron
type: method
title: NexTron
category: systems
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'production post-train stack (SGLang / Megatron / LoRA RL / OPD)'
  reason: 'Miles remains the production engine; NexTron is a RAM-centric GPU-agnostic training engine'
  use_instead: method:miles
- when: 'dense BF16 anchor plus sparse consecutive-step deltas (CoRoll)'
  reason: 'CoRoll is mixed-version rollout storage; NexTron keeps persistent train state in host RAM'
  use_instead: method:coroll
- when: 'bit-exact delta-compressed weight sync / refit for disaggregated agentic RL (NeMo-DCR)'
  reason: 'NeMo-DCR is trainer/sampler weight sync; NexTron is the train engine'
  use_instead: method:nemo-dcr
- when: 'colocated on-policy GPU reclaim (TIDE)'
  reason: 'TIDE reclaims colocated rollout GPUs; NexTron is RAM-centric state placement'
  use_instead: method:tide
assumptions:
- 'Persistent optimizer/KV/activation state in host RAM; HBM is a working set. Physion-Labs/nextron-python is the cloud SDK, not the engine (`code_status: announced`). Distinct from Miles / CoRoll / NeMo-DCR / TIDE.'
last_reviewed: '2026-12-15'
papers:
- paper:nextron
recipes:
- recipe:nextron
claims:
- benchmark: 'Qwen3.8-27B GRPO, 16 GPUs vs veRL / Miles; BF16 MFU'
  metric: 'GRPO iteration vs veRL FSDP2 / veRL Megatron / Miles; BF16 MFU; per-GPU vs Megatron Bridge'
  value: '1.30× veRL FSDP2 / 2.19× veRL Megatron / 3.26× Miles; up to 54.9% MFU BF16; 1.13–6.6× Megatron Bridge per-GPU'
  baseline: 'veRL FSDP2 / veRL Megatron / Miles / Megatron Bridge'
  date: '2026-12-15'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.20313
  notes: 'Does not replace Miles. 2.8T Kimi-K3.1-Pro 1M ctx is a pretrain report, not a Miles bake-off. SDK Physion-Labs/nextron-python is a cloud client (`code_status: announced`).'
tags:
- systems
- rl
- pretrain
- active
---

# NexTron

## Method Overview
RAM-centric GPU-agnostic training engine. Persistent optimizer, KV, and activation state live in host RAM; HBM holds a working set. The same engine covers dense/MoE pretrain and GRPO post-train without pinning the stack to one GPU vendor's fused kernels.

## When to Use
- Multi-GPU pretrain or GRPO where HBM working-set size, not algorithm, is the bottleneck.

## When NOT to Use
Production post-train engine remains `method:miles`. Mixed-version rollout storage remains `method:coroll`. Delta weight sync remains `method:nemo-dcr`. GPU reclaim remains `method:tide`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:frontier-rl-posttrain-stack`. Distinct from Miles / CoRoll / NeMo-DCR / TIDE. Does **not** replace Miles.

## Gotchas & Failure Modes
- **code: announced** Physion-Labs/nextron-python is the cloud SDK, not the train engine, as of 2026-12-15.
- 54.9% BF16 MFU and 2.8T Kimi-K3.1-Pro are vendor-run numbers, not a Miles Pass@1 bake-off.
- Paper 3.26× vs Miles is GRPO iteration on Qwen3.8-27B / 16 GPUs, not quality.
