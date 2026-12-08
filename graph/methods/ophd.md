---
id: method:ophd
type: method
title: OPHD
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'same-tokenizer single-teacher matching distillation (OPD)'
  reason: 'OPD remains the live reverse-KL matching default; OPHD replays teacher GRPO batches off-policy'
  use_instead: method:opd
- when: 'reuse teacher GRPO traces as SFT/DPO instead of regenerating (Rollout Reuse)'
  reason: 'Rollout Reuse is ordered SFT then mixed-success DPO from saved traces, not IS+hindsight token scores'
  use_instead: method:rollout-reuse
- when: 'hindsight-to-foresight distillation when verifier groups are silent (SRD)'
  reason: 'SRD is silent-group salvage; OPHD is off-policy teacher-batch replay'
  use_instead: method:srd
- when: 'prefix-replay OPD (CARE-OPD)'
  reason: 'CARE-OPD is prefix-replay of teacher histories on a live OPD host, not teacher-GRPO IS replay'
  use_instead: method:care-opd
assumptions:
- 'Teacher trained with GRPO; student replays teacher batches with IS and frozen look-ahead scores. Distinct from OPD / Rollout Reuse / SRD / CARE-OPD. No public GitHub as of 2026-12-08.'
last_reviewed: '2026-12-08'
papers:
- paper:ophd
recipes:
- recipe:ophd
claims:
- benchmark: 'Qwen3-8B thinking-mode mixed-domain'
  metric: 'MOPHD (D) vs GRPO / MOPD / OPD'
  value: '38.9% vs GRPO 35.7 / MOPD 36.9 / OPD 35.8; 1.15× vs 1.99–2.01× step time'
  baseline: 'GRPO 35.7 / MOPD 36.9 / OPD 35.8'
  date: '2026-12-08'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.08251'
  notes: 'OPHD (V+D) ATC 29.9→38.4 (+8.5). IF MOPHD 44.6 vs GRPO 40.2. Distinct from OPD / Rollout Reuse / SRD / CARE-OPD. No public code.'
tags:
- distillation
- opd
- off-policy
- active
---

# OPHD

## Method Overview
Off-Policy Hindsight Distillation trains a teacher with GRPO and a student that replays the teacher's batches under importance sampling. A frozen look-ahead teacher scores tokens on student prefixes. Mixed-domain MOPHD shares one teacher pool.

## When to Use
- Distilling a GRPO teacher into a student without regenerating live reverse-KL rollouts each step.

## When NOT to Use
Live reverse-KL matching remains `method:opd`. Saved-trace SFT/DPO remains `method:rollout-reuse`. Silent-group hindsight remains `method:srd`. Prefix-replay OPD remains `method:care-opd`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:student-distillation`. Mentions on `task:math-code-rl-dense` / `task:outcome-only-long-horizon-agent-rl` / `task:agentic-async-rl`. Distinct from OPD / Rollout Reuse / SRD / CARE-OPD. Does **not** replace OPD.

## Gotchas & Failure Modes
- Do not treat OPHD as live reverse-KL OPD. The student never regenerates the teacher trajectory.
- No public GitHub as of 2026-12-08.
