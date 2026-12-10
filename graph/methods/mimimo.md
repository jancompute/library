---
id: method:mimimo
type: method
title: MiMiMo
category: architecture
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'compute-matched MoE looping of middle layers (SMELT)'
  reason: 'SMELT remains the Chinchilla-matched first hop; MiMiMo is 700B SFT looping that shares experts only'
  use_instead: method:smelt
- when: 'elastic mixed-depth looped LM (ELR)'
  reason: 'ELR trains mixed loop counts from scratch; MiMiMo is a second pass over a pretrained MoE block'
  use_instead: method:elr
- when: 'gated Core looped MoE plus extra experts (Gated-Loop MoE)'
  reason: 'Gated-Loop MoE is pretrain Core+experts; MiMiMo is expert-tied SFT looping'
  use_instead: method:gated-loop-moe
assumptions:
- '700B HySparse2 SFT, 87B tokens, 8× repeats. Expert-tied share of a 22-layer self-decoder. Not SMELT Chinchilla. No public train repo (`code_status: none`).'
last_reviewed: '2026-12-10'
papers:
- paper:mimimo
recipes:
- recipe:mimimo
claims:
- benchmark: '700B HySparse2 SFT 87B tokens, validation CE / DeepSWE / AutomationBench / internal'
  metric: 'val loss / pass rate / tokens per DeepSWE rollout'
  value: 'val 0.571 vs upcycling 0.573 / vanilla 0.643; DeepSWE 44.0% vs vanilla 23.0 / model-loop 37.2 / upcycling 45.1; AutomationBench 44.3 vs 35.8; internal 49.7 vs 40.5; 83K vs 122K tokens'
  baseline: 'unlooped vanilla / model-loop / depth upcycling (+38% params)'
  date: '2026-12-10'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.13385'
  notes: 'Expert-tied +0.74% params. Tokens −11–36%. Mention on task:elastic-depth-looped-lm. Does not replace SMELT or ELR.'
tags:
- looped-transformer
- moe
- sft
- active
---

# MiMiMo

## Method Overview
MiMiMo is HySparse2 with an expert-tied loop: a second pass over a 22-layer self-decoder block that shares only the experts. Depth upcycling copies the whole block; a model loop shares every weight.

## When to Use
- Large MoE SFT where a second pass is affordable in FLOPs but a full expert copy is not.

## When NOT to Use
Compute-matched MoE pretrain looping remains `method:smelt`. Mixed-depth decode looping remains `method:elr`. Gated Core pretrain looping remains `method:gated-loop-moe`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:compute-matched-moe-looped-pretrain` with a mention on `task:elastic-depth-looped-lm`. Distinct from SMELT / ELR / Gated-Loop MoE. Does **not** replace SMELT.

## Gotchas & Failure Modes
- This is 700B agentic SFT looping, not Chinchilla-matched pretrain looping.
- From-scratch expert-tied init loses to a full model loop; the share assumes a pretrained expert bank.
- No public train repo as of 2026-12-10.
