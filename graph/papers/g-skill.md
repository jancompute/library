---
id: paper:g-skill
type: paper
title: 'G-Skill: Graph-Grounded Skill Evolution for Agentic Reinforcement Learning'
authors:
- Jue Hou
- Chengyi Yang
- Renxu Bao
- Zhishang Xiang
- Junnan Zhu
- Delai Qiu
- Yining Wang
- Shengping Liu
- Jinsong Su
year: 2026
month: 11
arxiv_id: '2611.36935'
url: https://arxiv.org/abs/2611.36935
methods:
- method:g-skill
cites:
- paper:ace
- paper:canopy
- paper:code2skill
- paper:mdskill
tags:
- agentic
- skills
- graph
- active
---

# G-Skill: Graph-Grounded Skill Evolution for Agentic Reinforcement Learning

## Abstract Summary
G-Skill stores accumulated experience as persistent task-specific state-transition graphs rather than isolated LLM-written skills. Graph-Grounded Skill Construction derives Task Skills and Step Skills by reverse BFS with no extra language-model generation. New rollouts expand each graph so skills and the policy co-evolve. Distinct from ACE (write-time playbook), Code2Skill (repo units before interaction), MDSkill (multi-view OPSD of a skill bank), and CANOPY (coverage / anti-drift).

## Key Contributions
1. Persistent graphs instead of add/remove whole skills.
2. Dual-granularity Task / Step Skills without extra LLM generation.
3. Code XMUDeepLIT/G-Skill.

## Empirical Highlights
Qwen2.5-3B-Instruct WebShop success 62.8±3.4 → 89.4±2.0 with GRPO. Qwen3-4B-Instruct-2507 ALFWorld 38.7 → 77.6 with GRPO. Pairing with GraphGPO raises both benches further. Does not retarget CANOPY or ACE.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.36935`
- Code: `https://github.com/XMUDeepLIT/G-Skill`
