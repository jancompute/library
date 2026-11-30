---
id: paper:opsd-incorrect-pi
type: paper
title: On-Policy Self Distillation Does Not Need Correct Privileged Information
authors:
- Gorjan Radevski
- Kiril Gashteovski
- Sascha Saralajew
- Gürkan Solmaz
- Ammar Shaker
- Carolin Lawrence
- Goran Glavaš
year: 2026
month: 11
arxiv_id: '2611.35936'
url: https://arxiv.org/abs/2611.35936
methods:
- method:vista
cites:
- paper:vista
- paper:privileged-context-drift
tags:
- opsd
- privileged-info
- gotcha
- active
---

# On-Policy Self Distillation Does Not Need Correct Privileged Information

## Abstract Summary
OPSD still helps when the privileged expert trajectory is incorrect. Qwen3-4B plus a Qwen3.6-35B-A3B expert: OPSD +1.95 text average for both correct and incorrect expert traces; SFT on correct expert traces −5.65. B×E✓ OPSD +11.8 vs SFT +5.3. VL: incorrect +2.98 vs correct +3.69. Complements privileged-context-drift and privileged-pi-effectiveness. Does not retarget VISTA.

## Key Contributions
1. Incorrect privileged traces remain a useful OPSD teacher.
2. SFT on correct expert traces can drop average while OPSD does not.
3. No public GitHub as of 2026-11-30.

## Empirical Highlights
Text: OPSD +1.95 on both correct and incorrect expert trajectories. SFT on correct −5.65. B×E✓ OPSD +11.8 vs SFT +5.3. VL incorrect +2.98 vs correct +3.69.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.35936`
- Code: `none found (`code_status: none`).`
