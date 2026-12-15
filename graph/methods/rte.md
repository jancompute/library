---
id: method:rte
type: method
title: RTE
category: agent-rl
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'adaptive online task rewrite from traces (ArtRL; not RTE / not CodeMidas / not TMin)'
  reason: 'RTE grafts then SFT; ArtRL rewrites tasks online from RL traces'
  use_instead: method:artrl
- when: 'data/env construction for coding-agent RL from source code (CodeMidas)'
  reason: 'CodeMidas remains the source-only env factory; RTE is recursive task grafting then SFT'
  use_instead: method:codemidas
- when: 'forward+reverse env factory from real repos (ProgramGen)'
  reason: 'ProgramGen builds envs from real repos; RTE grafts skills and states into new tasks'
  use_instead: method:programgen
- when: 'long-horizon terminal-agent data engine (TerminalHorizon)'
  reason: 'TerminalHorizon is a data engine with pre-completed work detection; RTE is recursive grafting'
  use_instead: method:terminalhorizon
- when: 'adaptive env-pool / academic-compute terminal RL (TMin)'
  reason: 'TMin is ZPD env-pool RL; RTE is SFT on grafted tasks'
  use_instead: method:tmin
assumptions:
- 'Terminal-agent task pool that can be grown by grafting skills and mid-trajectory states, then reviewed SFT. Distinct from CodeMidas / ProgramGen / TerminalHorizon / TMin / ReTerm. No public GitHub as of 2026-12-08.'
last_reviewed: '2026-12-08'
papers:
- paper:rte
recipes:
- recipe:rte
claims:
- benchmark: 'Qwen3.5-27B Terminal-Bench 2.1'
  metric: 'pass@1 / pass@4 vs base / RST-27B'
  value: '42.70→62.64 / 61.80→76.40 vs RST-27B 48.31/59.55'
  baseline: 'Qwen3.5-27B 42.70/61.80; RST-27B 48.31/59.55'
  date: '2026-12-08'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.10994'
  notes: '5.8k reviewed trajectories. Distinct from CodeMidas / ProgramGen / TerminalHorizon / TMin / ReTerm. No public code.'
tags:
- coding-agent
- env-construction
- sft
- active
---

# RTE

## Method Overview
Recursive Task Evolution grows terminal-agent tasks by grafting verified skills and mid-trajectory states, then SFT on a reviewed 5.8k-trajectory pool.

## When to Use
- Expanding a terminal-agent task pool when source-only env factories have already been tried.

## When NOT to Use
Source-only env factory remains `method:codemidas`. Forward+reverse repo factory remains `method:programgen`. Terminal data engine remains `method:terminalhorizon`. Academic-compute env-pool RL remains `method:tmin`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:coding-agent-rl-environment-construction`. Distinct from CodeMidas / ProgramGen / TerminalHorizon / TMin / ReTerm. Does **not** replace CodeMidas.

## Gotchas & Failure Modes
- Trajectories are reviewed SFT, not GRPO. Do not treat TB2.1 as an AppWorld TGC ranking.
- No public GitHub as of 2026-12-08.
