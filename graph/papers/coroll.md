---
id: paper:coroll
type: paper
title: 'CoRoll: Fast and Memory-Efficient Mixed-Version Rollout for Asynchronous RL Post-Training'
authors:
- Zhiqiang Tan
- Sijie Wang
- Wenxiang Lin
- Shaohuai Shi
year: 2026
month: 12
arxiv_id: '2612.16393'
url: https://arxiv.org/abs/2612.16393
methods:
- method:coroll
cites:
- paper:miles
- paper:sao
- paper:nemo-dcr
- paper:thundersyncrl
- paper:tide
tags:
- systems
- rl
- rollout
- active
---

# CoRoll: Fast and Memory-Efficient Mixed-Version Rollout for Asynchronous RL Post-Training

## Abstract Summary
CoRoll stores one dense BF16 anchor plus sparse byte-level deltas across consecutive RL policies. Consecutive checkpoints differ 0.32–0.43% of BF16 bytes. Mixed-version rollout then reconstructs older weights without keeping several full copies.

## Key Contributions
1. Sparse BF16 deltas for mixed-version rollout.
2. Mid-trajectory switches without Laminar-style wait, with a reported 24% wall-clock cut to peak reward vs partial rollout that forbids switches.
3. No public GitHub at ingest (`code_status: none`).

## Empirical Highlights
Up to 2.90× vs Laminar / 2.53× vs PSRL. Four versions cut weight memory 73.3%. 2B–8B, 8–64 GPUs, verl+vLLM. HIT Shenzhen.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.16393`
- No public GitHub as of 2026-12-11
