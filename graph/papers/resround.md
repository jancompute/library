---
id: paper:resround
type: paper
title: 'ResRound: Improving Native NVFP4 Training via Sparse Activation Residuals and Activation-Aware Weight Rounding'
authors:
- LuHan Zhang
- Xinrui Yang
- Shaohuai Shi
year: 2026
month: 12
arxiv_id: '2612.11732'
url: https://arxiv.org/abs/2612.11732
methods:
- method:resround
cites:
- paper:quartet-ii
- paper:mxfp4-mi355x
- paper:nvfp4-pretrain-recipe
- paper:flamia
tags:
- quantization
- nvfp4
- pretraining
- active
---

# ResRound

## Abstract Summary
Native NVFP4 training still trails BF16 at a matched token budget. Operand-level ablations isolate forward activation and weight quantization as the residual. ResRound restores large mean-centered activation outliers as a sparse BF16 residual (SAR), then uses sampled quantized activations to pick E2M1 up/down rounding while keeping native NVFP4 scales (AWR). A fused kernel folds residual selection, quantization, sparse BF16 correction, and NVFP4 GEMM into one op; the backward graph is unchanged.

## Key Contributions
1. Sparse activation residuals that restore two-sided outliers in BF16 without dropping native NVFP4 GEMM.
2. Activation-aware weight rounding that does not retune hardware scales.
3. Fused Blackwell kernel that keeps TE-NVFP4-level throughput.

## Empirical Highlights
GPT-2 345M / Llama 1.24B recover 30.7% / 40.0% of the TE-NVFP4 vs BF16 final-5% mean validation-loss gap. Llama 2 7B / Llama 3.1 8B: 1.33× / 1.30× BF16 throughput while preserving 96.6% / 96.3% of TE-NVFP4. Code: github.com/lhn-zhng/ResRound.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.11732`
- Code: `https://github.com/lhn-zhng/ResRound`
