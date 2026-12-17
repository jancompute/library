---
id: paper:navrsi
type: paper
title: 'NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses'
authors:
- Chengzhi Liu
- Zhuo Liu
- Yichen Guo
- Yanqing Liu
- Yuxiang Lai
- Zhen Zhang
- Xin Yu
- Yuzhe Yang
- Xin Eric Wang
year: 2026
month: 12
arxiv_id: '2612.25663'
url: https://arxiv.org/abs/2612.25663
methods:
- method:navrsi
cites:
- paper:paretosaddler
- paper:anchoropt
tags:
- agent-harness
- rsi
- multi-objective
- active
---

# NavRSI

## Abstract Summary
Frozen-weight multi-objective harness RSI. Pareto frontier picks parents and underperforming objectives each round; NavSkill distills per-objective success/failure into hook edits. Objectives: safety, utility, token cost, tool-call cost (normalized higher-better).

## Key Contributions
1. Evolving-frontier search instead of fixed scalarization or post-hoc Pareto.
2. NavSkill: per-objective experience base that conditions later proposals.
3. Code: UCSB-AI/NavRSI (`code_status: released`). daiguangzhao/NavRSI is a website.

## Empirical Highlights
UCSB / Illinois. Highest HV in 23/30 settings, median +23% HV vs strongest baseline vs +3% overall score. Best-harness L2 (mean of five models): AgentDyn 1.54 / DTAP 1.60 / TB2 1.35 / SWE 1.37 vs Meta-Harness 1.47 / 1.53 / 1.20 / 1.33. Test HV 0.20 / 0.35 / 0.43 / 0.46 vs Meta-Harness 0.12 / 0.26 / 0.29 / 0.41. Qwen3.5-9B AgentDyn 100% safety +7pp utility. SWE Gemini-4-Argon match resolve, tokens −43%, tool −26%.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.25663`
- Code: `https://github.com/UCSB-AI/NavRSI` (`code_status: released`)
