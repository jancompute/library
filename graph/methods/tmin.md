---
id: method:tmin
type: method
title: TMin
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'adaptive online task rewrite from traces (ArtRL; not TMin / not CodeMidas / not RTE)'
  reason: 'TMin rotates an existing pool by ZPD; ArtRL rewrites instruction, env, reference, and verifier online'
  use_instead: method:artrl
- when: 'source-code coding RL env factory (CodeMidas default)'
  reason: 'TMin rotates an existing terminal-agent env pool by ZPD; it is not a source-code env factory'
  use_instead: method:codemidas
- when: '122B terminal-MoE RL (T1)'
  reason: 'T1 is a 122B slime recipe; TMin is academic-compute post-train with ZPD rotation'
  use_instead: method:t1-terminal-rl
- when: 'fork RL rollouts from the agent own failure states (ReTerm)'
  reason: 'ReTerm forks from failure states; TMin filters and rotates the env pool'
  use_instead: method:reterm
- when: 'long-horizon terminal-agent data engine / pre-completed work detection (TerminalHorizon)'
  reason: 'TerminalHorizon is a data engine; TMin is post-train on a filtered pool'
  use_instead: method:terminalhorizon
- when: 'outcome-only AppWorld coverage (CANOPY)'
  reason: 'CANOPY remains the coverage first hop; TMin is terminal-agent academic-compute RL'
  use_instead: method:canopy
assumptions:
- 'ZPD env-pool rotation plus dense process rewards on terminal-agent RL. TMax is not a library node. Distinct from CodeMidas / T1 / ReTerm / TerminalHorizon. Code joykirat18/Tmin as of 2026-12-04.'
last_reviewed: '2026-12-04'
papers:
- paper:tmin
recipes:
- recipe:tmin
claims:
- benchmark: 'TB-Lite / TB 2.1 / AIME 24/25 / SWE-bench Verified AVG; TMin-4B 100-step vs TMax-4B'
  metric: 'AVG / TB-Lite / GPU-hours'
  value: '47.6 vs 48.4 AVG (~20x cheaper); TB-Lite 31.4->44.9 vs TMax 46.3'
  baseline: 'TMax-4B 32xH100 / TMin-4B 4xRTX 6000 Ada'
  date: '2026-12-04'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.04874'
  notes: 'TMin-27B 8xH100 AVG 68.4 vs TMax-27B 64xH100 69.0. Verifier-only RL doubles hacking 18.5%->38.6% HV-TB. Distinct from T1 / ReTerm / TerminalHorizon. Code released.'
tags:
- terminal-agent
- zpd
- reward-hacking
- agentic-rl
- active
---

# TMin

## Method Overview
TMin post-trains terminal agents on academic GPUs by rotating the env pool around the policy's zone of proximal development and adding dense process rewards. The recipe is cheap enough that verifier-only RL can be compared against process-reward RL on the same pool, which is how the paper measures reward hacking.

## When to Use
- Terminal-agent RL under academic compute, or when you need a cheap enough loop to study verifier hacking.

## When NOT to Use
Source-code env factory remains `method:codemidas`. Frontier 122B terminal-MoE remains `method:t1-terminal-rl`. Failure-state forks remain `method:reterm`. Data engine remains `method:terminalhorizon`. AppWorld coverage remains `method:canopy`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:coding-agent-rl-environment-construction` with mentions on `task:outcome-only-long-horizon-agent-rl` and `task:agentic-async-rl`. Distinct from CodeMidas / T1 / ReTerm / TerminalHorizon. TMax is not a library node. Does **not** replace CodeMidas.

## Gotchas & Failure Modes
- Verifier-only RL doubles hacking (18.5%→38.6% HV-TB; ImpossibleBench 1%→15%). Process rewards are the study, not a locked SOTA retarget.
- 100-step TMin-4B is ~20× cheaper than TMax-4B and within 0.8 AVG; 200-step TB-Lite 48.6 can beat TMax 46.3 on that one bench.
