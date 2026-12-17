---
id: paper:hprm
type: paper
title: Hindsight Process Reward Modeling for Reinforcement Learning of Multi-turn LLM Agents
authors:
- Woogyeol Jin
- Juyong Lee
- Zhiyuan He
- Yuqing Yang
- Kimin Lee
year: 2026
month: 12
arxiv_id: '2612.25436'
url: https://arxiv.org/abs/2612.25436
methods:
- method:hprm
cites:
- paper:tips
- paper:bpco
- paper:verigate
tags:
- post-training
- process-reward
- agentic
- active
---

# Hindsight Process Reward Modeling

## Abstract Summary
Process rewards for multi-turn agents work better when labeled in hindsight from the full trajectory. Prior PRMs see only a prefix or read reverse. HPRM lets each step's scoring token attend to the whole trajectory in one forward pass via a modified attention mask.

## Key Contributions
1. Hindsight labels plus a matching one-pass attention mask.
2. Half TFLOPs of BiPRM at better label quality.
3. GitHub WLS04/HPRM is empty as of 2026-12-17 (`code_status: announced`). Agent Lightning host.

## Empirical Highlights
KAIST / Microsoft Research. +11.7pp vs sparse, +2.6 vs BiPRM, +5.7 vs Causal PRM, +8.3 vs HPO. Macro F1 vs causal +7.0/+4.1/+5.1 on ALFWorld/ScienceWorld/Endless-Terminal. Causal PRM +1 fraction +45.1pp while Gemini gold −1.7; HPRM +16.3 / Gemini +11.7; flip rate 68% causal vs <13% HPRM.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.25436`
- Code: `https://github.com/WLS04/HPRM` (`code_status: announced`, empty stub as of 2026-12-17)
