---
id: paper:grace
type: paper
title: 'Refresh or Reweight? Two Kinds of Training–Inference Mismatch in LLM Reinforcement Learning'
authors:
- Runguo Li
- Dezhen Lu
- Lingxiang Gao
year: 2026
month: 12
arxiv_id: '2612.02058'
url: https://arxiv.org/abs/2612.02058
methods:
- method:grace
cites:
- paper:trace
- paper:triage
- paper:dlc
- paper:sampler-replay
- paper:gumbel-substitution
tags:
- rl-alignment
- fp4
- async-rl
- active
---

# Refresh or Reweight? Two Kinds of Training–Inference Mismatch in LLM Reinforcement Learning

## Abstract Summary
Grace splits lag from engine discrepancy using leak \(\Lambda_C\) from top-K logp. Center every step. Refresh when lag leak exceeds a budget. Truncate when engine discrepancy grows. Distinct from TRACE / TRIAGE / DLC / RSC / Sampler Replay / Gumbel / Fair Cast.

## Key Contributions
1. Leak \(\Lambda_C\) from top-K logp splits lag vs engine discrepancy.
2. Center always; refresh on lag leak; truncate on engine discrepancy.
3. Nine-setting bake-off including NVFP4-Async.

## Empirical Highlights
Highest accuracy in 9/9 settings. 7–9× fewer refreshes vs on-policy under a stale sampler. +up to 4.4 pts vs SC+TIS under NVFP4. Matches DLC lag-ratio trust region at 11% lower cost/step (94s vs DLC 106s vs on-policy 112s at 1.7B NVFP4-Async). No public GitHub (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.02058`
- Code: `none found (`code_status: none`).`
