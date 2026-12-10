---
id: method:va-spo
type: method
title: VA-SPO
category: rl-algorithm
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'MoE/VL RLVR loss (SAPO)'
  reason: 'SAPO remains the MoE/VL default; VA-SPO is a GSPO-host clip plug-in'
  use_instead: method:sapo
- when: 'adaptive GRPO/GSPO clip width from rollout advantage (GAPO)'
  reason: 'GAPO adapts clip from advantage magnitude; VA-SPO uses reward-group \(\sigma_r\)'
  use_instead: method:gapo
- when: 'single-turn dense math/code Pass@1 RLVR (CISPO)'
  reason: 'CISPO remains Pass@1; VA-SPO is a sequence clip on GSPO, not the dense default'
  use_instead: method:cispo
assumptions:
- 'GSPO host. Asymmetric sequence clip from group reward std. Distinct from GAPO and skipped VASPO 2610.20516. Code shufangxun/vaspo (`code_status: released`).'
last_reviewed: '2026-12-10'
papers:
- paper:va-spo
recipes:
- recipe:va-spo
claims:
- benchmark: 'Qwen3-VL-2B / 8B multimodal avg vs DAPO / GSPO'
  metric: 'average score'
  value: '2B 39.26 vs DAPO 38.28 / GSPO 38.22; 8B 49.56 vs DAPO 47.81 / GSPO 47.75'
  baseline: 'DAPO / GSPO'
  date: '2026-12-10'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.14253'
  notes: 'Table 1. Prose 39.42 is not the table. Mention on task:mllm-rl-prompt-curriculum. Does not replace SAPO.'
- benchmark: 'Qwen3-1.7B / 8B text vs DAPO / GSPO'
  metric: 'average'
  value: '1.7B 45.5 vs DAPO 44.6 / GSPO 44.4; 8B 60.7 vs DAPO 59.5 / GSPO 59.7'
  baseline: 'DAPO / GSPO'
  date: '2026-12-10'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.14253'
  notes: 'Table 4. Clip rates 30.51% / 34.99%. Mention on task:math-code-rl-dense. Does not replace CISPO.'
tags:
- rlvr
- gspo
- clip
- active
---

# VA-SPO

## Method Overview
VA-SPO keeps GSPO's sequence-level importance ratio and sets an asymmetric clip from the group's reward standard deviation so high-variance groups are not fully clipped.

## When to Use
- GSPO/VeRL MoE or VL runs where sequence clip rates sit around 30%+ and hard groups contribute almost no gradient.

## When NOT to Use
MoE/VL default remains `method:sapo`. Advantage-width clip remains `method:gapo`. Dense Pass@1 remains `method:cispo`. Do not confuse with skipped VASPO `arXiv:2610.20516`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:math-code-rl-moe` with mentions on `task:mllm-rl-prompt-curriculum` / `task:math-code-rl-dense`. Distinct from SAPO / GAPO / CISPO. Does **not** replace SAPO.

## Gotchas & Failure Modes
- Table 1 average for Qwen3-VL-2B is 39.26, not the 39.42 in the prose.
- MUST NOT reuse slug `gapo`.
