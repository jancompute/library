---
id: method:content-clipping
type: method
title: Content Clipping
category: data-curriculum
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'single-turn dense math/code Pass@1 RLVR (CISPO)'
  reason: 'CISPO remains Pass@1; Content Clipping rewrites or filters gradient-norm spike batches'
  use_instead: method:cispo
- when: 'asymmetric reread / outcome-gated reread credit (ARG; not Pass@1 CISPO / not Cliff / not GMTS)'
  reason: 'ARG reweights failed mixed-group tokens; Content Clipping edits the data source'
  use_instead: method:arg
- when: 'adaptive group number against endogenous forgetting (AGN; not Pass@1 CISPO / not TAR / not endogenous-forgetting-rl)'
  reason: 'AGN reallocates GRPO group budget; Content Clipping is a data-source rewrite/filter'
  use_instead: method:agn
- when: 'chat / instruct SFT without a gradient-spike rewrite loop'
  reason: 'OLMo-3 remains the open instruct stack; Content Clipping is an optional SFT/GRPO data-source stabilizer'
  use_instead: method:olmo-3
assumptions:
- 'Localize OOD gradient-norm spikes, then rewrite or filter the batches. Distinct from CISPO / ARG / AGN / OLMo-3. No public GitHub as of 2026-12-09 (`code_status: none`).'
last_reviewed: '2026-12-09'
papers:
- paper:content-clipping
recipes:
- recipe:content-clipping
claims:
- benchmark: 'Qwen3.5-9B GRPO AIME 2024 / 2025 / Omega'
  metric: 'pass@1 vs unclipped GRPO'
  value: 'AIME 2024 64.6→82.3 / AIME 2025 56.0→78.7 (+17.7 / +22.6 pp); Omega +7.9'
  baseline: 'unclipped GRPO 64.6 / 56.0'
  date: '2026-12-09'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.12169'
  notes: 'Self-agents distill spike batches into a rewrite/filter judge. Distinct from CISPO / ARG / AGN. No public code. Mention on task:instruct-sft-alignment.'
- benchmark: 'SFT gradient-norm and downstream'
  metric: '95th-percentile grad-norm / downstream'
  value: '−22.6% 95th-pct grad-norm; downstream 45.8→47.4'
  baseline: 'unclipped SFT'
  date: '2026-12-09'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.12169'
  notes: 'Same data-source loop on SFT. Does not replace OLMo-3.'
tags:
- data-curation
- grpo
- sft
- active
---

# Content Clipping

## Method Overview
Content Clipping treats training instability as a data-source problem. Out-of-distribution gradient-norm spikes mark the batches to diagnose; self-agents rewrite or filter the offending examples.

## When to Use
- GRPO or SFT runs that spike in gradient norm and collapse, when optimizer clipping is not the intended fix.

## When NOT to Use
Pass@1 remains `method:cispo`. Failure-only reread credit remains `method:arg`. Group-budget reallocation remains `method:agn`. Open instruct remains `method:olmo-3`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:math-code-rl-dense` with a mention on `task:instruct-sft-alignment`. Distinct from CISPO / ARG / AGN / OLMo-3. Does **not** replace CISPO or OLMo-3.

## Gotchas & Failure Modes
- This edits data, not the optimizer. Do not retarget CISPO.
- No public GitHub as of 2026-12-09.
