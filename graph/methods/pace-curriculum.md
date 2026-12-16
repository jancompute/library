---
id: method:pace-curriculum
type: method
title: PACE Curriculum
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
  - when: periodic 4-bit recurrent-state quantization (PACE)
    reason: MUST NOT reuse slug pace; that PACE is GDN/Mamba recurrent-state quant
    use_instead: method:pace
  - when: outcome-only AppWorld coverage / anti-drift
    reason: CANOPY remains the checker-protocol hop; this PACE is a partial-rollout curriculum
    use_instead: method:canopy
  - when: fork RL rollouts from the agent's own failure states (ReTerm)
    reason: ReTerm forks from failure states in coding envs; PACE schedules a persistent pre-error pool
    use_instead: method:reterm
assumptions:
  - Historical pre-error contexts can be restored and continued under the current policy.
  - An LLM can diagnose error type for category grouping.
  - Full-task rollouts keep refreshing the pool; local practice alone is not enough.
last_reviewed: '2026-12-16'
papers:
  - paper:pace-curriculum
recipes:
  - recipe:pace-curriculum
claims:
  - benchmark: ALFWorld (Qwen3-4B)
    metric: success
    value: 92.15%
    baseline: Skill-SD +7.30 / OPID +8.76
    date: '2026-12-16'
    verified: true
    evidence_level: preprint
    source_url: https://arxiv.org/abs/2612.23090
    notes: 'Paper Table 1. Search Avg 49.78% vs OPID +4.72 (1.7B +5.63). ~32% fewer nominal queries than OPID at a marked ALFWorld success level.'
tags:
  - agentic
  - rl
  - curriculum
  - opsd
---

# PACE Curriculum

## Method Overview
Progress-Aware Curriculum from Execution Feedback. Historical pre-error contexts are grouped by task type × diagnosed error. Categories with larger recent reductions in error incidence get more local practice. Within a category, contexts are ranked by lower prefix policy drift, less recent reuse, and larger predictive-entropy difference vs the task's initial context. The policy mixes fresh partial and full-task rollouts; outcome advantages combine with skill-conditioned OPSD advantages, scaled by current category incidence. MUST NOT reuse slug `method:pace`.

## When to Use
- When prefix regeneration dominates agentic RL cost and you can restore pre-error states.
- When failure modes (find-object vs precondition vs state tracking) need different local practice.
- When you already have skill-conditioned OPSD on completed traces.

## When NOT to Use
- Recurrent-state 4-bit quant → `method:pace`.
- Checker-protocol AppWorld coverage → `method:canopy`.
- Coding-env failure-state forks → `method:reterm`.
- Online rewrite of the task itself → `method:artrl`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does not replace CANOPY, ReTerm, HDL, NGU, or ArtRL. Sibling of ReTerm (failure forks) at the allocation layer, not a coverage algorithm.

## Gotchas
- No public code as of 2026-12-16.
- High error incidence is not the ranking key; recent *reduction* is. Ranking by smoothed incidence underperforms (89.78 vs 92.70 in the ALFWorld ablation).
- Only full-task rollouts refresh category statistics and the context pool.
