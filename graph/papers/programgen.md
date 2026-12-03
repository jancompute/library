---
id: paper:programgen
type: paper
title: 'ProgramGen: Scalable Environment Construction for Long-Horizon Coding Agents'
authors:
- Conghao Xiong
- Chaofan Tao
- Jierun Chen
- Yuxin Jiang
- Ruoyu Wang
- Sidi Yang
- Xiao-Hui Li
- Lifeng Shang
- Hao Chen
- Joseph J. Y. Sung
- Haoli Bai
- Irwin King
year: 2026
month: 12
arxiv_id: '2612.03336'
url: https://arxiv.org/abs/2612.03336
methods:
- method:programgen
cites:
- paper:codemidas
- paper:programgym
- paper:terminalhorizon
tags:
- coding-agent
- env-construction
- long-horizon
- active
---

# ProgramGen

## Abstract Summary
ProgramGen builds long-horizon coding-agent environments from real repositories in two directions: forward (spec to repo, hidden tests) and reverse (black-box tests, no source). 2,585 trajectories. Distinct from CodeMidas source-only factory / ProgramGym from-scratch reproduction / TerminalHorizon terminal data engine.

## Key Contributions
1. Forward env factory: specification to repository with hidden tests.
2. Reverse env factory: black-box tests without source.
3. 2,585 trajectories that transfer from NL2Repo / ProgramBench onto DeepSWE, Terminal-Bench, and SWE-bench Pro.

## Empirical Highlights
Qwen3.8-27B NL2Repo 39.3 to 46.6, ProgramBench 48.0 to 61.0, DeepSWE 41.6 to 60.2, TB 2.1 60.7 to 70.8, SWE-bench Pro V2 Hard 76.5 to 84.3. Paper claims open source; no public GitHub as of 2026-12-03 (`code_status: announced`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.03336`
- Code: `none found (`code_status: announced`).`
