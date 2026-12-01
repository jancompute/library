---
id: paper:muon-wins
type: paper
title: 'When and Why Muon Wins: A Complexity-Theoretic Separation from SGD'
authors:
- Hongyi Tao
- Dingzhi Yu
- Difan Zou
- Lijun Zhang
year: 2026
month: 11
arxiv_id: '2611.41906'
url: https://arxiv.org/abs/2611.41906
methods:
- method:muon2
cites:
- paper:muon2
tags:
- muon
- optimizer
- theory
- gotcha
- active
---

# When and Why Muon Wins

## Abstract Summary
Under Euclidean smoothness SGD is minimax optimal, so Muon cannot win in that model. Under operator-norm smoothness, nuclear-norm stationarity, and covariance bounded by Σ², Muon has dimension-free matching bounds while SGD/SGDM pay Θ(m)–Θ(m²) depending on spectral concentration χ(Σ). LLM layers are concentrated; CNN layers are nearly isotropic and the gap vanishes. Does not retarget Muon2.

## Key Contributions
1. Operator/nuclear-norm complexity model where Muon separates from SGD.
2. χ(Σ) spectral-concentration factor.
3. CNN vs LLM confirmation up to 7B.

## Empirical Highlights
LLM layers show strong spectral noise concentration where Muon accelerates pretraining; CNN layers remain nearly isotropic. Complements `paper:muon-structured-noise`. No public GitHub as of 2026-12-01.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.41906`
- Code: `none found (`code_status: none`).`
