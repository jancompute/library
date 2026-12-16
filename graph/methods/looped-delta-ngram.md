---
id: method:looped-delta-ngram
type: method
title: Looped Delta N-gram
category: agent-memory
status: active
sota_for: []
supersedes: []
do_not_use_for:
  - when: write-time ACE playbook
    reason: ACE remains the write-time playbook hop; this is a frozen-backbone N-gram table with recite-then-answer readout
    use_instead: method:ace
  - when: shared n-gram tables with layer-wise rescale (Chorus)
    reason: Chorus is a pretrain architecture; Looped Delta N-gram is a frozen-weight memory write
    use_instead: method:chorus
assumptions:
  - Backbone weights stay frozen; writes are forward-only into a sparse 1–3-gram table.
  - Recitation is allowed at question time; evidence is not in the prompt.
  - Overwrite budget B is set; Bucket-Delta is preferred when many writes hit the same rows.
last_reviewed: '2026-12-16'
papers:
  - paper:looped-delta-ngram
recipes:
  - recipe:looped-delta-ngram
claims:
  - benchmark: Frozen Qwen3-8B memory questions
    metric: answered / 1307
    value: 499
    baseline: closed-book 21 / full-context 916 (53.4% of full-context memory gain)
    date: '2026-12-16'
    verified: true
    evidence_level: preprint
    source_url: https://arxiv.org/abs/2612.24932
    notes: 'Recitation +17.5pp vs direct readout. bAbI QA2 66.7% vs 40.0% full context. Drift 0.0037 nats/token, 2.16% flips. Bucket-Delta 95.8% vs Mean-Slot 25.0% at 16-round overwrite. Qwen3.8-Flash-Next native table 38→135/1307 (9.1% of 1065 net full-context gain).'
tags:
  - agent-memory
  - n-gram
---

# Looped Delta N-gram

## Method Overview
A frozen backbone encodes evidence in 128-token blocks and writes bounded vectors into normalized 1–3-gram rows under a frequency-scaled radial cap and a frequency-priced quadratic program with budget B. At question time, recite-then-answer generates tokens that address the table before decoder layer 2, pulling stored continuations into the residual stream. Distinct from Chorus (pretrain n-gram tables with gradients).

## When to Use
- When you must absorb facts at use time without touching backbone weights.
- When write-time phrasing will not match the question and you can afford a recitation pass.
- When overwrite collisions are the failure mode (prefer Bucket-Delta).

## When NOT to Use
- Write-time ACE playbook → `method:ace`.
- Pretrain shared n-gram tables → `method:chorus`.
- Dumped corpus ≫ window → `task:long-context-prompt-offload`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does not replace ACE. Sibling of Chorus only at the n-gram table, not the training recipe.

## Gotchas
- Code announced, 0 stars as of 2026-12-16.
- Native Qwen3.8-Flash-Next table recovers only 9.1% of the full-context memory gain and shows above-line drift (0.0211 / 5.89%).
- Natural-text HotpotQA / LoCoMo / 35k-write chain remain a documented failure boundary.
