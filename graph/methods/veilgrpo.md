---
id: method:veilgrpo
type: method
title: VeilGRPO
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'programmatic checker AppWorld coverage / anti-drift (CANOPY)'
  reason: 'CANOPY remains the coverage first hop; VeilGRPO masks tool observations at the GRPO update'
  use_instead: method:canopy
- when: 'async straggler algorithm (SAO)'
  reason: 'SAO remains the async first hop; VeilGRPO is observation-masked GRPO, not straggler handling'
  use_instead: method:sao
- when: 'behavior-distortion compaction RL (RECAP; not FoldGRPO folding / not RLM)'
  reason: 'RECAP compresses trajectories; VeilGRPO samples full context and masks observations only at the loss'
  use_instead: method:recap
- when: 'deferred summarization + suffix-compatibility local reward (SuffiCE; not FoldGRPO folding / not RECAP)'
  reason: 'SuffiCE is compaction reward; VeilGRPO is observation masking'
  use_instead: method:suffice
- when: 'context folding of a long tool trajectory (FoldGRPO)'
  reason: 'FoldGRPO folds context; VeilGRPO keeps full-context sampling'
  use_instead: method:foldgrpo
assumptions:
- 'Sample full-context multi-turn trajectories; at update, randomly mask tool observations and drop the immediately following response from the loss. Distinct from CANOPY / SAO / RECAP / SuffiCE / FoldGRPO. No public GitHub as of 2026-12-04.'
last_reviewed: '2026-12-04'
papers:
- paper:veilgrpo
recipes:
- recipe:veilgrpo
claims:
- benchmark: 'Qwen2.5-1.5B WebShop / ALFWorld latest-obs vs full-context GRPO'
  metric: 'success rate'
  value: 'WebShop 4.60%->43.87%; ALFWorld 16.42%->63.43%'
  baseline: 'full-context GRPO latest-obs / latest-step'
  date: '2026-12-04'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.05497'
  notes: 'Masks observations at the update and excludes the next response. Distinct from CANOPY / RECAP / SuffiCE. No public code.'
tags:
- grpo
- observation-masking
- multi-turn
- agentic-rl
- active
---

# VeilGRPO

## Method Overview
VeilGRPO samples full-context multi-turn trajectories, then at the GRPO update randomly masks tool observations and excludes the immediately following response from the loss. The policy is trained not to condition the next action on a privileged observation that may be missing at test time.

## When to Use
- Multi-turn tool agents that overfit to latest observations under full-context GRPO.

## When NOT to Use
AppWorld coverage remains `method:canopy`. Async stragglers remain `method:sao`. Compaction remains `method:recap` / `method:suffice`. Folding remains `method:foldgrpo`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:outcome-only-long-horizon-agent-rl` with a mention on `task:agentic-async-rl`. Distinct from CANOPY / SAO / RECAP / SuffiCE / FoldGRPO. Does **not** replace CANOPY or SAO.

## Gotchas & Failure Modes
- Sampling is still full-context; only the update masks observations. Do not confuse with compaction or folding.
- No public GitHub as of 2026-12-04.
