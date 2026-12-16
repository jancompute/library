---
id: paper:morl
type: paper
title: 'Breaking the Orchestration Monoculture: Training Generalizable LLM Agents via Multi-Orchestration RL'
authors:
- Zijing Zhang
- Xufang Luo
- Zhiyuan He
- Dongsheng Li
- Yuqing Yang
year: 2026
month: 12
arxiv_id: '2612.24687'
url: https://arxiv.org/abs/2612.24687
methods:
- method:morl
cites:
- paper:sao
- paper:iris
- paper:canopy
tags:
- agentic
- rl
- orchestration
- active
---

# Breaking the Orchestration Monoculture

## Abstract Summary
Most agentic RL trains under one fixed orchestration (ReAct throughout). MORL jointly trains a shared policy over a pool of structurally diverse orchestrations with independent per-orchestration GRPO groups. D-MORL routes rollout budget with Discounted-UCB as orchestration value drifts.

## Key Contributions
1. Independent per-orchestration GRPO groups on the same queries, joint shared-policy update.
2. D-MORL Discounted-UCB curriculum over a fixed orchestration pool.
3. Code announced at `zzjweb/AgentMORL` (404 as of 2026-12-16).

## Empirical Highlights
Peking University / Microsoft Research Asia. Qwen2.5-3B-Ins Search QA avg EM 43.3 vs ReAct+RL 38.0 (+5.3); 7B 49.5 vs +7.0. Bamboogle / MuSiQue gains vs GiGPO at 3B. D-MORL about three fifths of the rollouts per query.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.24687`
- Code: announced `https://github.com/zzjweb/AgentMORL` (404 as of 2026-12-16; `code_status: announced`)
