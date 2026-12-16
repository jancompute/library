---
id: method:ace
type: method
title: "ACE (Agentic Context Engineering)"
category: "agent-memory"
status: sota
sota_for:
  - task:agent-memory
supersedes: []
do_not_use_for:
  - when: 'recite-then-answer readout of a forward-written N-gram table (Looped Delta N-gram; not write-time playbook / not Chorus)'
    reason: 'ACE remains write-time playbook; Looped Delta N-gram writes a frozen-backbone N-gram table'
    use_instead: method:looped-delta-ngram
  - when: 'recursive policy-harness evolution of a memory manager (MemRSI; not write-time playbook)'
    reason: 'ACE remains write-time playbook; MemRSI co-evolves a memory-manager policy with its harness'
    use_instead: method:memrsi
  - when: 'Experience-Handoff RL of ACE actor/reflector/curator (ACE-RL; not write-time playbook)'
    reason: 'ACE remains write-time playbook; ACE-RL freezes ACE and co-optimizes actor/reflector/curator'
    use_instead: method:acerl
  - when: 'multimodal horizontal expansion + vertical evidence composition (HiVe-Mem; not write-time playbook)'
    reason: 'ACE remains write-time playbook; HiVe-Mem is multimodal expansion plus composition with a trainable selector'
    use_instead: method:hive-mem
  - when: 'history cleaning after a wrong write / completed-action rewrite'
    reason: 'Gotcha: rewriting a wrong write as completed hurts recovery when the world still holds the error'
    use_instead: paper:history-cleaning-hurts
  - when: 'evidence-linked memory / WikiTrace (not write-time playbook)'
    reason: 'ACE remains write-time playbook; WikiTrace links lessons to source trajectories and descends at read time'
    use_instead: method:wikitrace
  - when: 'file-based coding-agent memory via async OPD (CAMP-II)'
    reason: 'ACE remains write-time playbook; CAMP-II trains file-as-memory via asynchronous OPD'
    use_instead: method:camp-ii
  - when: 'evolving ontology relational memory + RL reasoning-state (EvoMemState)'
    reason: 'ACE remains write-time playbook; EvoMemState is relational plus RL reasoning-state memory'
    use_instead: method:evomemstate
  - when: 'multi-view OPSD of skill memory (MDSkill)'
    reason: 'ACE remains write-time playbook; MDSkill is multi-view OPSD of skills'
    use_instead: method:mdskill
  - when: 'memory tax / net value of agent memory vs naive RAG'
    reason: 'ACE remains write-time playbook; this is a net-value gotcha vs raw-history retrieval'
    use_instead: paper:memory-tax
  - when: 'lessons that carry chance from noisy outcomes into the next decision'
    reason: 'ACE remains write-time playbook; this is a registered chance-carrying-lesson gotcha'
    use_instead: paper:luck-carrying-lessons
  - when: "unified online RL of construction and retrieval for agent memory (Uni-Mem)"
    reason: "ACE remains write-time playbook; Uni-Mem jointly RL-trains construction and retrieval with Stage-Decoupled GRPO"
    use_instead: "method:uni-mem"
  - when: "recursive summary as the only long-context strategy"
    reason: "RLM paper: compaction OOLONG-Pairs F1 0.1"
    use_instead: "method:rlm"
  - when: "SWE patch loop with no persistent playbook"
    reason: "bash ReAct does not need ACE; do not invent a memory theater"
    use_instead: "method:mini-swe-agent"
  - when: "long-lived persona OS-style paging"
    reason: "MemGPT is the persona/OS memory alternative"
    use_instead: "method:memgpt"
  - when: "repository-grounded procedural skills before interaction experience"
    reason: "ACE is an incremental playbook from execution feedback; Code2Skill synthesizes verified skill records from source code"
    use_instead: "method:code2skill"
  - when: "System-One control plane for memory ops (typing, routing, budget, traversal)"
    reason: "ACE is an incremental playbook; Jev-Mem is typed System-One control of a multi-relational store"
    use_instead: "method:jev-mem"
  - when: "read-time curation of raw trajectories (not write-time playbook)"
    reason: "ACE is write-time incremental bullets; JitMem curates raw traces at read time from immediate task success"
    use_instead: "method:jitmem"
assumptions:
  - "Generator / Reflector / Curator. Incremental bullets, not rewrite. Needs execution feedback."
last_reviewed: "2026-12-16"
papers:
  - paper:acerl
  - paper:hive-mem
  - paper:history-cleaning-hurts
  - paper:camp-ii
  - paper:evomemstate
  - paper:luck-carrying-lessons
  - paper:memory-tax
  - paper:ace
recipes:
  - recipe:ace
claims:
  - benchmark: "AppWorld, DeepSeek-V3.1"
    metric: "success %"
    value: 59.4
    baseline: "ReAct 42.4 (+17)"
    date: "2025-10"
    verified: true
    evidence_level: "preprint"
    source_url: "https://arxiv.org/abs/2510.04618"
    notes: "Incremental playbook vs ReAct."
  - benchmark: "AppWorld adaptation vs GEPA"
    metric: "latency"
    value: "−82%"
    baseline: "GEPA"
    date: "2025-10"
    verified: true
    evidence_level: "preprint"
    source_url: "https://arxiv.org/abs/2510.04618"
    notes: "Offline AppWorld −82.3% latency / −75.1% rollouts vs GEPA."
  - benchmark: "Dynamic Cheatsheet context collapse"
    metric: "tokens @ score"
    value: "18282 tok @ 66.7 → 122 tok @ 57.1"
    baseline: "rewrite-based memory"
    date: "2025-10"
    verified: true
    evidence_level: "preprint"
    source_url: "https://arxiv.org/abs/2510.04618"
    notes: "Why incremental bullets, not rewrite."
tags:
  - agents
  - agent-memory
  - ace
  - sota
---

# ACE (Agentic Context Engineering)

## Method Overview
ACE (2510.04618, `github.com/ace-agent/ace`) evolves a playbook with Generator / Reflector / Curator. Updates are incremental bullets, not a full rewrite. Default memory method.

Failure: without feedback, ACE/DC can degrade. Recursive summary is not a long-context strategy (use RLM).

## When to Use
- Agent should accumulate strategies across tasks with execution feedback.

## When NOT to Use
- Dumped prompt → `method:rlm`.
- SWE bash loop with no playbook need → `method:mini-swe-agent`.
- Persona OS paging → `method:memgpt`.
- Repository-grounded skills from code before interaction → `method:code2skill`.
- System-One-controlled conversational memory store → `method:jev-mem`.
- Read-time curation of raw trajectories → `method:jitmem`.

## Relation to Existing SOTA
- Remains SOTA for `task:agent-memory`. JitMem is a read-time curator beside ACE, not a playbook replacement.

## Gotchas & Failure Modes
- No feedback → ACE/DC can degrade.
- Context collapse from rewrite: Dynamic Cheatsheet 18282@66.7 → 122@57.1.
