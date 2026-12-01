---
id: paper:lookaheadopd
type: paper
title: 'LookAheadOPD: Progress-Guided On-Policy Distillation for Agentic Tasks'
authors:
- Haojun Shi
- Arman Cohan
year: 2026
month: 11
arxiv_id: '2611.38242'
url: https://arxiv.org/abs/2611.38242
methods:
- method:lookaheadopd
cites:
- paper:opd
- paper:pivotopd
- paper:care-opd
- paper:state-opd
tags:
- opd
- agent
- active
---

# LookAheadOPD

## Abstract Summary
Teacher preferred actions are not always better downstream progress. LookAheadOPD finds env-action disagreements, looks a short horizon along both continuations, and reweights OPD. Distinct from Δ-OPD (answer-readiness), PivotOPD, CARE-OPD, and State-OPD.

## Key Contributions
1. Disagreement-gated short-horizon lookahead.
2. Progress-weighted distillation.
3. ALFWorld / ScienceWorld / WebShop bake-off.

## Empirical Highlights
Beats existing OPD baselines in most configs; 4B student outperforms its 30B teacher. No public GitHub as of 2026-12-01 (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.38242`
- Code: `none found (`code_status: none`).`
