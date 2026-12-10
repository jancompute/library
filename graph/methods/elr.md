---
id: method:elr
type: method
title: ELR (Elastic Latent Recurrence)
category: architecture
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'expert-tied 700B SFT looping (MiMiMo; not mixed-depth ELR)'
  reason: 'ELR remains mixed-depth elastic recurrence; MiMiMo shares experts of a 22-layer self-decoder at 700B SFT'
  use_instead: method:mimimo
- when: 'gated RMS-rescaled feedback + two-stream multiplexing / depth+token superposition (Recurloop; not mixed-depth ELR)'
  reason: 'ELR remains mixed-depth elastic recurrence; Recurloop is gated RMS-rescaled feedback plus two-stream multiplexing'
  use_instead: method:recurloop
- when: 'KV-as-memory looping / U-MoLT encoder-decoder readout (MoLT; not mixed-depth ELR)'
  reason: 'ELR remains mixed-depth elastic recurrence; MoLT is KV-as-memory CED readout'
  use_instead: method:molt
- when: 'gated Core looped MoE plus extra experts (Gated-Loop MoE; not mixed-depth ELR)'
  reason: 'ELR remains mixed-depth elastic recurrence; Gated-Loop MoE shares a Core and adds extra experts'
  use_instead: method:gated-loop-moe
- when: 'residual looped pretrain / Loopback Transformer (not mixed-depth ELR)'
  reason: 'ELR remains mixed-depth elastic recurrence; Loopback stores residual updates'
  use_instead: method:loopback-transformer
- when: 'fold N teacher layers into a shared loop then FKL+CE (Concertina; not mixed-depth ELR)'
  reason: 'ELR remains mixed-depth from scratch; Concertina folds an existing teacher'
  use_instead: method:concertina
- when: 'nGPT looped 4B with difficulty-aware loop curriculum (Dory)'
  reason: 'ELR remains mixed-depth elastic recurrence; Dory is an nGPT looped 4B recipe'
  use_instead: method:dory
- when: 'train all depths as a candidate set (Best-of-Depth)'
  reason: 'ELR remains mixed-depth elastic recurrence; Best-of-Depth trains a depth candidate set'
  use_instead: method:best-of-depth
- when: 'FLOP-matched dense looped pretrain via progressive depth copy (UpLoop)'
  reason: 'ELR remains mixed-depth elastic recurrence; UpLoop is a FLOP-matched dense upcycling schedule'
  use_instead: method:uploop
- when: 'post-train loops on a finished checkpoint (no-free-loop)'
  reason: 'Gotcha: loops added after pretrain pay only at 0.8B; does not retarget ELR'
  use_instead: paper:no-free-loop
- when: Huginn-style dense fixed-point looping with terminal KV sharing
  reason: ELR is mixed-depth elastic recurrence, not Huginn depth-prior looping
  use_instead: method:looped-models-done-right
- when: compute-matched MoE looping of middle layers (FLOPs/params/KV matched)
  reason: SMELT loops MoE layers under a matched budget; ELR varies loop count at
    train and decode
  use_instead: method:smelt
- when: experimental CED all-token recurrence with no measured results
  reason: RLT remains the CED-recurrence experimental hop
  use_instead: method:recurrent-looped-transformer
assumptions:
- Looped LM (dense 4B or MoE 30B-A3B in the paper). Mixed loop counts per optimizer
  update. Can convert a pretrained unlooped checkpoint late.
- No public code as of 2026-10-13.
last_reviewed: '2026-12-10'
papers:
- paper:mimimo
- paper:molt
- paper:gated-loop-moe
- paper:no-free-loop
- paper:elr
recipes:
- recipe:elr
claims:
- benchmark: 4B dense / 30B-A3B MoE, 10-task avg vs matched unlooped baseline
  metric: score delta at 1 loop / 4 loops
  value: 4B −0.52 / +7.25; 30B-A3B +1.04 / +4.75
  baseline: matched-FLOPs unlooped baseline; Huginn-style / SMELT looping not the
    paper bake-off
  date: '2026-10-13'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2610.12582
  notes: Koi-4B AAII ~18 at 1 loop (Qwen3.5-4B class), 29 at 4 loops. Does not retarget
    SMELT or Looped Models Done Right.
tags:
- pretraining
- looped-lm
- elr
- active
---

# ELR (Elastic Latent Recurrence)

## Method Overview
One shared looped block with a gated state update and a learned step size. Each optimizer step mixes several loop counts. Loop index and remaining budget condition the block. Decode can pick 1–K loops. MoE reuses the first-loop router; KV is last-loop-only.

## When to Use
- Train or convert a looped LM that must serve several depths from one checkpoint, including a late mixed-depth conversion.

## When NOT to Use
Huginn-style fixed-point looping → `method:looped-models-done-right`. Compute-matched MoE layer looping → `method:smelt`. CED all-token recurrence → `method:recurrent-looped-transformer`.

## Relation to Existing SOTA
Active first hop on `task:elastic-depth-looped-lm` (`sota_for: []`). Does **not** replace Looped Models Done Right or SMELT.

## Gotchas & Failure Modes
- **code: none** as of 2026-10-13.
- One-loop 4B dense is slightly below the matched unlooped baseline (−0.52). Gains appear at higher loop counts.
- First-loop MoE route reuse is a speed trick, not a quality claim versus SMELT.
