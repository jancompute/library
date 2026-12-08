---
id: method:agn
type: method
title: AGN
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'single-turn dense math/code Pass@1 RLVR (CISPO)'
  reason: 'CISPO remains Pass@1; AGN is a fixed-budget group reallocation against within-task forgetting'
  use_instead: method:cispo
- when: 'endogenous forgetting in on-policy RL / successful-trajectory replay'
  reason: 'That paper is a forgetting gotcha plus successful-trajectory replay; AGN reallocates G without extra answers'
  use_instead: paper:endogenous-forgetting-rl
- when: 'adaptive replay for RLVR reasoning diversity (TAR)'
  reason: 'TAR is diversity replay; AGN cuts update noise by moving answers off decided prompts'
  use_instead: method:tar-rlvr
assumptions:
- 'On-policy GRPO/Dr.GRPO/PPO/DAPO near the accuracy plateau. Distinct from endogenous-forgetting-rl / TAR. No public GitHub as of 2026-12-08.'
last_reviewed: '2026-12-08'
papers:
- paper:agn
recipes:
- recipe:agn
claims:
- benchmark: 'Qwen3-0.6B Dr.GRPO at 3× default LR (3e-6)'
  metric: 'within-task forgetting / val acc vs Dr.GRPO'
  value: 'removes 2/3 of forgetting; +2.4 val acc'
  baseline: 'Dr.GRPO at 3e-6'
  date: '2026-12-08'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.11064'
  notes: 'Also Qwen3-1.7B / Llama-3.2-1B-Instruct / PPO / DAPO. Distinct from endogenous-forgetting-rl / TAR. No public code.'
tags:
- grpo
- forgetting
- rlvr
- active
---

# AGN

## Method Overview
Adaptive Group Number switches on near the plateau and moves a fixed answer budget from decided (all-correct or all-wrong) prompts onto undecided ones. A second-moment correction stops Adam from scaling the remaining noise back up.

## When to Use
- GRPO/Dr.GRPO after accuracy has plateaued and within-task forgetting is rising with learning rate.

## When NOT to Use
Pass@1 remains `method:cispo`. Successful-trajectory replay remains `paper:endogenous-forgetting-rl`. Diversity replay remains `method:tar-rlvr`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:math-code-rl-dense`. Distinct from endogenous-forgetting-rl / TAR. Does **not** replace CISPO.

## Gotchas & Failure Modes
- Most forgetting builds after the first 90% of val-acc gain. Do not turn AGN on at step 0.
- No public GitHub as of 2026-12-08.
