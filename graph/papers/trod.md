---
id: paper:trod
type: paper
title: Time-Reversal On-Policy Distillation for Video LLMs
authors:
- Samyak Jha
- Harshvardhan Saini
- Junho Kim
- James M. Rehg
year: 2026
month: 12
arxiv_id: '2612.01875'
url: https://arxiv.org/abs/2612.01875
methods:
- method:trod
cites:
- paper:opd
- paper:orarl
- paper:physopsd
tags:
- distillation
- video-mllm
- opd
- active
---

# Time-Reversal On-Policy Distillation for Video LLMs

## Abstract Summary
TROD uses a video and its exact reversal as counterfactual supervision. The student pulls toward the frozen teacher on matching temporal order and pushes away on reverse order. No directional labels. Distinct from OPD, PhysOPSD, OraRL, CV-OPD, and Where-OPD.

## Key Contributions
1. Time-reversal as unlabeled counterfactual for Video-LLM OPD.
2. Pull on matching order, push on reverse, sharing direction-invariant mass.
3. Linear probe 72% vs native readout 55% on RTime; TROD expresses the already-encoded direction.

## Empirical Highlights
Qwen2.5-VL-7B eight-measure avg 47.8→51.7; SFT teacher 52.5; ArrowRL 52.1→54.5 with TROD. No public GitHub (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.01875`
- Code: `none found (`code_status: none`).`
