---
id: paper:treeopsd-replication
type: paper
title: 'TreeOPSD Replication: Posterior Self-Distillation vs Clipped TreePO'
authors:
- Stephen J. Ronan
year: 2026
month: 11
arxiv_id: '2611.35156'
url: https://arxiv.org/abs/2611.35156
methods:
- method:treeopsd
cites:
- paper:treeopsd
- paper:canopy
tags:
- treeopsd
- replication
- gotcha
- active
---

# TreeOPSD Replication: Posterior Self-Distillation vs Clipped TreePO

## Abstract Summary
Preregistered replication of TreeOPSD. Versus unclipped TreePO: QA +3.76 [+2.81, +4.76], BrowseComp-Plus +3.45, but seed CIs include 0; M1 inactivity fired (posterior term 1.05% < 2%). Versus clipped TreePO: BC+ +0.08 [−1.24, +1.41]. Unclipped TreePO destabilizes. Gotcha on `method:treeopsd`. Does not retarget CANOPY.

## Key Contributions
1. The original TreeOPSD vs unclipped TreePO gap is directionally replicated with seed noise.
2. Against a clipped TreePO host the posterior term is inactive.
3. Do not treat TreeOPSD as a CANOPY replacement.

## Empirical Highlights
QA +3.76 vs unclipped TreePO; BC+ +3.45 with seed CIs including 0. Posterior term 1.05% of the update. vs clipped TreePO BC+ +0.08. No public GitHub as of 2026-11-30.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.35156`
- Code: `none found (`code_status: none`).`
