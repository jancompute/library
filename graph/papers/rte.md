---
id: paper:rte
type: paper
title: 'Recursive Task Evolution'
authors:
- Derek Li
- Shaopeng Guo
- Chen Zhong
- Zhenhang Weng
- Siyu Qi
- Qianyi Sun
- Longfei Li
- Yingxue Zhang
- Feng Wen
year: 2026
month: 12
arxiv_id: '2612.10994'
url: https://arxiv.org/abs/2612.10994
methods:
- method:rte
cites:
- paper:codemidas
- paper:programgen
- paper:terminalhorizon
- paper:tmin
tags:
- coding-agent
- env-construction
- sft
- active
---

# Recursive Task Evolution

## Abstract Summary
RTE grows terminal-agent tasks by skill grafting and state grafting, then SFT on 5.8k reviewed trajectories. Distinct from CodeMidas, ProgramGen, TerminalHorizon, TMin, and ReTerm.

## Key Contributions
1. Skill grafting of verified subskills into new tasks.
2. State grafting from mid-trajectory snapshots.
3. Reviewed 5.8k-trajectory SFT pool.

## Empirical Highlights
Qwen3.5-27B Terminal-Bench 2.1 pass@1 42.70→62.64 / pass@4 61.80→76.40 vs RST-27B 48.31/59.55. No public code.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.10994`
- Code: none found
