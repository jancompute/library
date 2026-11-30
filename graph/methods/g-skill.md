---
id: method:g-skill
type: method
title: G-Skill
category: agent-memory
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'outcome-only long-horizon agent RL with a programmatic checker (CANOPY)'
  reason: 'CANOPY remains coverage/anti-drift; G-Skill co-evolves graph-grounded skills with a GRPO host'
  use_instead: method:canopy
- when: 'write-time playbook / Agentic Context Engineering (ACE)'
  reason: 'ACE remains that first hop; G-Skill stores graphs, not incremental playbooks'
  use_instead: method:ace
- when: 'repository-grounded procedural skills before interaction experience (Code2Skill)'
  reason: 'Code2Skill lifts repo units before interaction; G-Skill evolves graphs from rollouts'
  use_instead: method:code2skill
- when: 'multi-view OPSD of skill memory (MDSkill)'
  reason: 'MDSkill distills a skill bank; G-Skill does reverse-BFS construction with no extra LLM generation'
  use_instead: method:mdskill
assumptions:
- 'Persistent per-task state-transition graphs. Task Skills + Step Skills via reverse BFS. GRPO host. Code XMUDeepLIT/G-Skill as of 2026-11-30.'
last_reviewed: '2026-11-30'
papers:
- paper:g-skill
recipes:
- recipe:g-skill
claims:
- benchmark: 'Qwen2.5-3B-Instruct WebShop with GRPO'
  metric: 'success rate'
  value: '62.8±3.4 → 89.4±2.0'
  baseline: 'GRPO without G-Skill'
  date: '2026-11-30'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.36935'
  notes: 'Code XMUDeepLIT/G-Skill. Does not retarget CANOPY or ACE.'
- benchmark: 'Qwen3-4B-Instruct-2507 ALFWorld with GRPO'
  metric: 'success rate'
  value: '38.7 → 77.6'
  baseline: 'GRPO without G-Skill'
  date: '2026-11-30'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.36935'
  notes: 'Pairing with GraphGPO raises both benches further.'
tags:
- agents
- skills
- graph
- active
---

# G-Skill

## Method Overview
G-Skill stores accumulated experience as persistent task-specific state-transition graphs. Graph-Grounded Skill Construction derives Task Skills and Step Skills by reverse BFS with no extra language-model generation. New rollouts expand each graph so skills and the policy co-evolve.

## When to Use
- Long-horizon agent RL where skills should grow from executed transitions rather than LLM-written playbooks.

## When NOT to Use
Checker coverage remains CANOPY. Write-time playbooks remain ACE. Repo-grounded skills before interaction remain Code2Skill. Multi-view skill OPSD remains MDSkill.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does **not** replace `method:canopy`, `method:ace`, `method:code2skill`, or `method:mdskill`.

## Gotchas & Failure Modes
- Graphs are per-task; cross-task transfer is not the paper default.
- Construction is reverse BFS, not an extra LLM rewrite loop.
- Not a CANOPY bake-off.
