---
id: paper:duet
type: paper
title: Discrete Weight Updates for Extreme Low-Bit Training without Master Weights
authors:
- Seung-gyeom Kim
- Sukmin Yun
year: 2026
month: 12
arxiv_id: '2612.18371'
url: https://arxiv.org/abs/2612.18371
methods:
- method:duet
cites:
- paper:error-diffusion
- paper:sparse-bitnet
- paper:gradcodes
- paper:scaleq-158
tags:
- ternary
- binary
- quantization
- active
---

# Discrete Weight Updates for Extreme Low-Bit Training without Master Weights

## Abstract Summary
Binary/ternary inference is cheap; training still keeps FP masters. Independent stochastic rounding at 1–2 bits has high variance. DUET matches total update magnitude, samples a transition count, and allocates those transitions by TopK.

## Key Contributions
1. Expected-magnitude-matched discrete updates without an FP master.
2. TopK allocation plus momentum reset after a transition.
3. Optimizer-state compression that does not collapse ECO-style SR.

## Empirical Highlights
Qwen3-235B-A22B ternary FT on 4×H200: 102.9 GiB/GPU, 8.8× vs STE. Qwen3 Commonsense170K avg 86.56 vs ECO 85.53 / STE 86.24. Llama-3.2-1B 10B-token QAT 52.0 vs ECO 49.7 (compressed 42.6) / DQT 41.3 / STE 52.7. Binary Llama-200M C4 val 3.0646 vs STE 3.1596. Hanyang University. README-only GitHub.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.18371`
- Project: `https://hyu-vail.github.io/DUET`
- GitHub: `https://github.com/HYU-VAIL/DUET` (README-only, `code_status: announced`)
- Models: `https://huggingface.co/HYU-VAIL`
