---
id: paper:refmem
type: paper
title: Training at Long Context via an Adaptive-Size Refreshable Memory
authors:
- Farid Adilazuarda
- Piotr Nawrot
- Edoardo M. Ponti
year: 2026
month: 12
arxiv_id: '2612.10052'
url: https://arxiv.org/abs/2612.10052
methods:
- method:refmem
cites:
- paper:rlm
- paper:memento
- paper:recap
- paper:sas
tags:
- kv-cache
- long-context
- rlvr
- active
---

# RefMem

## Abstract Summary
Every key–value pair is re-assessed against the latest query, per layer and head, each time it crosses a window boundary. The KV cache becomes an adaptive-size recurrent state: self-distill the keep/evict policy, then train it from RLVR rewards under a sub-linear memory penalty. Sequences are processed chunk by chunk with gradients through the carried memory.

## Key Contributions
1. Window-boundary refresh of KV (not one-shot eviction, not per-step re-score of the whole cache).
2. Same recurrence in RLVR train and SGLang serve.
3. Code `atom-llm/atom`.

## Empirical Highlights
Qwen3-4B-Thinking RLVR on prompts to 160k: +5.4 vs full memory +6.1 (p=0.2) on six long-context benches; DMS +3.6; text compaction −0.9. H200 train 479k vs 163k (3×); SGLang 1.7–6.2× concurrent, 2.2× throughput (791 vs 365 tok/s). Edinburgh / Imperial.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.10052`
- Code: `https://github.com/atom-llm/atom`
