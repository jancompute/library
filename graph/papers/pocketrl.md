---
id: paper:pocketrl
type: paper
title: 'PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090'
authors:
- Stephen Chung
- Wenyu Du
year: 2026
month: 11
arxiv_id: '2611.37942'
url: https://arxiv.org/abs/2611.37942
methods:
- method:pocketrl
cites:
- paper:logra
- paper:minimax-m1
- paper:scale
tags:
- rlvr
- memory
- actgra
- active
---

# PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090

## Abstract Summary
PocketRL is a memory-efficient RLVR stack that trains 7B on one RTX 5090 and 27B on four, without CPU offloading. ActGRA projects each layer's gradient and optimizer state onto a QR basis fitted to that layer's input activations. A 16-bit remainder byte keeps small updates from vanishing so train and inference share the same 16-bit weights. Distinct from LoGRA (random projections), SCALE (pretrain subspace), and CISPO (Pass@1 loss).

## Key Contributions
1. ActGRA: activation-fitted QR projection; rank 128 retains 45% of the gradient vs 7% for random.
2. Shared 16-bit train/infer weights plus a rounding remainder.
3. Open-source trainer: dualverse-ai/pocketrl.

## Empirical Highlights
7B persistent memory 113→18 GiB (−84%). MATH-500 at update 500: 79.9±0.6 vs LoGRA 77.6±0.4. Competitive 7B run <$4.71 and <8 hours on one 5090. 27B step cost −77% vs similar codebases. Does not retarget CISPO or SCALE.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.37942`
- Code: `https://github.com/dualverse-ai/pocketrl`
