---
id: paper:minimax-sa2
type: paper
title: 'MiniMax Sparse Attention 2'
authors:
- Xunhao Lai
- Vito Zhang
- Yufeng Yang
- Weiqi Xu
- Xiaoyu He
- Xiaolong Li
- Yanxi Wu
- Haichao Zhu
- Qingliang Zhang
- Da Chen
- Zihang Ma
- Xingyi Han
- Yulong Ao
- Songquan Zhu
- Jinkai Hu
- Zhaowu Pan
- Zekun Li
- Jiayao Li
- Ziyao Ren
- Simin Xiong
- Jingkai Zhou
- Haohai Sun
- Pengyu Zhao
year: 2026
month: 12
arxiv_id: '2612.07395'
url: https://arxiv.org/abs/2612.07395
methods:
- method:minimax-sa2
cites:
- paper:sas
- paper:hisa-rope
- paper:intra
- paper:openattention
- paper:deepseek-v4
tags:
- sparse-attention
- architecture
- kv-cache
- active
---

# MiniMax Sparse Attention 2

## Abstract Summary
MiniMax Sparse Attention 2 (MSA2) is shared-KV MQA plus an Index Branch (max-over-logits) plus two-layer lookahead plus MagiSparse communication. It is the attention used in every MiniMax-M4 layer. Distinct from SAS / OpenAttention / INTRA / LazyFlash / HiSA.

## Key Contributions
1. Shared-KV MQA sparse attention with an Index Branch that pools over logits.
2. Two-layer lookahead for block selection.
3. MagiSparse cuts KV communication.

## Empirical Highlights
MiniMax-M4 uses MSA2 in every attention layer; 4× KV vs M3. 4.48× / 8.00× TFLOP/s vs MSA in FP8 prefill / decode. MagiSparse −68.7% KV communication (+77.2% remaining inter-node). Code: github.com/MiniMax-AI/MiniMax-M4 (`code_status: released`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.07395`
- Code: `https://github.com/MiniMax-AI/MiniMax-M4`
