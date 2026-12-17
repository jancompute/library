---
id: method:coroll
type: method
title: CoRoll
category: systems
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'learned orthogonal rotations for low-bandwidth pipeline-parallel GRPO (not mixed-version storage)'
  reason: 'CoRoll stores mixed-version weight deltas; learned rotations compress PP-GRPO activations/grads'
  use_instead: method:learned-rotations-grpo
- when: 'RAM-centric GPU-agnostic train engine (NexTron; not CoRoll / not Miles / not NeMo-DCR)'
  reason: 'CoRoll is mixed-version rollout storage; NexTron keeps persistent train state in host RAM'
  use_instead: method:nextron
- when: 'production post-train stack (SGLang / Megatron / LoRA RL / OPD)'
  reason: 'Miles remains the production engine; CoRoll is mixed-version rollout storage'
  use_instead: method:miles
- when: 'variable environment latency / async stragglers'
  reason: 'SAO remains the async algorithm; CoRoll is rollout-weight storage'
  use_instead: method:sao
- when: 'bit-exact delta-compressed weight sync / refit for disaggregated agentic RL (NeMo-DCR)'
  reason: 'NeMo-DCR is trainer/sampler weight sync; CoRoll is mixed-version reconstruction'
  use_instead: method:nemo-dcr
- when: 'lossless (no-staleness) overlap of GRPO/OPD gradient computation with rollout'
  reason: 'ThunderSyncRL overlaps compute; CoRoll stores policy versions'
  use_instead: method:thundersyncrl
- when: 'colocated on-policy GPU reclaim (TIDE; not Miles / not ThunderSyncRL)'
  reason: 'TIDE reclaims GPU; CoRoll stores mixed versions'
  use_instead: method:tide
- when: 'LoRA sync via compressed gradient + local optimizer replay (HiLo/Spar)'
  reason: 'HiLo is LoRA-factor sync; CoRoll is dense mixed-version deltas'
  use_instead: method:hilo-lora-sync
assumptions:
- 'verl+vLLM. Consecutive policies differ 0.32–0.43% BF16 bytes. No public GitHub (`code_status: none`). Distinct from SAO / TRACE / ThunderSyncRL / NeMo-DCR / HiLo-LoRA-sync / TIDE.'
last_reviewed: '2026-12-17'
papers:
- paper:coroll
- paper:learned-rotations-grpo
recipes:
- recipe:coroll
claims:
- benchmark: '2B–8B mixed-version rollout vs Laminar / PSRL, 8–64 GPUs'
  metric: 'throughput; wall-clock to peak reward; 4-version weight memory'
  value: 'up to 2.90× vs Laminar / 2.53× vs PSRL; 24% less wall-clock to peak vs partial rollout without mid-traj switches; 73.3% weight-mem cut'
  baseline: Laminar / PSRL / partial-rollout no-switch
  date: '2026-12-11'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.16393
  notes: 'Does not replace Miles or SAO. Consecutive 0.32–0.43% BF16 byte change.'
tags:
- systems
- rl
- rollout
- active
---

# CoRoll

## Method Overview
Keep one dense BF16 anchor and sparse byte-level deltas for consecutive policies. Reconstruct mixed versions for rollout without several full copies. Consecutive checkpoints differ 0.32–0.43% of BF16 bytes.

## When to Use
- Async RL post-train on verl+vLLM when mixed-version rollout is memory-bound and consecutive policies barely change.

## When NOT to Use
Production engine remains `method:miles`. Async algorithm remains `method:sao`. Delta sync remains `method:nemo-dcr`. Gradient/rollout overlap remains `method:thundersyncrl`. GPU reclaim remains `method:tide`. LoRA-factor sync remains `method:hilo-lora-sync`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:frontier-rl-posttrain-stack` with a mention on `task:agentic-async-rl`. Distinct from Miles / SAO / TRACE / ThunderSyncRL / NeMo-DCR / HiLo / TIDE. Does **not** replace Miles or SAO.

## Gotchas & Failure Modes
- **code: none** as of 2026-12-11.
- Paper is systems throughput, not a Pass@1 bake-off.
- Mid-traj switches are the claimed 24% wall-clock cut; forbidding them is the Laminar-style wait.
