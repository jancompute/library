---
id: method:suffice
type: method
title: SuffiCE
category: agent-recursion
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'long tool/web/SWE trajectory with folding (FoldGRPO default)'
  reason: 'FoldGRPO remains folding first hop; SuffiCE is a local suffix-compatibility reward on summaries'
  use_instead: method:foldgrpo
- when: 'behavior-distortion compaction RL (RECAP; not FoldGRPO folding / not RLM)'
  reason: 'RECAP trains summaries so compact history preserves post-compaction actions via KL; SuffiCE scores suffix likelihood'
  use_instead: method:recap
- when: 'outcome-only long-horizon interactive agent RL'
  reason: 'CANOPY remains coverage default; SuffiCE is compaction credit, not sparse-outcome scale'
  use_instead: method:canopy
- when: 'trained compaction notes inside a 20K window (MEMENTO)'
  reason: 'MEMENTO trains notes inside a window; SuffiCE is a local RL reward for summaries'
  use_instead: method:memento
assumptions:
- 'Deferred summarization plus suffix-compatibility. Distinct from RECAP / FoldGRPO / MEMENTO / TACM / Mosaic. Code xxyQwQ/SuffiCE as of 2026-12-02.'
last_reviewed: '2026-12-02'
papers:
- paper:suffice
recipes:
- recipe:suffice
claims:
- benchmark: 'Qwen3-4B / Qwen2.5-7B-Instruct ALFWorld / WebShop / SciWorld'
  metric: 'success / score vs GRPO+compaction'
  value: '87.6%/97.1% ALFWorld; 84.4%/89.0% WebShop; 79.6%/85.1% SciWorld; +2.6 to +7.3 pp'
  baseline: 'GRPO with compaction'
  date: '2026-12-02'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.41420'
  notes: '+5.7% per-step training time. Distinct from RECAP / FoldGRPO. Code xxyQwQ/SuffiCE. HF Daily leftover 2026-12-01.'
tags:
- agentic
- compaction
- rl-alignment
- active
---

# SuffiCE

## Method Overview
SuffiCE postpones applying a generated summary while the agent continues under the original context. Compatibility scoring then compares the likelihood of that reference suffix under original vs compacted contexts and uses the gap as a local reward for the summary.

## When to Use
- Compaction-integrated agentic RL when sparse outcome rewards cannot tell a bad summary from a bad action.

## When NOT to Use
Folding first hop remains `method:foldgrpo`. Behavior-distortion compaction remains `method:recap`. Coverage default remains `method:canopy`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:long-horizon-tool-agent` with a mention on `task:outcome-only-long-horizon-agent-rl`. Distinct from RECAP / FoldGRPO / MEMENTO / TACM / Mosaic. Does **not** replace FoldGRPO or RECAP.

## Gotchas & Failure Modes
- Deferred summarization adds a short uncompacted window before the summary is applied.
- +5.7% per-step training time vs compaction GRPO.
