---
id: method:neso
type: method
title: Neso
category: rl-algorithm
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'outcome-only long-horizon interactive agent RL (coverage / anti-drift)'
  reason: 'CANOPY remains coverage default when a programmatic checker exists; Neso is robot-use LLM RL with a tree-structured curriculum'
  use_instead: method:canopy
- when: 'visuomotor servo control'
  reason: 'TD-MPC2 remains the servo first hop; Neso emits end-effector commands from an LLM, not a world-model planner'
  use_instead: method:td-mpc2
- when: 'training hybrid GUI+code agents'
  reason: 'RecreationWorld remains hybrid GUI+code; Neso is robot-use, not desktop/OS GUI'
  use_instead: method:recreationworld
- when: 'native GUI+code CUA trained with step-balanced GSPO (OS-Helix)'
  reason: 'OS-Helix is GUI+code CUA; Neso is end-effector robot-use'
  use_instead: method:os-helix
- when: 'mocked-app GUI eval+RL platform with real-phone transfer (MAI-Gym)'
  reason: 'MAI-Gym is mocked-app GUI; Neso is robot-use LLM RL'
  use_instead: method:mai-gym
assumptions:
- 'LLM emits end-effector commands from instructions, vision, and state. Tree-structured curriculum, verifiable progress, staged context annealing. Distill 27B RL into 4B then refine. Distinct from CANOPY / TD-MPC2 / RecreationWorld. No public GitHub as of 2026-12-03.'
last_reviewed: '2026-12-03'
papers:
- paper:neso
recipes:
- recipe:neso
claims:
- benchmark: 'LIBERO-Spatial 27B / 4B; LIBERO-Plus/PRO Spatial; RoboDojo zero-shot; OpenARM'
  metric: 'success rate / OpenARM successes'
  value: '0.2% to 70.6% / 71.6%; 67.8%/68.2%; 60.0%; 12/40'
  baseline: 'untrained 27B LIBERO-Spatial 0.2%'
  date: '2026-12-03'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.02557'
  notes: 'MolinX Team. Distill 27B RL rollouts into 4B then refine with RL. Distinct from CANOPY coverage / TD-MPC2 / RecreationWorld GUI+code. No public code.'
tags:
- agentic
- robot-use
- rl
- curriculum
- active
---

# Neso

## Method Overview
Neso trains an LLM to emit end-effector commands from instructions, vision, and state. The trainer uses a tree-structured curriculum, verifiable progress, and staged context annealing. A 27B RL policy is distilled into 4B, then the 4B student is refined with RL.

## When to Use
- Robot-use LLM RL when the action space is end-effector commands and a verifiable progress signal exists.

## When NOT to Use
Coverage default remains `method:canopy`. Servo first hop remains `method:td-mpc2`. Hybrid GUI+code remains `method:recreationworld`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:outcome-only-long-horizon-agent-rl` with a mention on `task:visuomotor-servo-control`. Distinct from CANOPY / TD-MPC2 / RecreationWorld / OS-Helix / MAI-Gym. Does **not** replace CANOPY or TD-MPC2.

## Gotchas & Failure Modes
- Not a GUI+code computer-use agent. Do not route it at RecreationWorld or OSWorld 2.0.
- No public train code as of 2026-12-03.
