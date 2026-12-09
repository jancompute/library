---
id: method:resround
type: method
title: ResRound
category: quantization
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'native FP4 forward/backward hardware training from scratch'
  reason: 'Quartet-II remains the NVFP4 hardware default; ResRound is a native-NVFP4 residual+rounding plug-in on Transformer Engine'
  use_instead: method:quartet-ii
- when: 'hardware-legal FP4 PTQ codes/scales (CHALICE; not native FP4 training / not DualQuant / not ResCom / not SoScale)'
  reason: 'CHALICE is PTQ of codes and scales; ResRound trains natively in NVFP4'
  use_instead: method:chalice
- when: 'activation-residual compensation for W+A PTQ (ResCom; not native FP4 training)'
  reason: 'ResCom is W+A PTQ residual compensation; ResRound is train-time sparse activation residuals'
  use_instead: method:rescom
- when: 'MXFP4 MoE LLM train recipe that closes the gap to BF16 (ALTO)'
  reason: 'ALTO is an MXFP4 MoE recipe; ResRound is NVFP4 SAR+AWR on dense Transformer Engine'
  use_instead: method:alto-mxfp4
assumptions:
- 'Native NVFP4 training on Transformer Engine. Sparse activation residuals plus activation-aware E2M1 rounding. Distinct from Quartet-II / DualQuant / ResCom / SoScale / CHALICE. Code: lhn-zhng/ResRound (`code_status: released`).'
last_reviewed: '2026-12-09'
papers:
- paper:resround
recipes:
- recipe:resround
claims:
- benchmark: 'GPT-2 345M / Llama 1.24B native NVFP4 vs TE-NVFP4 / BF16'
  metric: 'final-5% mean validation-loss gap recovered vs TE-NVFP4'
  value: '30.7% / 40.0% of TE-NVFP4 vs BF16 gap'
  baseline: 'TE-NVFP4 residual vs BF16'
  date: '2026-12-09'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.11732'
  notes: 'SAR restores two-sided outliers in BF16; AWR picks E2M1 rounding from sampled quantized activations. Distinct from Quartet-II / DualQuant / ResCom / SoScale / CHALICE. Code lhn-zhng/ResRound.'
- benchmark: 'Llama 2 7B / Llama 3.1 8B native NVFP4 throughput'
  metric: 'throughput vs BF16 / fraction of TE-NVFP4'
  value: '1.33× / 1.30× BF16; 96.6% / 96.3% of TE-NVFP4'
  baseline: 'BF16 and TE-NVFP4'
  date: '2026-12-09'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.11732'
  notes: 'Fused kernel folds residual selection, quantization, sparse BF16 correction, and NVFP4 GEMM. Backward graph unchanged.'
tags:
- nvfp4
- quantization
- pretraining
- active
---

# ResRound

## Method Overview
ResRound restores large mean-centered activation outliers as a sparse BF16 residual (SAR), then uses sampled quantized activations to pick E2M1 up/down rounding while keeping native NVFP4 scales (AWR). A fused kernel keeps TE-NVFP4-level throughput.

## When to Use
- Native NVFP4 training when Transformer Engine's residual vs BF16 is the bottleneck, not PTQ.

## When NOT to Use
Native FP4 default remains `method:quartet-ii`. Hardware-legal PTQ remains `method:chalice`. Residual PTQ compensation remains `method:rescom`. MXFP4 MoE remains `method:alto-mxfp4`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:fp4-hardware-training`. Distinct from Quartet-II / DualQuant / ResCom / SoScale / CHALICE. Does **not** replace Quartet-II.

## Gotchas & Failure Modes
- This is native NVFP4 training, not PTQ. Do not retarget Quartet-II.
- Code: github.com/lhn-zhng/ResRound as of 2026-12-09.
