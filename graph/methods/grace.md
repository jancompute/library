---
id: method:grace
type: method
title: Grace
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'FP4 RL train-side vs rollout-side quantization mismatch (TRACE / TRIAGE default)'
  reason: 'TRACE/TRIAGE remain that dual-active first hop; Grace is refresh-vs-reweight on leak from top-K logp'
  use_instead: method:trace
- when: 'discrepancy-lag correction of sampler/trainer mismatch (DLC)'
  reason: 'DLC splits numerical discrepancy from policy lag via IS; Grace uses leak Λ_C from top-K logp'
  use_instead: method:dlc
- when: 'train the sampler not the trainer / replay hidden states logits routing (Sampler Replay)'
  reason: 'Sampler Replay trains the sampler via replay; Grace refreshes or reweights the trainer'
  use_instead: method:sampler-replay
- when: 'shared-Gumbel sampler/trainer token substitution (Gumbel Substitution)'
  reason: 'Gumbel substitutes tokens; Grace decides refresh vs truncate from leak'
  use_instead: method:gumbel-substitution
- when: 'sequence-level score centering / optional-stopping mean-one running ratio (SeqSC; not Grace leak)'
  reason: 'Grace is refresh vs reweight on leak; SeqSC is sequence-level centering of IS weights'
  use_instead: method:seqsc
assumptions:
- 'C=2, K=32, r=2, κ0=0.01, τ=0.01/0.03. Distinct from TRACE / TRIAGE / DLC / RSC / Sampler Replay / Gumbel / Fair Cast. No public GitHub as of 2026-12-02.'
last_reviewed: '2026-12-02'
papers:
- paper:seqsc
- paper:grace
recipes:
- recipe:grace
claims:
- benchmark: 'nine RLVR settings including NVFP4-Async 0.6B / 1.7B'
  metric: 'accuracy / refreshes / step time'
  value: 'highest in 9/9; 7–9× fewer refreshes; +up to 4.4 pts vs SC+TIS; 94s vs DLC 106s vs on-policy 112s'
  baseline: 'on-policy / SC+TIS / DLC'
  date: '2026-12-02'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.02058'
  notes: 'Stale-64 refreshes 11/100 at 0.6B and 15 at 1.7B. Distinct from TRACE/TRIAGE/DLC. No public code.'
tags:
- rl-alignment
- fp4
- async-rl
- active
---

# Grace

## Method Overview
Grace treats lag and engine discrepancy as two leaks of mass outside a top-K logp set. Center every step. Refresh the sampler when lag leak exceeds a budget. Truncate importance weights when engine discrepancy grows.

## When to Use
- Async or quantized RLVR when you need a cheap rule to choose refresh vs reweight rather than a full QAT stack.

## When NOT to Use
FP4 dual-active first hop remains TRACE / TRIAGE. Discrepancy-lag correction remains `method:dlc`. Sampler-side replay remains `method:sampler-replay`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:fp4-rl-train-rollout-alignment` with a mention on `task:agentic-async-rl`. Distinct from TRACE / TRIAGE / DLC / RSC / Sampler Replay / Gumbel / Fair Cast. Does **not** replace TRACE / TRIAGE.

## Gotchas & Failure Modes
- Hyperparameters C=2, K=32, r=2, κ0=0.01, τ=0.01/0.03 are paper defaults, not a sweep.
- No public train code as of 2026-12-02.
