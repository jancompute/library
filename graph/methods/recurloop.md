---
id: method:recurloop
type: method
title: Recurloop
category: architecture
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'elastic mixed-depth looped LM (gated state update / mixed loop counts)'
  reason: 'ELR remains the mixed-depth first hop; Recurloop is gated RMS-rescaled feedback plus two-stream multiplexing'
  use_instead: method:elr
- when: 'compute-matched MoE looping of middle layers (FLOPs/params/KV matched)'
  reason: 'SMELT remains compute-matched middle-layer looping; Recurloop is dense depth+token superposition'
  use_instead: method:smelt
- when: 'residual looped pretrain / Loopback Transformer (not mixed-depth ELR)'
  reason: 'Loopback stores residual updates; Recurloop uses gated RMS-rescaled feedback'
  use_instead: method:loopback-transformer
- when: 'recurrent CED-style architecture / all-token recurrence'
  reason: 'RLT remains CED all-token recurrence; Recurloop is periodic multi-pass superposition, not a CED encoder-decoder'
  use_instead: method:recurrent-looped-transformer
- when: 'KV-as-memory looping / U-MoLT encoder-decoder readout (MoLT; not mixed-depth ELR)'
  reason: 'MoLT is KV-as-memory looping; Recurloop is two-stream multiplexing plus Parallel KV'
  use_instead: method:molt
- when: 'gated Core looped MoE plus extra experts (Gated-Loop MoE; not SMELT Chinchilla)'
  reason: 'Gated-Loop MoE is a looped MoE; Recurloop is a dense looped Transformer'
  use_instead: method:gated-loop-moe
assumptions:
- 'Gated RMS-rescaled feedback, asymmetric two-stream multiplexing, periodic multi-pass. 113M-1.3B. Distinct from ELR / SMELT / Loopback / RLT / MoLT / Gated-Loop MoE. Code zgcagi/Recurloop as of 2026-12-03.'
last_reviewed: '2026-12-03'
papers:
- paper:recurloop
recipes:
- recipe:recurloop
claims:
- benchmark: '113M-1.3B pretrain; 1.3B vs Qwen3.5-2B-Base ten-task mean and four math/coding benches; Parallel KV at 1.3B'
  metric: 'FLOP efficiency / H100 train speedup / Parallel KV delta / single-pass decode'
  value: 'up to 2.39x (2.0x without data repetition); 1.64x-1.85x; +7.6; 87-93%'
  baseline: 'non-looped dense / Qwen3.5-2B-Base'
  date: '2026-12-03'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.03907'
  notes: '1.3B beats Qwen3.5-2B-Base on ten-task mean and all four math/coding benches. Distinct from mixed-depth ELR. Code released. Does not replace ELR.'
tags:
- looped-lm
- architecture
- pretraining
- active
---

# Recurloop

## Method Overview
Recurloop superposes computation across depth and tokens. Gated RMS-rescaled feedback keeps looped depth stable. Asymmetric two-stream multiplexing plus Parallel KV keeps most decode in one pass. Periodic multi-pass revisits the sequence.

## When to Use
- Dense looped pretrain at 113M-1.3B when depth+token superposition is the architecture bet and mixed-depth ELR is not the constraint.

## When NOT to Use
Mixed-depth first hop remains `method:elr`. Compute-matched MoE looping remains `method:smelt`. CED all-token recurrence remains `method:recurrent-looped-transformer`. KV-as-memory looping remains `method:molt`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:elastic-depth-looped-lm` with a mention on `task:recurrent-encoder-decoder-lm`. Distinct from ELR / SMELT / Loopback / RLT / MoLT / Gated-Loop MoE. Does **not** replace ELR.

## Gotchas & Failure Modes
- Not mixed-depth ELR. Do not treat Recurloop as an ELR drop-in.
- 2.39x FLOP efficiency includes data repetition; without repetition the paper reports 2.0x.
