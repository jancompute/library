---
id: method:powerrl
type: method
title: PowerRL
category: rl-algorithm
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'multi-reward GRPO aggregation (Pearson covariance or density-aware)'
  reason: 'CorrGRPO + DARA remain the dual-active first hop; PowerRL rewrites advantages with a concave power utility'
  use_instead: method:corrgrpo
- when: 'weight-free dominance-volume multi-reward RL (Harmony; not Pearson aggregation)'
  reason: 'Harmony never scalarizes; PowerRL uses preference weights through power utilities'
  use_instead: method:harmony
- when: 'preference-conditioned jointly trained per-objective LoRA GRPO (LambdaMix)'
  reason: 'LambdaMix mixes per-objective LoRA adapters; PowerRL is an advantage rewrite'
  use_instead: method:lambdamix
- when: 'single-turn dense math/code Pass@1 RLVR'
  reason: 'CISPO remains Pass@1; PowerRL is multi-objective trade-off control'
  use_instead: method:cispo
assumptions:
- 'r=0.5 default. One policy conditioned on multiple preference weights. Project zanette-labs.github.io/PowerRL/. Zanette-Labs/PowerRL is a project page (`code_status: announced`). Distinct from Harmony / CorrGRPO / DARA / LambdaMix.'
last_reviewed: '2026-12-14'
papers:
- paper:powerrl
recipes:
- recipe:powerrl
claims:
- benchmark: 'Reasoning-effort Pareto hypervolume vs ORBIT (DeepSeek-R1-Distill-Qwen-1.5B, Table 9)'
  metric: 'HV of (accuracy, length reward) front'
  value: 'AIME24 / AIME25 / MMLU-Pro 0.356 / 0.275 / 0.395 vs ORBIT 0.319 / 0.243 / 0.377'
  baseline: ORBIT / TLMRE / AdaptThink / Laser-DE
  date: '2026-12-14'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.17821
  notes: 'Largest HV on all seven application benches. One RL stage vs ORBIT four stages plus distill. Mid preference AIME25 29.0 at 3.3K tokens vs ORBIT Mid 26.0 at 4.9K (~33% fewer). GDPO under the same recipe collapsed to 1-token answers.'
tags:
- multi-reward
- rl-alignment
- active
---

# PowerRL

## Method Overview
Concave power utilities uniquely give a stable, scale-invariant balance among separable objectives. Implement by rewriting group advantages with \(p_i^{r-1}\). Default \(r=0.5\). One run can train several preference vectors and select at inference through the prompt.

## When to Use
- Multi-objective RL where linear weights neglect a lagging objective (accuracy vs length, debug precision vs pass rate, search quality vs cost).

## When NOT to Use
Pearson / density aggregation remains `method:corrgrpo` / `method:dara`. Weight-free dominance volume remains `method:harmony`. Per-objective LoRA mix remains `method:lambdamix`. Pass@1 kernel remains `method:cispo`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:multi-reward-rlvr` with a mention on `task:math-code-rl-dense`. Distinct from Harmony / CorrGRPO / DARA / LambdaMix. Does **not** replace CorrGRPO / DARA.

## Gotchas & Failure Modes
- **code: announced** Zanette-Labs/PowerRL is HTML project-page only as of 2026-12-14.
- GDPO with the same recipe collapsed to single-token answers within 130 steps.
- Linear GRPO/RLOO utilities give \(h'(p)=1\) and do not re-emphasize a falling objective.
