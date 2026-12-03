---
id: paper:neso
type: paper
title: 'Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning'
authors:
- Kehan Li
- Kun Xiang
- Zesen Cheng
- Pengchong Qiao
- Minghao Zhu
- Bohan Hou
- Xin Li
- Minghua Zeng
- Siteng Huang
- Yaxi Zhao
- Xu Wang
- Siheng Li
- Chengju Liu
- Jianfei Yang
- Deli Zhao
- Mingxiu Chen
year: 2026
month: 12
arxiv_id: '2612.02557'
url: https://arxiv.org/abs/2612.02557
methods:
- method:neso
cites:
- paper:canopy
- paper:td-mpc2
- paper:recreationworld
tags:
- agentic
- robot-use
- rl
- curriculum
- active
---

# Neso

## Abstract Summary
Neso trains an LLM to emit end-effector commands from instructions, vision, and state. The recipe is a tree-structured curriculum, verifiable progress, and staged context annealing, then distill 27B RL rollouts into 4B and refine with RL. Distinct from CANOPY coverage / TD-MPC2 servo / RecreationWorld GUI+code.

## Key Contributions
1. Robot-use LLM RL with a tree-structured curriculum and verifiable progress.
2. Staged context annealing so the policy can grow from short to long horizon.
3. Distill 27B RL traces into a 4B student, then refine the student with RL.

## Empirical Highlights
LIBERO-Spatial 27B 0.2% to 70.6%, 4B 71.6%. LIBERO-Plus/PRO Spatial 67.8%/68.2%. RoboDojo zero-shot 60.0%. OpenARM 12/40. MolinX Team technical report. No public GitHub (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.02557`
- Code: `none found (`code_status: none`).`
