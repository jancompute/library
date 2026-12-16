---
id: method:morl
type: method
title: MORL
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
  - when: variable environment latency / async stragglers
    reason: SAO remains the async algorithm default; MORL diversifies orchestrations, not straggler IS
    use_instead: method:sao
  - when: train a live-web multi-hop search agent (SFT-RL climbing)
    reason: Iris remains the live-web SFT-RL hop; MORL is a training-time orchestration pool on Search QA
    use_instead: method:iris
  - when: outcome-only long-horizon agent RL (coverage / anti-drift)
    reason: CANOPY remains the checker-protocol hop; MORL is orthogonal orchestration diversity
    use_instead: method:canopy
assumptions:
  - A closed-source LLM can emit a structurally diverse executable orchestration pool offline.
  - Each orchestration yields an independent GRPO group on the same query.
  - D-UCB tracks non-stationary orchestration rewards without an external evaluator.
last_reviewed: '2026-12-16'
papers:
  - paper:morl
recipes:
  - recipe:morl
claims:
  - benchmark: Search QA (seven-bench avg EM)
    metric: avg EM
    value: '43.3'
    baseline: ReAct+RL 38.0 / GiGPO 37.6 (Qwen2.5-3B-Ins)
    date: '2026-12-16'
    verified: true
    evidence_level: preprint
    source_url: https://arxiv.org/abs/2612.24687
    notes: 'Paper Table 1. +5.3 vs ReAct+RL. Bamboogle +7.8 / MuSiQue +5.7 vs GiGPO at 3B. 7B MORL 49.5 vs ReAct+RL +7.0. D-MORL about 3/5 rollouts per query.'
tags:
  - agentic
  - rl
  - orchestration
  - grpo
---

# MORL

## Method Overview
An LLM prepares a fixed pool of executable orchestrations (system prompt, format, interaction pattern). For each training query, every selected orchestration defines an independent GRPO rollout group with per-group advantage normalization; all groups update the shared policy. D-MORL treats orchestration allocation as a non-stationary bandit and routes budget with Discounted-UCB so early winners do not lock the ceiling.

## When to Use
- When a single ReAct (or other) scaffold is a hidden hyperparameter of agentic RL.
- When you want complementary decomposition / verification / breadth priors on the same queries.
- When rollout budget is tight and D-UCB can drop currently weak arms while keeping them recoverable.

## When NOT to Use
- Async stragglers → `method:sao`.
- Live-web SFT-RL climbing → `method:iris`.
- Programmatic-checker coverage / anti-drift → `method:canopy`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does not replace SAO, Iris, CANOPY, ActiveSaddler, or Harness Scaling. Distinct from test-time harness rewrite (omp² / AIDE2): the pool is fixed and only the *allocation* evolves.

## Gotchas
- Code announced at `zzjweb/AgentMORL` is 404 as of 2026-12-16.
- Early-winner trap: static selection of the start-of-training best scaffold can later collapse (tool atrophy on small models).
- Pool construction uses a closed-source LLM; the policy never rewrites orchestration code.
