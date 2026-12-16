---
id: task:agent-memory
type: task
title: "Agent Memory"
domain: "agents"
summary: "Persistent agent context: incremental playbooks, not rewrite, not recursive summary as long-context."
scope: "How an agent stores and updates strategies across tasks. Not dumped-prompt RLM and not a SWE loop."
out_of_scope:
  - "Recursive summary as the only long-context strategy"
  - "SWE patch loops with no playbook need"
  - "Dumped 10M-token prompt"
  - "System-One control plane for conversational memory ops (Jev-Mem)"
redirects:
  - when: "recite-then-answer readout of a forward-written N-gram table (Looped Delta N-gram; not write-time playbook / not Chorus)"
    to: "method:looped-delta-ngram"
  - when: "recursive policy-harness evolution of a memory manager (MemRSI; not write-time playbook)"
    to: "method:memrsi"
  - when: "graph-grounded skill evolution (G-Skill; not write-time playbook)"
    to: "method:g-skill"
  - when: "Experience-Handoff RL of ACE actor/reflector/curator (ACE-RL; not write-time playbook)"
    to: "method:acerl"
  - when: "multimodal horizontal expansion + vertical evidence composition (HiVe-Mem; not write-time playbook)"
    to: "method:hive-mem"
  - when: "history cleaning after a wrong write / completed-action rewrite (not write-time playbook)"
    to: "paper:history-cleaning-hurts"
  - when: "evidence-linked memory / WikiTrace (not write-time playbook)"
    to: "method:wikitrace"
  - when: "file-based coding-agent memory via async OPD (CAMP-II; not write-time playbook)"
    to: "method:camp-ii"
  - when: "evolving ontology relational memory + RL reasoning-state (EvoMemState; not write-time playbook)"
    to: "method:evomemstate"
  - when: "multi-view OPSD of skill memory (MDSkill; not write-time playbook)"
    to: "method:mdskill"
  - when: "memory tax / net value of agent memory vs naive RAG"
    to: "paper:memory-tax"
  - when: "lessons that carry chance from noisy outcomes into the next decision"
    to: "paper:luck-carrying-lessons"
  - when: "unified online RL of construction and retrieval for agent memory (Uni-Mem)"
    to: "method:uni-mem"
  - when: "dumped corpus ≫ window"
    to: "task:long-context-prompt-offload"
  - when: "SWE issue-to-patch without a playbook"
    to: "task:software-engineering-agent-harness"
  - when: "repository-grounded procedural skills before interaction experience"
    to: "method:code2skill"
  - when: "System-One control plane for memory ops (typing, routing, budget, traversal)"
    to: "method:jev-mem"
  - when: "read-time curation of raw trajectories (not write-time playbook)"
    to: "method:jitmem"
  - when: "recurrent textual harness that backward-revises retrieved reflections (not write-time playbook)"
    to: "method:reharness"
last_reviewed: '2026-12-16'
current_sota:
  - method: method:ace
    as_of: "2025-10"
    benchmark: "AppWorld, DeepSeek-V3.1"
    metric: "success %"
    value: "ACE 59.4 vs ReAct 42.4 (+17); vs GEPA latency −82%"
    notes: "Incremental bullets. Without feedback ACE/DC can degrade. Dynamic Cheatsheet collapse 18282 tok @66.7 → 122 tok @57.1."
methods:
  - method:looped-delta-ngram
  - method:memrsi
  - method:g-skill
  - method:acerl
  - method:hive-mem
  - method:wikitrace
  - method:camp-ii
  - method:evomemstate
  - method:mdskill
  - method:uni-mem
  - method:reharness
  - method:ace
  - method:memgpt
  - method:code2skill
  - method:jev-mem
  - method:jitmem
tags:
  - agents
  - agent-memory
  - ace
  - memgpt
---

# Agent Memory

## Problem Definition
Agents need memory that accumulates strategies without collapsing under rewrite. Recursive summary is not this task (and fails as long-context).

## Evaluation Protocol & Benchmarks
- AppWorld (ACE vs ReAct / GEPA).
- DMR for MemGPT. Sleep-time compute as a persona-agent complement.

