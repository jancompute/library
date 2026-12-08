---
id: method:transport-kl
type: method
title: Transport KL
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'FP4 RL train-side vs rollout-side quantization mismatch (TRACE / TRIAGE default)'
  reason: 'TRACE/TRIAGE remain that dual-active first hop; Transport KL is sampler-side HCT, not QAT or direction-aware NVFP4'
  use_instead: method:trace
- when: 'refresh vs reweight for lag vs engine discrepancy (Grace)'
  reason: 'Grace uses leak from top-K logp; Transport KL transports the sampler toward the trainer'
  use_instead: method:grace
- when: 'shared-Gumbel sampler/trainer token substitution (Gumbel Substitution)'
  reason: 'Gumbel Substitution shares public Gumbel; Transport KL is a sampler KL'
  use_instead: method:gumbel-substitution
- when: 'discrepancy-lag correction of sampler/trainer mismatch (DLC)'
  reason: 'DLC splits numerical discrepancy from policy lag via IS; Transport KL is sampler-side transport'
  use_instead: method:dlc
assumptions:
- 'Async or mismatched sampler/trainer RLVR where a sampler-side KL is cheaper than trainer IS clip. Distinct from TRACE / TRIAGE / DLC / RSC / Grace / Gumbel / Sampler Replay. No public GitHub as of 2026-12-08.'
last_reviewed: '2026-12-08'
papers:
- paper:transport-kl
recipes:
- recipe:transport-kl
claims:
- benchmark: 'Qwen3-4B TACO/DeepCoder → LiveCodeBench 279'
  metric: 'HCT vs No KL at cycle 300; HCT-SG peak'
  value: 'HCT 43.37/52.69 vs No KL +2.51/+1.43; HCT-SG 44.53/53.76 at cycle 275'
  baseline: 'No KL at matched cycle'
  date: '2026-12-08'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.08976'
  notes: 'Sampler-side transport KL. Distinct from TRACE / TRIAGE / DLC / RSC / Grace / Gumbel / Sampler Replay. No public code.'
tags:
- train-rollout-mismatch
- kl
- rl-alignment
- active
---

# Transport KL

## Method Overview
Transport KL (HCT) moves the sampler toward the trainer instead of clipping importance weights on the trainer. HCT-SG is the scheduled variant.

## When to Use
- Sampler/trainer mismatch on code RLVR where trainer-side IS clip wastes updates.

## When NOT to Use
FP4 train–rollout QAT remains `method:trace` / `method:triage`. Refresh vs reweight remains `method:grace`. Shared-Gumbel substitution remains `method:gumbel-substitution`. Discrepancy-lag IS remains `method:dlc`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:fp4-rl-train-rollout-alignment`. Mention on `task:agentic-async-rl`. Distinct from TRACE / TRIAGE / DLC / RSC / Grace / Gumbel / Sampler Replay. Does **not** replace TRACE / TRIAGE.

## Gotchas & Failure Modes
- Do not treat sampler KL as a replacement for TRACE QAT or TRIAGE direction-aware NVFP4.
- No public GitHub as of 2026-12-08.
