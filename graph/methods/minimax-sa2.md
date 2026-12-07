---
id: method:minimax-sa2
type: method
title: MiniMax Sparse Attention 2
category: architecture
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'post-train gated sparse attention under a fixed budget (SAS)'
  reason: 'SAS remains the gated post-train first hop; MSA2 is MiniMax-M4 native sparse attention with shared-KV MQA'
  use_instead: method:sas
- when: 'sparse attention with a one-token tail proxy (OpenAttention)'
  reason: 'OpenAttention keeps a 1-token unread-tail proxy; MSA2 is Index-Branch plus MagiSparse'
  use_instead: method:openattention
- when: 'interleaved scatter/gather static sparse attention (INTRA)'
  reason: 'INTRA is static scatter/gather; MSA2 is learned index plus lookahead'
  use_instead: method:intra
- when: 'forward-dense backward-sparse attention for long-context fine-tuning (LazyFlash)'
  reason: 'LazyFlash sparsifies the backward for FT; MSA2 is a native sparse kernel'
  use_instead: method:lazyflash
- when: 'HiSA hidden-dimension RoPE QK sparsity from scratch (not SAS gated budget)'
  reason: 'HiSA sparsifies RoPE QK from scratch; MSA2 is block-sparse MQA'
  use_instead: method:hisa-rope
- when: 'choosing the frontier MoE architecture template'
  reason: 'DeepSeek-V4 / Kimi-K3 remain the MoE pretrain co-default; MSA2 is sparse attention inside MiniMax-M4'
  use_instead: method:deepseek-v4
assumptions:
- 'Native sparse attention in MiniMax-M4, not a post-train gate on a dense checkpoint. Distinct from SAS / OpenAttention / INTRA / LazyFlash / HiSA. Code: MiniMax-AI/MiniMax-M4 (`code_status: released`).'
last_reviewed: '2026-12-07'
papers:
- paper:minimax-sa2
recipes:
- recipe:minimax-sa2
claims:
- benchmark: 'MiniMax-M4 vs MSA FP8 prefill/decode; MagiSparse KV comm'
  metric: 'TFLOP/s / KV / communication'
  value: '4.48× / 8.00× TFLOP/s vs MSA; 4× KV vs M3; MagiSparse −68.7% KV comm (+77.2% remaining inter-node)'
  baseline: 'MSA (MiniMax Sparse Attention 1) / MiniMax-M3'
  date: '2026-12-07'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.07395'
  notes: 'Used in every MiniMax-M4 attention layer. Distinct from SAS / OpenAttention / INTRA / LazyFlash / HiSA. Does not replace SAS or DeepSeek-V4.'
tags:
- sparse-attention
- architecture
- kv-cache
- active
---

# MiniMax Sparse Attention 2

## Method Overview
MSA2 is MiniMax-M4's native sparse attention: shared-KV MQA, an Index Branch that takes max-over-logits, two-layer lookahead for block selection, and MagiSparse for KV communication. It is not a post-train gate on a dense Transformer.

## When to Use
- Sparse attention inside a MiniMax-M4-style stack, or MagiSparse KV communication.

## When NOT to Use
Gated post-train budget remains `method:sas`. Tail-proxy sparsity remains `method:openattention`. Static scatter/gather remains `method:intra`. Backward-sparse FT remains `method:lazyflash`. RoPE QK from scratch remains `method:hisa-rope`. Frontier MoE architecture remains `method:deepseek-v4`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:posttrain-attention-sparsification` with a mention on `task:pretrain-moe-frontier`. Distinct from SAS / OpenAttention / INTRA / LazyFlash / HiSA. Does **not** replace SAS or DeepSeek-V4 / Kimi-K3.

## Gotchas & Failure Modes
- Do not treat MiniMax-M4 as a SAS bake-off. MSA2 is native, not a post-train selector.
- Code: github.com/MiniMax-AI/MiniMax-M4 as of 2026-12-07.
