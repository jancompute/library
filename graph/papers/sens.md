---
id: paper:sens
type: paper
title: 'SENS: Self-Evolving LLM via OPD for Needs-Driven Synthesis'
authors:
- Yanfei Zhang
- Xu Lin
- Gengsheng Li
- Guanting Dong
- Size Wu
- Chengpeng Li
- Xiaohui Wu
- Shuwei Sun
- Jiayi Zhang
year: 2026
month: 12
arxiv_id: '2612.20551'
url: https://arxiv.org/abs/2612.20551
methods:
- method:sens
cites:
- paper:j-zero
- paper:opse
- paper:vista
- paper:opd
tags:
- self-evolution
- opd
- rlvr
- active
---

# SENS: Self-Evolving LLM via OPD for Needs-Driven Synthesis

## Abstract Summary
After one GRPO cold start on 1024 DAPO math problems, SENS locates teacher–student token KL, synthesizes interpreter-verified finite-integer tasks, then OPD then GRPO. Nine rounds, no further external banks.

## Key Contributions
1. Needs-driven synthesis from teacher–student KL rather than a Challenger-Solver-Judge loop.
2. Closed finite-integer grammar plus a deterministic interpreter (no pseudo-labels).
3. No public GitHub at ingest (`code_status: none`).

## Empirical Highlights
Qwen3-4B non-thinking: six-bench avg 40.99 → 43.77 (T1) → 68.05 (T10, +24.28 vs T1). AIME24 28.96%→60.42%. Coding transfer +2.32 vs T1. 8×A100 80GB.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.20551`
- No public GitHub as of 2026-12-15
