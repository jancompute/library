---
id: method:sled-lora
type: method
title: SLED-LoRA
category: peft
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'multi-stage agent capability stacking / continual learning (ACLArena default)'
  reason: 'ACLArena remains the agent-CL first hop; SLED-LoRA is metadata-free streaming LoRA expert discovery'
  use_instead: method:aclarena
- when: 'stacking independently trained LoRA adapters / sequential skill add without an inference router (READ)'
  reason: 'READ is canonical-factor composition of independently trained adapters; SLED-LoRA discovers experts from a stream'
  use_instead: method:read-lora
- when: 'single-adapter quality LoRA / rsLoRA + LR sweep rather than stacking adapters'
  reason: 'Quality LoRA remains vanilla LoRA + rsLoRA + LR sweep; SLED-LoRA is continual expert discovery'
  use_instead: method:lr-matters-lora
assumptions:
- 'Streaming LoRA expert discovery without stream metadata. Residual-MDL Expert Discovery plus Block-Transition Dirichlet Without-Replacement. Distinct from ACLArena / READ. Code ManFenn/SLED-LoRA as of 2026-12-04. AAAI 2027 accepted.'
last_reviewed: '2026-12-04'
papers:
- paper:sled-lora
recipes:
- recipe:sled-lora
claims:
- benchmark: 'B3T2 Llama-3.2-3B / Qwen3-4B / Phi-4-mini; Qwen3 0.6B-8B'
  metric: 'held-out accuracy vs AnySSR'
  value: '+1.40pp avg vs AnySSR; Qwen3-4B 62.98% vs 61.66% (matched exposure 61.81%); Qwen3 family +0.82-1.32pp'
  baseline: 'AnySSR metadata-free / TrueLabel metadata oracle'
  date: '2026-12-04'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.05200'
  notes: 'AAAI 2027 accepted; evidence_level stays preprint. Distinct from ACLArena / READ. Code released.'
tags:
- lora
- continual-learning
- expert-discovery
- peft
- active
---

# SLED-LoRA

## Method Overview
SLED-LoRA discovers LoRA experts from a metadata-free stream. Residual-MDL Expert Discovery opens and assigns experts; Block-Transition Dirichlet Without-Replacement samples which adapters to update at a phase boundary.

## When to Use
- Continual LoRA adaptation when task or class labels are not available at train or route time.

## When NOT to Use
Agent-CL first hop remains `method:aclarena`. Independently trained adapter stacking remains `method:read-lora`. Single-adapter quality LoRA remains `method:lr-matters-lora`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:agent-continual-learning` with a mention on `task:lora-skill-composition`. Distinct from ACLArena / READ. AnySSR is not a library node. Does **not** replace ACLArena or READ.

## Gotchas & Failure Modes
- Matching AnySSR sample exposure (61.81%) does not close the Qwen3-4B gap to 62.98%.
- Updating existing adapters can still forget (mean forgetting 3.05 pp under B3T2 on the seed-43 rerun).
