---
id: method:memrsi
type: method
title: MemRSI
category: agent-harness
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'write-time playbook / Agentic Context Engineering'
  reason: 'ACE remains the write-time playbook default; MemRSI co-evolves a memory-manager policy with its harness'
  use_instead: method:ace
- when: 'Experience-Handoff RL of ACE actor/reflector/curator (ACE-RL; not write-time playbook)'
  reason: 'ACE-RL freezes ACE and co-optimizes actor/reflector/curator; MemRSI evolves the memory manager itself'
  use_instead: method:acerl
- when: 'regularized harness RSI (annealed edit budget / anti-memorization critic)'
  reason: 'RRSI is regularized harness RSI on a frozen backbone; MemRSI is memory-manager policy+harness evolution'
  use_instead: method:rrsi
- when: 'recursive self-rewrite of a research-agent harness (accepted rewrite is the next incumbent)'
  reason: 'AIDE2 rewrites the research harness; MemRSI evolves a memory manager'
  use_instead: method:aide2
- when: 'online KEEP/EVOLVE meta-skill for harness RSI (Meta2; not the production kernel)'
  reason: 'Meta2 is KEEP/EVOLVE meta-skill; MemRSI is Memory Policy Learning (SFT then SC-GRPO)'
  use_instead: method:meta2
- when: 'building a production engine (rewind, sandbox, remote, TUI)'
  reason: 'omp2 remains the production kernel; MemRSI is not a harness runtime'
  use_instead: method:omp2-harness
assumptions:
- 'Recursive policy-harness evolution of a memory manager. Memory Policy Learning is SFT then SC-GRPO; keep a revision only when memory utility rises. Distinct from ACE / ACE-RL / RRSI / AIDE2 / Meta2. No public GitHub as of 2026-12-03. HF Daily leftover.'
last_reviewed: '2026-12-03'
papers:
- paper:memrsi
recipes:
- recipe:memrsi
claims:
- benchmark: 'Mem-Gallery judge; transfer to 7 unseen settings; 4B/9B/27B'
  metric: 'judge delta / transfer delta'
  value: '+8.6 vs strongest baseline; transfer up to +11.3'
  baseline: 'strongest paper baseline on Mem-Gallery'
  date: '2026-12-03'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.36706'
  notes: 'Policy trained only on Mem-Gallery. Keep revision only when further learning improves memory utility. Distinct from ACE write-time playbook. No public code. HF Daily leftover ingested 2026-12-03.'
tags:
- agent-memory
- harness-rsi
- sc-grpo
- active
---

# MemRSI

## Method Overview
MemRSI co-evolves a memory-manager policy with its harness. Memory Policy Learning is SFT then SC-GRPO. A revision is kept only when further learning raises memory utility. A policy trained only on Mem-Gallery transfers to seven unseen settings.

## When to Use
- Agent memory when the manager itself should be trained, not only written as a playbook, and a utility signal exists for admitting harness revisions.

## When NOT to Use
Write-time playbook remains `method:ace`. ACE actor/reflector/curator RL remains `method:acerl`. Production kernel remains `method:omp2-harness`. Regularized harness RSI remains `method:rrsi`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:agent-memory` with a mention on `task:agent-harness-runtime`. Distinct from ACE / ACE-RL / RRSI / AIDE2 / Meta2. Does **not** replace ACE or omp2.

## Gotchas & Failure Modes
- Not a write-time playbook. Do not route MemRSI as a drop-in ACE replacement.
- No public train code as of 2026-12-03.
- HF Daily leftover (`arXiv:2611.36706`) below the 2612 listing watermark.
