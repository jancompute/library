---
id: paper:artrl
type: paper
title: 'ArtRL: Adaptively Rewriting Tasks Online for Agentic RL'
authors:
- Yichuan Wang
- Zhifei Li
- Fangzhou Zhao
- Jiacheng Zhu
- Shuhua Yu
- Tianyu Liu
- Davide Italiano
- Ravi Netravali
- Tri Dao
- Alex Dimakis
- Ion Stoica
- Matei Zaharia
- Joseph E. Gonzalez
year: 2026
month: 12
arxiv_id: '2612.21970'
url: https://arxiv.org/abs/2612.21970
methods:
- method:artrl
cites:
- paper:tmin
- paper:codemidas
- paper:rte
- paper:canopy
tags:
- agentic
- rl
- curriculum
- active
---

# ArtRL: Adaptively Rewriting Tasks Online for Agentic RL

## Abstract Summary
Fixed agentic RL tasks go silent as the policy masters some and never solves others. ArtRL rewrites a silent task online from traces: instruction, environment, reference, and verifier. Trace-guided rewriting plus rewrite memory plus verifier repair keep the new task on-skill and correctly graded.

## Key Contributions
1. Online task rewrite as the RL curriculum, not a static pool or offline filter.
2. Trace-guided rewriter with memory of past rewrites.
3. Code at `facebookresearch/ArtRL`.

## Empirical Highlights
Qwen3.5-9B RL-only on 1235 CalibForge seeds: Terminal-Bench 2.1 22.2%→40.2% vs fixed-task RL 31.0% / Tmax-9B 26.5% on 15K. 35B-A3B 31.7→46.1 vs 39.6. 122B-A10B 42.9→56.0 vs 50.8. UC Berkeley / Princeton / NVIDIA / UT Austin / Databricks.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.21970`
- Code: `https://github.com/facebookresearch/ArtRL`
