---
id: paper:muon-logo
type: paper
title: 'Muon-LoGo: Local Orthogonalization with On-Demand Global Corrections'
authors:
- Jiarun Shen
- Xiao Li
year: 2026
month: 11
arxiv_id: '2611.39929'
url: https://arxiv.org/abs/2611.39929
methods:
- method:muon-logo
cites:
- paper:muon2
- paper:polar-switch
- paper:energycal
tags:
- muon
- optimizer
- moe
- eacl-2027
- active
---

# Muon-LoGo

## Abstract Summary
Full distributed Muon ortho communicates the whole sharded matrix; blockwise Muon drops cross-shard structure that MoE routing needs. Muon-LoGo pays full ortho only when the calibrated CV of shard spectral norms exceeds a threshold. EACL 2027 Findings. Distinct from Muon2, Polar Switch, and EnergyCal.

## Key Contributions
1. Per-matrix switch between blockwise and full orthogonalization.
2. Norm control / endpoint recovery / communication accounting.
3. 0.4B dense and MoE experiments.

## Empirical Highlights
MoE val loss within 0.5% of Full Muon with 65.0% less full-ortho communication. Code `https://github.com/shenjiarun/Megatron-LM/tree/adaptivemuon` (`code_status: released`). Paper URL shenjiarun-2026/Megatron-LM redirects.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.39929`
- Code: `https://github.com/shenjiarun/Megatron-LM/tree/adaptivemuon`
