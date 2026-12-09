---
id: paper:peft-scale-placement
type: paper
title: 'What Actually Matters in Parameter-Efficient Fine-Tuning? Scale and Placement Dominate Method and Precision Under a Consumer-GPU Budget'
authors:
- Kanak Anil Malpani
year: 2026
month: 12
arxiv_id: '2612.11733'
url: https://arxiv.org/abs/2612.11733
methods:
- method:lr-matters-lora
cites:
- paper:lr-matters-lora
- paper:lora-task-format
- paper:lora-rlvr-rank-collapse
tags:
- peft
- lora
- gotcha
---

# What Actually Matters in Parameter-Efficient Fine-Tuning?

## Abstract Summary
Under one consumer-GPU budget, six PEFT methods × three bases × two math benches (54 runs, three seeds, Holm–Bonferroni) show that base-model scale and adapter placement dominate method and precision. Method ordering is identical across models (Kendall τ=1.0) but sub-point gaps resolve only at 7B/8B. Complements `paper:lora-task-format`. Library default remains vanilla LoRA + rsLoRA + LR sweep, not DoRA.

## Key Contributions
1. Cross-product of scale, placement, method, rank, and precision under a matched consumer-GPU budget.
2. VRAM-normalized return: scale 3.56 points/GB vs precision 0.29 (12.5×).
3. Adaptation substitutes for scale only when inference cost, not training memory, binds.

## Empirical Highlights
GSM8K effect sizes: scale +12.10 (1.5B→7B at 4-bit), placement +5.80 (attention-only→all-linear), method +2.20 (LoRA→PiSSA), rank +1.70 (r=16→64), precision +0.80 (4-bit→BF16). Adapted 1.5B 71.40±0.27 beats unadapted 7B 68.50±0.42 (p=0.001) but loses to adapted 7B by 11.90 and to 4-bit 7B adaptation by 9.10 at equal memory. Analysis scripts as arXiv ancillary files. Does not retarget `method:lr-matters-lora`.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.11733`
- Code: arXiv ancillary analysis scripts (`code_status: announced`)
