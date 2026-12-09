---
id: paper:blade
type: paper
title: 'BLADE: Block-Level Adaptive Mask Discovery with Error Compensation'
authors:
- Mohammad Mozaffari
- Mahyar Najibi
year: 2026
month: 12
arxiv_id: '2612.12170'
url: https://arxiv.org/abs/2612.12170
methods:
- method:blade
cites:
- paper:sparsity-24-vs-quant
- paper:gradcodes
tags:
- sparsity
- n-m
- compression
- active
---

# BLADE

## Abstract Summary
Hardware N:M masks are either cheap (one-shot) or good (end-to-end MaskLLM). BLADE recasts whole-model N:M as a sequence of block-local solves: each block trains against the dense model's outputs on already-compressed upstream activations, then Gumbel-softmax searches per-group keep-patterns and re-optimizes surviving weights under the frozen mask. Only Lion transfers for the mask stage; one config, tuned on a single block of the smallest model, is reused.

## Key Contributions
1. Block-local N:M mask discovery with upstream error compensation.
2. Lion-only mask-stage optimizer that transfers across blocks and models.
3. 4:8 learned masks where MaskLLM OOMs.

## Empirical Highlights
Matches MaskLLM 2:4 at ~26× less GPU memory / 49× fewer GPU-h (25.9 vs 1280 A100-h on LLaMA-2-7B). At 4:8, +2.0–3.5 pp vs the strongest baseline; 4:8 models beat MaskLLM 2:4. Reasoning Qwen3-0.6B / 4B / GPT-OSS-20B 4:8 MLP retains 78 / 85 / 92% of dense thinking-mode vs 59 / 81 / 88% one-shot. Pair with `paper:sparsity-24-vs-quant` (2:4 is the worse next step if a lower precision exists). No public GitHub.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.12170`
- Code: none found
