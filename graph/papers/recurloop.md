---
id: paper:recurloop
type: paper
title: 'Recurloop Transformer: Superposition Across Depth and Tokens'
authors:
- Wenjun Feng
- Yifei Shen
- Hao Liu
- Jinbo Sun
- Haoxiang Guan
- Guang Liang
- Xiaoqian Cheng
- Zhouchen Lin
- Bin Shao
- Jiyan He
year: 2026
month: 12
arxiv_id: '2612.03907'
url: https://arxiv.org/abs/2612.03907
methods:
- method:recurloop
cites:
- paper:elr
- paper:loopback-transformer
- paper:molt
- paper:gated-loop-moe
- paper:recurrent-looped-transformer
tags:
- looped-lm
- architecture
- pretraining
- active
---

# Recurloop

## Abstract Summary
Recurloop superposes computation across depth and tokens with gated RMS-rescaled feedback, asymmetric two-stream multiplexing, and periodic multi-pass. Distinct from mixed-depth ELR / SMELT middle-layer looping / Loopback residual stores / RLT CED all-token recurrence / MoLT KV-as-memory / Gated-Loop MoE.

## Key Contributions
1. Gated RMS-rescaled feedback so looped depth stays stable at 113M-1.3B.
2. Asymmetric two-stream multiplexing plus Parallel KV (87-93% single-pass decode).
3. Periodic multi-pass; up to 2.39x FLOP efficiency (2.0x without data repetition).

## Empirical Highlights
113M-1.3B. Up to 2.39x FLOP efficiency (2.0x without data repetition). 1.64x-1.85x H100 train speedups. 1.3B beats Qwen3.5-2B-Base on ten-task mean and all four math/coding benches. Parallel KV +7.6 at 1.3B, 87-93% single-pass decode. Code zgcagi/Recurloop (`code_status: released`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.03907`
- Code: `https://github.com/zgcagi/Recurloop` (`code_status: released`)
- Weights: `https://huggingface.co/collections/zgcagi/recurloop`
