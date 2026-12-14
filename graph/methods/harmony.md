---
id: method:harmony
type: method
title: Harmony
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'concave power utilities for multi-objective RL (PowerRL; not Harmony)'
  reason: 'Harmony never scalarizes; PowerRL rewrites advantages with concave power utilities and preference weights'
  use_instead: method:powerrl
- when: 'multi-reward GRPO aggregation (Pearson covariance or density-aware)'
  reason: 'CorrGRPO + DARA remain the dual-active first hop; Harmony never scalarizes and uses dominance volume'
  use_instead: method:corrgrpo
- when: 'density-aware multi-reward aggregation (inverse-sqrt active-group density)'
  reason: 'DARA remains dual-active with CorrGRPO; Harmony never scalarizes'
  use_instead: method:dara
- when: 'on-policy self-distillation of diffusion/flow models (DiffusionOPSD; not Harmony)'
  reason: 'DiffusionOPSD remains the diffusion post-train default; Harmony is a weight-free multi-reward aggregator on a DiffusionNFT host'
  use_instead: method:diffusion-opsd
- when: 'teacher-free flow matching multi-objective alignment (Self-OPD; not Harmony)'
  reason: 'Self-OPD remains the teacher-free flow default; Harmony is weight-free multi-reward RL'
  use_instead: method:self-opd
- when: 'partial-order likelihood over Pareto rankings (POLPO; not Pearson aggregation)'
  reason: 'POLPO is a DPO-style listwise likelihood over Pareto rankings; Harmony trains a policy to enlarge dominance volume'
  use_instead: method:polpo
- when: 'online few-step diffusion RL via positive/negative distribution matching (DiffusionPOND; not FewStepRL host port / not DiffusionOPSD default)'
  reason: 'DiffusionPOND is few-step positive/negative matching; Harmony is weight-free multi-reward on a DiffusionNFT host'
  use_instead: method:diffusionpond
- when: 'preference-conditioned jointly trained per-objective LoRA GRPO (LambdaMix; not LoRA quality default)'
  reason: 'LambdaMix mixes per-objective LoRA adapters; Harmony is weight-free reward aggregation'
  use_instead: method:lambdamix
assumptions:
- 'Weight-free multi-reward RL via dominance volume / percentile product. Distinct from CorrGRPO / DARA / POLPO / LambdaMix. Code announced ma-xu/Harmony (`code_status: announced`).'
last_reviewed: '2026-12-09'
papers:
- paper:harmony
recipes:
- recipe:harmony
claims:
- benchmark: 'SD3.5-M DiffusionNFT T2I multi-reward'
  metric: 'PickScore / ImageReward / weakest-reward fraction of best'
  value: '23.83 / 1.41 / 0.93 vs CorrGRPO-norm 22.64 / 1.19 / 0.72–0.67'
  baseline: 'CorrGRPO-norm / weighted sum on DiffusionNFT'
  date: '2026-12-09'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.11922'
  notes: 'Never scalarizes. Distinct from CorrGRPO / DARA / POLPO. Mention on task:posttrain-diffusion. Code announced ma-xu/Harmony.'
- benchmark: 'Safe RLHF helpfulness vs over-refusal'
  metric: 'GPT-4o most-helpful / over-refusal / Harmony-λ safety vs helpful'
  value: '75.3% most helpful vs every baseline; over-refusal 1.2% vs weighted sum 60.0% / CorrGRPO 98.4%; Harmony-λ safety 96.6% vs 96.4% with +4.0 helpful'
  baseline: 'weighted sum / CorrGRPO'
  date: '2026-12-09'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.11922'
  notes: 'Harmony-λ hits a specified reward target without hand-set weights.'
tags:
- multi-reward
- rl-alignment
- diffusion
- active
---

# Harmony

## Method Overview
Harmony never scalarizes multi-reward RL. It judges each sample by the region of reward space it dominates and trains the policy to enlarge that dominance volume. Harmony-λ is the Lagrangian form that hits a specified reward target.

## When to Use
- Multi-reward RL where weighted sums let easily optimized objectives dominate, including T2I DiffusionNFT hosts and Safe RLHF.

## When NOT to Use
Pearson / density aggregation remains `method:corrgrpo` / `method:dara`. Pareto listwise likelihood remains `method:polpo`. Diffusion first hop remains `method:diffusion-opsd` / `method:self-opd`. Per-objective LoRA mix remains `method:lambdamix`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:multi-reward-rlvr` with a mention on `task:posttrain-diffusion`. Distinct from CorrGRPO / DARA / POLPO / LambdaMix. Does **not** replace CorrGRPO / DARA or DiffusionOPSD / Self-OPD.

## Gotchas & Failure Modes
- Dual-active first hops on this task remain CorrGRPO + DARA. Do not retarget them.
- Code announced at github.com/ma-xu/Harmony as of 2026-12-09.
