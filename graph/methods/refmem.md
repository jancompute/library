---
id: method:refmem
type: method
title: RefMem
category: architecture
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'dumped corpus ≫ window (RLM)'
  reason: 'RLM remains dumped-prompt offload; RefMem compresses KV inside a native window during RLVR'
  use_instead: method:rlm
- when: 'trained compaction notes inside a 20K window (MEMENTO)'
  reason: 'MEMENTO writes text notes; RefMem keeps a latent KV state'
  use_instead: method:memento
- when: 'post-train sparse attention / context ranking under a fixed budget (SAS)'
  reason: 'SAS gates attention under a fixed budget; RefMem refreshes KV at window boundaries'
  use_instead: method:sas
assumptions:
- 'Qwen3-4B-Thinking RLVR to 160k. Window-boundary KV refresh. Distinct from RLM / MEMENTO / RECAP / SAS / DMS. Code atom-llm/atom (`code_status: released`).'
last_reviewed: '2026-12-10'
papers:
- paper:refmem
recipes:
- recipe:refmem
claims:
- benchmark: 'Qwen3-4B-Thinking RLVR, six long-context benches vs full KV / DMS / text compaction'
  metric: 'accuracy gain vs original / H200 max train tokens'
  value: '+5.4 vs full +6.1 (p=0.2); DMS +3.6; text compaction −0.9; H200 479k vs 163k (3×)'
  baseline: 'full memory +6.1 / 163k'
  date: '2026-12-10'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.10052'
  notes: 'SGLang 1.7–6.2× concurrent, 2.2× throughput (791 vs 365 tok/s). Mention on task:posttrain-attention-sparsification. Does not replace RLM.'
tags:
- kv-cache
- long-context
- rlvr
- active
---

# RefMem

## Method Overview
RefMem re-scores every KV pair against the latest query when it crosses a window boundary, then keeps or drops it. The keep policy is self-distilled, then trained from RLVR under a sub-linear memory penalty. Training processes chunks and carries the compressed state with gradients.

## When to Use
- Long-context RLVR where full KV OOMs the train step and text compaction loses accuracy.

## When NOT to Use
Dumped-corpus offload remains `method:rlm`. Text compaction notes remain `method:memento`. Fixed-budget sparse attention remains `method:sas`. Behavior-distortion compaction RL remains `method:recap`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:long-context-prompt-offload` with a mention on `task:posttrain-attention-sparsification`. Distinct from RLM / MEMENTO / RECAP / SAS. Does **not** replace RLM.

## Gotchas & Failure Modes
- MRCR verbatim copy is the one task where RefMem trails full memory.
- Text compaction (MemAgent-style) is not this method.
