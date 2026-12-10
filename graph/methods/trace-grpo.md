---
id: method:trace-grpo
type: method
title: TRACE-GRPO
category: rl-algorithm
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'all-zero verifier groups / process supervision (VeriGate)'
  reason: 'VeriGate remains the gated-PRM default; TRACE-GRPO is an in-context draft salvage, not a verifier gate'
  use_instead: method:verigate
- when: 'all-fail GRPO splice salvage (SPLICE)'
  reason: 'SPLICE splices a frozen proposal at a branch point; TRACE-GRPO drafts then acts in-context'
  use_instead: method:splice
- when: 'FP4 RL train-side vs rollout-side quantization mismatch (TRACE / TRIAGE)'
  reason: 'MUST NOT reuse slug trace; that TRACE is NVFP4 train–rollout alignment'
  use_instead: method:trace
assumptions:
- 'GRPO host. Draft-then-act with \(\rho=0.4\). Distinct from VeriGate / SPLICE / GRAFT / PICO / Repair Witnesses / Harness-S. MUST NOT reuse slug `trace`. Code Andyldm/trace-grpo (`code_status: released`).'
last_reviewed: '2026-12-10'
papers:
- paper:trace-grpo
recipes:
- recipe:trace-grpo
claims:
- benchmark: 'FrozenLake Qwen3-0.6B vs GRPO'
  metric: 'mean success (5 seeds) / 1h wall'
  value: '0.706 vs GRPO 0.578 (+12.8 pp); 1h 0.674 vs 0.582'
  baseline: 'GRPO 0.578 / 0.582'
  date: '2026-12-10'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.14890'
  notes: 'Eval is single-pass. All-fail groups ~25% vs 40%.'
- benchmark: 'BFCL v4 / τ²-Bench Qwen3-8B vs GRPO'
  metric: 'accuracy'
  value: 'BFCL 52.5 on all four splits vs 45.0/40.0/45.0/42.5; τ² Retail 50.0 vs 35.0 / Telecom 42.5 vs 30.0 / Airline 30.0 vs 15.0'
  baseline: 'GRPO'
  date: '2026-12-10'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.14890'
  notes: 'Single-seed. Mention on task:outcome-only-long-horizon-agent-rl. Does not replace VeriGate or CANOPY.'
tags:
- grpo
- all-fail
- in-context
- active
---

# TRACE-GRPO

## Method Overview
TRACE-GRPO drafts a short in-context plan, then acts. A fraction of the GRPO group keeps the draft so later rollouts can copy a salvageable prefix when the group would otherwise be all-fail.

## When to Use
- Tool / env GRPO where silent all-fail groups waste the batch and a short draft prefix is a legal action.

## When NOT to Use
Verifier gating remains `method:verigate`. Branch-point splice remains `method:splice`. Joint decoding remains `method:pico`. Cross-model salvage remains `method:graft`. NVFP4 train–rollout alignment remains `method:trace`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:all-zero-verifier-groups` with a mention on `task:outcome-only-long-horizon-agent-rl`. Distinct from VeriGate / SPLICE / GRAFT / PICO / Repair Witnesses / Harness-S. MUST NOT reuse slug `trace`. Does **not** replace VeriGate.

## Gotchas & Failure Modes
- BFCL and \(\tau^2\) numbers are single-seed.
- Eval is single-pass; do not mix with multi-attempt harness rankings.
