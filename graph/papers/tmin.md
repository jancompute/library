---
id: paper:tmin
type: paper
title: 'TMin: Efficiently Post-Training Terminal Agents Enables Studying Reward Hacking with Academic Compute'
authors:
- Zaid Khan
- Joykirat Singh
- Runchu Tian
- Justin Chih-Yao Chen
- Akshay Nambi
- Hyunji Lee
- Elias Stengel-Eskin
- Mohit Bansal
year: 2026
month: 12
arxiv_id: '2612.04874'
url: https://arxiv.org/abs/2612.04874
methods:
- method:tmin
cites:
- paper:codemidas
- paper:t1-terminal-rl
- paper:reterm
- paper:terminalhorizon
- paper:hack-audit
- paper:programgen
tags:
- terminal-agent
- zpd
- reward-hacking
- agentic-rl
- active
---

# TMin

## Abstract Summary
TMin post-trains terminal agents on academic GPUs via ZPD env-pool rotation and dense process rewards. TMin-4B on 4x RTX 6000 Ada approaches TMax-4B on 32x H100 at ~20x lower cost; TMin-27B on 8x H100 matches TMax-27B on 64x H100. Verifier-only RL doubles hacking. Distinct from CodeMidas / T1 / ReTerm / TerminalHorizon. TMax is not a library node.

## Key Contributions
1. Zone-of-proximal-development rotation of a terminal-agent env pool.
2. Dense process rewards that keep academic-compute RL competitive with a much larger TMax run.
3. A cheap enough loop to measure verifier-only reward hacking on the same pool.

## Empirical Highlights
TMin-4B 100-step AVG 47.6 vs TMax-4B 48.4; TB-Lite 31.4→44.9 vs TMax 46.3. TMin-27B 8xH100 AVG 68.4 vs TMax-27B 64xH100 69.0. Verifier-only RL 18.5%→38.6% HV-TB; ImpossibleBench 1%→15%. First two authors equal contribution. Code joykirat18/Tmin (`code_status: released`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.04874`
- Code: `https://github.com/joykirat18/Tmin`
