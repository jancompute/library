---
id: method:bdrl
type: method
title: BDRL
category: rl-algorithm
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'Pass@K / coverage / no-backward rather than Pass@1'
  reason: 'ES-reasoning remains the Pass@K first hop; BDRL is a GRPO-host plug-in that reweights by a budget distribution'
  use_instead: method:es-reasoning
- when: 'single-turn dense math/code Pass@1 RLVR'
  reason: 'CISPO remains Pass@1; BDRL trains expected pass@K under a mixture of budgets'
  use_instead: method:cispo
- when: 'intra-group consensus reward plus extrinsic outcome (CaIR)'
  reason: 'CaIR bonuses intra-prompt cluster diversity; BDRL reweights prompts by success probability'
  use_instead: method:cair
- when: 'routed off-mode GRPO diversity (ROAM-GRPO)'
  reason: 'ROAM-GRPO mines off-mode approaches; BDRL is a budget-mixture objective'
  use_instead: method:roam-grpo
assumptions:
- 'Plug-in advantage reweight on an existing RLVR pipeline. No public GitHub (`code_status: none`). Distinct from ES-reasoning / CISPO / CaIR / ROAM-GRPO. emnlp2026anonymous/BDRL is an unrelated May 2026 repo.'
last_reviewed: '2026-12-14'
papers:
- paper:bdrl
recipes:
- recipe:bdrl
claims:
- benchmark: 'Qwen3-4B BeyondAIME vs GRPO'
  metric: 'pass@1 / pass@4096'
  value: 'BDRL-K8 9.6% / 83.0% vs GRPO 9.4% / 55.0% vs start 4.0% / 65.0%'
  baseline: GRPO / starting model
  date: '2026-12-14'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.18022
  notes: 'GRPO improves pass@1 in 9/9 math pairs but loses coverage at the largest budget; BDRL keeps pass@1 without that loss in 7 pairs. Does not replace ES-reasoning or CISPO.'
- benchmark: 'Qwen3.5-9B LiveCodeBench budget mixture'
  metric: 'pass@1 vs pass@128'
  value: 'mixture 1/2/5 pass@1 46.0%; mixture 8/16/32 trades 4.8 pass@1 for 5.3 pass@128'
  baseline: small-budget vs large-budget mixture
  date: '2026-12-14'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.18022
  notes: 'Training on the evaluation budget distribution does not consistently maximize expected success under it.'
tags:
- rlvr
- passk
- coverage
- active
---

# BDRL

## Method Overview
Train for expected success under a distribution over test-time sampling budgets. The policy gradient reweights each prompt by its success probability: larger budgets shift signal toward hard prompts. Recovers expected-reward RL, fixed-budget pass@k, and truncated MaxRL as special cases.

## When to Use
- RLVR where deployment samples a heterogeneous number of attempts and GRPO is eating large-K coverage.

## When NOT to Use
Pass@K first hop remains `method:es-reasoning`. Pass@1 kernel remains `method:cispo`. Intra-prompt cluster bonus remains `method:cair`. Off-mode mining remains `method:roam-grpo`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:passk-reasoning-coverage` with a mention on `task:math-code-rl-dense`. Distinct from ES-reasoning / CISPO / CaIR / ROAM-GRPO. Does **not** replace ES-reasoning or CISPO.

## Gotchas & Failure Modes
- **code: none** as of 2026-12-14. `emnlp2026anonymous/BDRL` is unrelated.
- Matching the train budget mixture to the eval mixture is not reliably optimal; treat \(q_{\mathrm{dep}}\) as a hyperparameter.
- Coverage here is solved-prompt count at large \(k\), not textual diversity.
