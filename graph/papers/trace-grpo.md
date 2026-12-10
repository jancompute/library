---
id: paper:trace-grpo
type: paper
title: 'TRACE: Trajectory Shaping via In-Context Self-Guidance for LLM Reinforcement Learning'
authors:
- Dongmin Li
- Hao Ma
- Weihao Zhang
- Jinyuan Feng
- Jingjing Huang
- Zhiqiang Pu
- Tenghai Qiu
- Feimo Li
- Xiwen Ma
year: 2026
month: 12
arxiv_id: '2612.14890'
url: https://arxiv.org/abs/2612.14890
methods:
- method:trace-grpo
cites:
- paper:verigate
- paper:splice
- paper:pico
- paper:graft
tags:
- grpo
- all-fail
- in-context
- active
---

# TRACE-GRPO

## Abstract Summary
When every GRPO rollout fails, group-relative advantages vanish. TRACE-GRPO drafts a short in-context plan, then acts; a fraction of the group keeps the draft so later rollouts can copy a salvageable prefix instead of resampling from a silent group.

## Key Contributions
1. Draft-then-act in-context salvage of all-fail GRPO groups (\(\rho=0.4\)).
2. Distinct from VeriGate / SPLICE / GRAFT / PICO / Repair Witnesses / Harness-S, and from `method:trace` (FP4 train–rollout alignment).
3. Code `Andyldm/trace-grpo`.

## Empirical Highlights
FrozenLake Qwen3-0.6B mean 0.706 vs GRPO 0.578 (+12.8 pp, 5 seeds); 1h wall 0.674 vs 0.582. BFCL v4 Qwen3-8B 52.5 on all four splits vs GRPO 45.0 / 40.0 / 45.0 / 42.5. \(\tau^2\)-Bench Qwen3-8B Retail 50.0 vs 35.0 / Telecom 42.5 vs 30.0 / Airline 30.0 vs 15.0. All-fail groups ~25% vs 40%. BFCL / \(\tau^2\) are single-seed.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.14890`
- Code: `https://github.com/Andyldm/trace-grpo`
