---
id: paper:adaopd-style-gap
type: paper
title: 'AdaOPD: Mitigating Language-Style Gap in On-Policy Distillation for Medical VLM Post-Training'
authors:
- Cheng Wan
- Chenjun Li
- Haomiao Chen
- Rachit Saluja
- Fengbei Liu
- Johannes C. Paetzold
- Qingyu Zhao
year: 2026
month: 12
arxiv_id: '2612.02892'
url: https://arxiv.org/abs/2612.02892
methods:
- method:adaopd-style-gap
cites:
- paper:adaopd
- paper:opd
- paper:gkd
tags:
- distillation
- opd
- medical-vlm
- style-gap
- active
---

# AdaOPD-Style

## Abstract Summary
Medical report teachers sit 3.05 nats/token away from the student in language style. Vanilla OPD collapses into repetition. This AdaOPD mixes OPD and SFT from the measured style gap so a Qwen3-VL-2B-Instruct student can follow UniRG-CXR-8B. Distinct slug from `paper:adaopd` (`arXiv:2612.00078`, prefix-replay of teacher histories). Distinct from OPD / GKD.

## Key Contributions
1. Measures a 3.05 nats/token language-style gap that makes standard OPD collapse on medical VLMs.
2. Mixes reverse-KL OPD with SFT as a function of that gap (tau=1 in the reported run).
3. Best 1/RadCliQ among evaluated methods on MIMIC-CXR and IU X-ray.

## Empirical Highlights
Teacher UniRG-CXR-8B, student Qwen3-VL-2B-Instruct. MIMIC-CXR 1/RadCliQ 0.931 vs OPD 0.726. 2.1h on 4xA40 vs OPD 1.8 / GKD 2.6. Code JornyWan/AdaOPD (`code_status: announced`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.02892`
- Code: `https://github.com/JornyWan/AdaOPD` (`code_status: announced`)
- Project: `https://jornywan.github.io/AdaOPD/`
