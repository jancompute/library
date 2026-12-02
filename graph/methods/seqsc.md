---
id: method:seqsc
type: method
title: SeqSC
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'FP4 RL train-side vs rollout-side quantization mismatch (TRACE / TRIAGE default)'
  reason: 'TRACE/TRIAGE remain that dual-active first hop; SeqSC is sequence-level score centering on GSPO/TOPR/Seq-TIS'
  use_instead: method:trace
- when: 'MoE/VL RLVR loss (SAPO default)'
  reason: 'SAPO remains that first hop; SeqSC is a centering plug-in on sequence-level hosts'
  use_instead: method:sapo
- when: 'reverse-KL score centering for async/off-policy IS (RSC)'
  reason: 'RSC is reverse-KL token-level centering; SeqSC is optional-stopping sequence-level centering'
  use_instead: method:rsc
- when: 'refresh vs reweight for lag vs engine discrepancy (Grace)'
  reason: 'Grace decides refresh vs truncate from leak; SeqSC is a drop-in centering term'
  use_instead: method:grace
- when: 'baselines and score centering under regularized importance sampling'
  reason: 'That gotcha is token vs sequence IS theory; SeqSC is a sequence-level trainer'
  use_instead: paper:score-centering-pg
assumptions:
- 'Sequence-level host (Seq-TIS / GSPO / TOPR). Optional stopping on a mean-one running ratio. Distinct from token-level SC / RSC / Grace / TRACE. No public GitHub as of 2026-12-02.'
last_reviewed: '2026-12-02'
papers:
- paper:seqsc
recipes:
- recipe:seqsc
claims:
- benchmark: 'fifteen mismatch settings, Seq-TIS / GSPO / TOPR vs token-level SC'
  metric: 'mean evaluation accuracy gain over SC'
  value: '+14.6 / +12.7 / +6.6'
  baseline: 'token-level score centering on the same sequence-level host'
  date: '2026-12-02'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.02448'
  notes: 'TOPR + SeqSC highest overall 73.4%. Qwen3-30B-A3B no routing replay GSPO + SeqSC 54.8%; matches GSPO + SC in 55% of steps. Zero collapses 4B–30B. Distinct from RSC / Grace / TRACE. No public code.'
tags:
- rlvr
- score-centering
- sequence-level
- mismatch
- active
---

# SeqSC

## Method Overview
SeqSC cancels drift for sequence-level RL by subtracting each token's expected weighted score. It tracks a mean-one running ratio and stops updating at the first prefix that leaves the host bound, so expected weights stay closed-form. Stop-and-mask is the GSPO map; stop-and-clip is the Seq-TIS / TOPR map.

## When to Use
- Sequence-level RL (GSPO / Seq-TIS / TOPR) under quantized, noisy, or stale samplers, including MoE without routing replay.

## When NOT to Use
FP4 dual-active first hop remains TRACE / TRIAGE. MoE/VL loss remains SAPO. Token-level reverse-KL centering remains RSC. Refresh-vs-reweight remains Grace.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:fp4-rl-train-rollout-alignment` with mentions on `task:math-code-rl-moe` / `task:math-code-rl-dense` / `task:agentic-async-rl`. Distinct from token-level SC / RSC / Grace / TRACE. Does **not** replace TRACE, TRIAGE, SAPO, CISPO, RSC, or Grace. Does **not** supersede `paper:score-centering-pg`.

## Gotchas & Failure Modes
- Token-level SC on GSPO / TOPR still collapses (73% / 20% under mild weight noise on Qwen3-0.6B).
- GSPO needs prefix band widening (\(z=1\)); \(z=0\) stops prefixes too early.
- No public train code as of 2026-12-02.
