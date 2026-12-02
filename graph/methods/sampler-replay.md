---
id: method:sampler-replay
type: method
title: Sampler Replay
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'refresh vs reweight for lag vs engine discrepancy / leak from top-K logp (Grace; not Sampler Replay)'
  reason: 'Sampler Replay trains the sampler via replay; Grace refreshes or reweights the trainer from leak'
  use_instead: method:grace
- when: 'FP4 RL train-side vs rollout-side quantization mismatch (TRACE / TRIAGE default)'
  reason: 'TRACE/TRIAGE remain that first hop; Sampler Replay trains the sampler via replay, not QAT or direction-aware clip'
  use_instead: method:trace
- when: 'shared-Gumbel sampler/trainer token substitution (Gumbel Substitution)'
  reason: 'Gumbel Substitution substitutes tokens; Sampler Replay replays hidden states/logits/routing'
  use_instead: method:gumbel-substitution
- when: 'discrepancy-lag correction of sampler/trainer mismatch (DLC)'
  reason: 'DLC splits numerical discrepancy from policy lag; Sampler Replay is a gradient approximation via replay'
  use_instead: method:dlc
- when: 'reverse-KL score centering for async/off-policy IS (RSC)'
  reason: 'Score centering is a special case of Sampler Replay (logits only); RSC is reverse-KL centering of IS'
  use_instead: method:rsc
- when: 'single-turn dense math/code Pass@1 RLVR'
  reason: 'CISPO remains Pass@1; Sampler Replay is a TIM gradient approximation, not the CISPO loss'
  use_instead: method:cispo
assumptions:
- 'RLVR host with a distinct sampler. Replays hidden states, logits, and routing in the trainer forward. Score centering is logits-only special case. No public GitHub as of 2026-12-01.'
last_reviewed: '2026-12-02'
papers:
- paper:grace
- paper:sampler-replay
recipes:
- recipe:sampler-replay
claims:
- benchmark: 'RLVR under quantization / weight perturbation / staleness TIM'
  metric: 'training stability vs TIM baselines'
  value: 'outperforms strong TIM baselines; Score Centering is logits-only special case'
  baseline: 'trainer-side TIM corrections'
  date: '2026-12-01'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.41862'
  notes: 'Reframe: train the sampler, not the trainer. Mentions on task:math-code-rl-dense / task:agentic-async-rl. No public code. Does not replace TRACE / TRIAGE.'
tags:
- rl-alignment
- tim
- rlvr
- active
---

# Sampler Replay

## Method Overview
Train-inference mismatch is usually treated as an off-policy trainer problem. Sampler Replay instead treats the trainer as an approximate gradient for the sampler that will run at test time. It replays the sampler's hidden states, logits, and routing decisions in the trainer forward. Score centering is the logits-only special case.

## When to Use
- RLVR when sampler and trainer disagree (quantization, KV, staleness, weight perturbation) and you can replay sampler internals.

## When NOT to Use
FP4 grid alignment remains TRACE / TRIAGE. Token substitution remains Gumbel Substitution. Discrepancy-lag remains DLC. Reverse-KL IS centering remains RSC. Pass@1 remains CISPO.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does **not** replace `method:trace`, `method:triage`, `method:gumbel-substitution`, `method:dlc`, `method:rsc`, or `method:cispo`. Does **not** supersede `paper:score-centering-pg`.

## Gotchas & Failure Modes
- Needs sampler internals (hidden states / logits / routing), not just tokens.
- Abstract reports qualitative TIM wins; no public numbers table at ingest.
- No public train code as of 2026-12-01.
