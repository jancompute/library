---
id: method:artrl
type: method
title: ArtRL
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'data/env construction for coding-agent RL from source code (CodeMidas)'
  reason: 'CodeMidas remains the source-only env factory; ArtRL rewrites live training tasks during agentic RL'
  use_instead: method:codemidas
- when: 'adaptive env-pool / academic-compute terminal RL (TMin)'
  reason: 'TMin rotates an existing pool by ZPD; ArtRL rewrites instruction, env, reference, and verifier online'
  use_instead: method:tmin
- when: 'recursive task evolution / skill+state grafting (RTE)'
  reason: 'RTE grafts then SFT; ArtRL rewrites tasks online from RL traces'
  use_instead: method:rte
- when: 'programmatic checker exists and sparse outcome RL is the protocol (AppWorld TGC)'
  reason: 'CANOPY remains the coverage first hop; ArtRL is online task rewrite, not AppWorld TGC'
  use_instead: method:canopy
assumptions:
- 'Trace-guided rewrite of instruction / env / reference / verifier when a task yields no signal. Code facebookresearch/ArtRL (`code_status: released`). Distinct from CodeMidas / TMin / RTE / CANOPY.'
last_reviewed: '2026-12-15'
papers:
- paper:artrl
recipes:
- recipe:artrl
claims:
- benchmark: 'Terminal-Bench 2.1, Qwen3.5-9B RL-only on 1235 CalibForge seeds, avg@5'
  metric: 'pass rate vs base / fixed-task RL / Tmax-9B'
  value: '22.2%→40.2% vs fixed-task RL 31.0% / Tmax-9B 26.5% on 15K; 35B-A3B 31.7→46.1 vs 39.6; 122B-A10B 42.9→56.0 vs 50.8'
  baseline: 'fixed-task RL on the same seeds / Tmax-9B'
  date: '2026-12-15'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.21970
  notes: 'Does not replace CodeMidas or CANOPY. Paper 9B TB2.1 is not a CANOPY AppWorld ranking. Masked no-trace rewrite stalls at 32.6%. Claude Opus 5.5 rewriter 40.2 vs GPT-5.6 37.1 vs Qwen3.8-27B 35.1.'
tags:
- agentic
- rl
- curriculum
- active
---

# ArtRL

## Method Overview
When a long-horizon agentic RL task yields no learning signal, a coding agent rewrites the instruction, environment, reference solution, and verifier from the policy's traces. Trace-guided rewriting, memory of past rewrites, and a verifier-repair loop keep the new task on-skill and correctly graded without stalling training.

## When to Use
- Terminal / coding-agent RL whose fixed seed pool saturates as the policy improves.

## When NOT to Use
Source-only env factory remains `method:codemidas`. ZPD pool rotation remains `method:tmin`. Skill+state grafting then SFT remains `method:rte`. AppWorld coverage remains `method:canopy`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:coding-agent-rl-environment-construction` with a mention on `task:outcome-only-long-horizon-agent-rl`. Distinct from CodeMidas / TMin / RTE / CANOPY. Does **not** replace CodeMidas or CANOPY.

## Gotchas & Failure Modes
- **code: released** facebookresearch/ArtRL as of 2026-12-15.
- Rewriter quality is the bottleneck: Qwen3.8-27B as task author still beats fixed-task RL (35.1 vs 31.0) but trails Opus 5.5.
- Without rollout traces the rewriter stalls late (32.6%). Impossible-LiveCodeBench: ArtRL hacks 1/5 as often as the base while keeping the highest honest pass (74.0%).
