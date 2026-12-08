---
id: method:arg
type: method
title: ARG
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'single-turn dense math/code Pass@1 RLVR (CISPO)'
  reason: 'CISPO remains Pass@1; ARG is failure-only reread credit on grounded GRPO'
  use_instead: method:cispo
- when: 'first-mistake process credit (Cliff)'
  reason: 'Cliff is Pitfall Step prefix/suffix advantages; ARG is unsupported-span reread on mixed-group failures'
  use_instead: method:cliff
- when: 'RLVR token-filter plug-in (GMTS)'
  reason: 'GMTS keeps top-20% tokens by |E·ω|; ARG reweights failed mixed-group tokens by a frozen reread tagger'
  use_instead: method:gmts
- when: 'entropy-rank token keep-mask on DAPO/GRPO (CreditFilter)'
  reason: 'CreditFilter is an entropy-rank keep-mask; ARG is outcome-gated reread credit'
  use_instead: method:creditfilter
assumptions:
- 'GRPO/Dr.GRPO on grounded generation with a frozen reread span tagger. Distinct from Cliff / GMTS / CreditFilter / MCPO / SLCA-GRPO. Code: ModeLiberaL/asymmetric-reread-grpo (`code_status: released`).'
last_reviewed: '2026-12-08'
papers:
- paper:arg
recipes:
- recipe:arg
claims:
- benchmark: 'Qwen2.5-1.5B/3B, Llama-3.2-3B grounded RLVR (252 runs)'
  metric: 'all-fact acc / commission vs Uniform'
  value: '67.88→75.29 (+7.42 pp); commission −8.58 pp; 1.39% overhead'
  baseline: 'Uniform Dr.GRPO 67.88 acc / 27.42 commission'
  date: '2026-12-08'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.11646'
  notes: 'Failure-only mean-one reread weights. Distinct from Cliff / GMTS / CreditFilter / MCPO / SLCA-GRPO. Code ModeLiberaL/asymmetric-reread-grpo.'
tags:
- grpo
- credit-assignment
- rlvr
- active
---

# ARG

## Method Overview
Asymmetric-Reread-GRPO leaves successful, homogeneous, and parse-fail rollouts uniform. On syntactically valid mixed-group failures it applies centered weights \(w_{it}=1+p_{it}-\bar{p}_{i}\) from a frozen reread tagger.

## When to Use
- Grounded GRPO where mixed failures punish supported tokens under a uniform sequence advantage.

## When NOT to Use
Pass@1 remains `method:cispo`. First-mistake prefix/suffix credit remains `method:cliff`. Token keep-masks remain `method:gmts` / `method:creditfilter`. Tool vs summary split remains `method:slca-grpo`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:math-code-rl-dense`. Distinct from Cliff / GMTS / CreditFilter / MCPO / SLCA-GRPO. Does **not** replace CISPO.

## Gotchas & Failure Modes
- Do not reread successful rollouts. Symmetric-Reread costs 2.25× and trails ARG.
- Code: github.com/ModeLiberaL/asymmetric-reread-grpo as of 2026-12-08.
