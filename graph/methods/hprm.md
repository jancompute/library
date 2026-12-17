---
id: method:hprm
type: method
title: HPRM
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: outcome-only long-horizon agent RL with a programmatic checker (CANOPY coverage)
  reason: CANOPY remains coverage/anti-drift; HPRM is a hindsight process RM
  use_instead: method:canopy
- when: all-zero verifier groups / gated process supervision
  reason: VeriGate remains gated-PRM default; HPRM is a hindsight attention PRM
  use_instead: method:verigate
- when: outcome-only RL inducing generative PRMs (TIPS)
  reason: TIPS trains a generative PRM from outcome-only RL; HPRM scores steps with a full-trajectory mask
  use_instead: method:tips
- when: token-level advantages from 1 sample/prompt (BPCO)
  reason: BPCO is a critic recipe; HPRM is a process RM for multi-turn agents
  use_instead: method:bpco
- when: single-turn dense math/code Pass@1 RLVR
  reason: CISPO remains Pass@1; HPRM is agent process reward
  use_instead: method:cispo
assumptions:
- 'Multi-turn agent traces. Scoring token at each step reads the full trajectory via a modified attention mask. GitHub WLS04/HPRM empty as of 2026-12-17 (`code_status: announced`).'
last_reviewed: '2026-12-17'
papers:
- paper:hprm
recipes:
- recipe:hprm
claims:
- benchmark: 'ALFWorld / ScienceWorld / Endless-Terminal process labels; agent RL vs Causal PRM / BiPRM / sparse / HPO'
  metric: label quality and RL reward
  value: '+11.7pp vs sparse, +2.6 vs BiPRM, +5.7 vs Causal PRM, +8.3 vs HPO; macro F1 vs causal +7.0/+4.1/+5.1; half TFLOPs of BiPRM; flip rate 68% causal vs <13% HPRM'
  baseline: Causal PRM / BiPRM / sparse / HPO
  date: '2026-12-17'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.25436
  notes: 'Does not replace CANOPY, VeriGate, TIPS, or BPCO. Causal PRM +1 fraction +45.1pp while Gemini gold −1.7; HPRM +16.3 / Gemini +11.7.'
tags:
- process-reward
- agentic
- active
---

# HPRM

## Method Overview
Hindsight Process Reward Model. Label steps from the completed trajectory, then score them in one forward pass so each scoring token attends to the full trajectory. Distinct from Causal PRM, BiPRM, TIPS, VeriGate, BPCO.

## When to Use
- Multi-turn agent RL that needs step rewards without prefix-only or reverse-read PRMs.

## When NOT to Use
Coverage/anti-drift remains `method:canopy`. Gated process supervision remains `method:verigate`. Generative PRM from outcome-only RL remains `method:tips`. Single-sample critic remains `method:bpco`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:outcome-only-long-horizon-agent-rl`. Mentions on `task:all-zero-verifier-groups` / `task:token-level-critic-rl`. Does **not** replace CANOPY, VeriGate, TIPS, or BPCO.

## Gotchas
- GitHub WLS04/HPRM empty as of 2026-12-17.
- Causal PRMs can invert gold hindsight; measure flip rate, not only +1 accuracy.
