---
id: method:proximal-actor-critic
type: method
title: PAC
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'token-level advantages from 1 sample/prompt (BPCO)'
  reason: 'BPCO remains the token-level critic first hop; PAC is a BCE+proximal critic on tool-use SearchGym'
  use_instead: method:bpco
- when: 'Actor-then-Critic IS-aligned critic after axiomatic token credit (PACT)'
  reason: 'PACT is Actor-then-Critic IS; MUST NOT reuse slug pact. PAC is BCE critic plus proximal value smoothing'
  use_instead: method:pact
- when: 'cumulative log-odds value parameterization (TPPO)'
  reason: 'TPPO parameterizes value as cumulative log-odds; PAC uses BCE plus proximal smoothing'
  use_instead: method:tppo
- when: 'Stabilized Selective Scalable Actor-Critic for long-CoT (S3AC)'
  reason: 'S3AC is a long-CoT critic plus DAPS; PAC is SearchGym tool-use actor-critic'
  use_instead: method:s3ac
assumptions:
- 'Single-rollout actor-critic with a BCE critic and proximal value smoothing. MUST NOT reuse slug pact. Distinct from BPCO / PACT / TPPO / S3AC. No public GitHub as of 2026-12-08.'
last_reviewed: '2026-12-08'
papers:
- paper:proximal-actor-critic
recipes:
- recipe:proximal-actor-critic
claims:
- benchmark: 'Qwen3-8B SearchGym 8×H100'
  metric: 'sample / wall vs GRPO at ≥90% ID; peak ID / OOD'
  value: '3.7× sample / 2.4× wall; peak ID 97.2 vs 93.9; OOD 43.9 vs 36.5'
  baseline: 'GRPO peak ID 93.9 / OOD 36.5; 2672 tokens / 7.1 tool calls'
  date: '2026-12-08'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.10857'
  notes: '3.1× fewer tokens (853 vs 2672); 26% fewer tool calls (5.3 vs 7.1). MUST NOT reuse slug pact. Distinct from BPCO / PACT / TPPO / S3AC. No public code.'
tags:
- actor-critic
- rl-alignment
- active
---

# PAC

## Method Overview
Proximal Actor-Critic trains a binary-cross-entropy critic with proximal value smoothing. Slug is `proximal-actor-critic` because `method:pact` is Actor-then-Critic.

## When to Use
- Single-rollout tool-use RL where a bounded BCE critic is cheaper than group GRPO.

## When NOT to Use
Token-level 1-sample critic default remains `method:bpco`. Actor-then-Critic IS remains `method:pact`. Cumulative log-odds remains `method:tppo`. Long-CoT critic remains `method:s3ac`. Async stragglers remain `method:sao`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:token-level-critic-rl`. Mentions on `task:agentic-async-rl` / `task:outcome-only-long-horizon-agent-rl`. MUST NOT reuse slug `pact`. Distinct from BPCO / PACT / TPPO / S3AC. Does **not** replace BPCO.

## Gotchas & Failure Modes
- Do not confuse PAC with `method:pact`. The slug is `proximal-actor-critic`.
- No public GitHub as of 2026-12-08.