## SOTA Landscape
- **Active (recursive policy-harness evolution of a memory manager, not this playbook default)**: `method:memrsi` (`arXiv:2611.36706`). SFT then SC-GRPO; keep a revision only when memory utility rises. +8.6 judge; transfer up to +11.3 on 7 unseen settings. Mention on `task:agent-harness-runtime`. Distinct from ACE / ACE-RL / RRSI / AIDE2 / Meta2. No public code. HF Daily leftover. Does not replace ACE.
- **Active (graph-grounded skill evolution, not this playbook default)**: `method:g-skill` (`arXiv:2611.36935`) on `task:outcome-only-long-horizon-agent-rl`. Persistent graphs; reverse-BFS Task / Step Skills; no extra LLM generation. Qwen2.5-3B WebShop 62.8±3.4→89.4±2.0; Qwen3-4B ALFWorld 38.7→77.6. Code XMUDeepLIT/G-Skill. Distinct from ACE / Code2Skill / MDSkill. Does not replace ACE.
- **Active (Experience-Handoff RL, not this playbook default)**: `method:acerl` (`arXiv:2611.16409`). Freeze ACE; co-optimize actor/reflector/curator; reward handoff by a downstream actor. Qwen3-4B-Instruct RSI@3 AppWorld 0.667 vs GRPO-in-harness 0.60; MiniSWEBench 0.340 vs 0.26. No public code. Mention on `task:outcome-only-long-horizon-agent-rl`. Does not replace ACE or CANOPY.
- **Active (multimodal expansion + composition, not this playbook default)**: `method:hive-mem` (`arXiv:2611.12872`). Horizontal expansion + vertical evidence + trainable selector. ~90% token cut (0.658M vs 7.812M); Qwen3-VL-4B F1/LJ 32.32/57.96. Code ViktorAxelsen/HiVe-Mem. Distinct from `method:hive-synth`. Does not replace ACE.
- **Gotcha (history cleaning hurts)**: `paper:history-cleaning-hurts` (`arXiv:2611.14654`). After a wrong write, a truthful note raises recovery 51%→66%; a completed-action rewrite of the same value drops 50%→44%. Complements `paper:memory-tax` / `paper:luck-carrying-lessons`. Does not retarget ACE.
- **Active (evidence-linked memory, not this playbook default)**: `method:wikitrace` (`arXiv:2611.14320`). Insight → compilation → raw trajectory; descend with terminal tools. $90.2$ vs No Memory $79.5$; Regression $6.5\%\to 4.5\%$. Code yukyeongleee/wikitrace. Complements `paper:luck-carrying-lessons` / `paper:memory-tax`. Does not replace ACE.
- **Active (file-based coding-agent memory via OPD, not this playbook default)**: `method:camp-ii` (`arXiv:2611.14009`). CAMG-II $64.6$ vs CAMP-I $54.2$; TB 2.1 Qwen3.5-4B $23.1\to 30.0$. No public code. Mentions on `task:agent-continual-learning` / `task:student-distillation`. Does not replace ACE.
- **Active (relational + RL reasoning-state, not this playbook default)**: `method:evomemstate` (`arXiv:2611.03743`). MemSyco Qwen3-8B $57.6\%$ ($+12.2$); Acc@complete LoCoMo-Refined / MemSyco $70.8\%$ / $68.5\%$. Code XMUDeepLIT/EvoMemState. Does not replace ACE.
- **Active (multi-view skill OPSD, not this playbook default)**: `method:mdskill` (`arXiv:2611.05313`). ALFWorld/WebShop up to +7.1/+8.1. Code announced anonymous.4open.science/r/MDSKILL-CF53. Does not replace ACE.
- **current_sota**: ACE (`method:ace`).
- **Active**: MemGPT for long-lived persona agents.
- **Active (repository-grounded skills)**: `method:code2skill` (`arXiv:2609.05571`) — lift code units into verified skill records before interaction experience. ACE remains the playbook/memory default.
- **Active (System-One-controlled store)**: `method:jev-mem` (`arXiv:2609.23986`) — typed control plane for typing, routing, budget, traversal, scoring, stop; System Two only for hard reasoning. LoCoMo judge 0.777. Does not replace ACE or Code2Skill.
- **Active (read-time curator)**: `method:jitmem` (`arXiv:2609.27334`) — keep raw trajectories; curate at read time from immediate task success. ALFWorld/WebShop/τ² +16.2/+16.3/+3.9 vs write-time baselines. Does not retarget ACE.
- **Active (recurrent reflection harness, not this playbook default)**: `method:reharness` (`arXiv:2610.12668`) on `task:agent-continual-learning`. Edits retrieved reflections after the instance. Does not replace ACE, Code2Skill, or Jev-Mem.
- **Gotcha (memory tax)**: `paper:memory-tax` (`arXiv:2610.34073`). Eleven memory systems vs naive RAG; many underperform two-round RAG. Keep a raw-history retrieval path. Complements paper:luck-carrying-lessons. Does not retarget ACE.
- **do_not_use**: recursive summary as the only long-context strategy.
