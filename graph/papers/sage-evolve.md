---
id: paper:sage-evolve
type: paper
title: 'Sage Evolve: A Self-Evolving Framework Driven by Blackbox Dynamic Observation'
authors:
- InternLM
year: 2026
month: 12
arxiv_id: '2612.24800'
url: https://arxiv.org/abs/2612.24800
methods:
- method:sage-evolve
cites:
- paper:neohorse-1
- paper:j-zero
- paper:aide2
tags:
- rsi
- post-training
- active
---

# Sage Evolve

## Abstract Summary
Autonomous post-training overfits static tests. Sage Evolve pairs a seven-stage SFT-first RSI loop with Sage Atlas, a blackbox capability-matrix evaluator that returns only cell-level aggregates and walls off items, recipes, and rubrics. Distinct from NeoHorse-1 routing-guided OPD.

## Key Contributions
1. Dual loop: model optimization plus independent blackbox observation.
2. Experiment tree, admission gates, and cross-round harness evolution.
3. Code announced at `InternLM/Sage-Evolve`.

## Empirical Highlights
Sage-Evolve-35B-A3B vs Qwen3.5-35B-A3B / Base: LongBench v2 66.00 vs 58.05 / 52.09; RULER 128K 97.78 vs 97.50 / 87.70; MRCR v2 256K 95.84 vs 39.32 / 12.92; IFBench 84.20 vs 66.66 / 46.06; LiveCodeBench v6 86.86 vs Base 69.14. Atlas three-domain macro 69.94 vs Base 36.03 (+33.91). 24 autonomous iterations.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.24800`
- Code: announced `https://github.com/InternLM/Sage-Evolve` (`code_status: announced`)
