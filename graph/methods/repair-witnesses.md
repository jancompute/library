---
id: method:repair-witnesses
type: method
title: Repair Witnesses
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'single-turn dense math/code Pass@1 RLVR'
  reason: 'CISPO remains Pass@1; Repair Witnesses supervise failed GRPO rollouts with nearest verified programs'
  use_instead: method:cispo
- when: 'policy-compatible joint decoding when all rollouts fail (PICO)'
  reason: 'PICO jointly decodes a silent group; Repair Witnesses retrieve a verified program as an SFT target'
  use_instead: method:pico
- when: 'multi-model / all-fail group salvage by peer trajectory exchange (GRAFT)'
  reason: 'GRAFT mixes peer trajectories; Repair Witnesses are teacher-free nearest-program SFT'
  use_instead: method:graft
- when: 'all-fail GRPO splice salvage (SPLICE)'
  reason: 'SPLICE splices frozen-proposal options; Repair Witnesses do not splice rollouts'
  use_instead: method:splice
assumptions:
- 'Code-repair RLVR with a programmatic checker. Bank bootstraps from the policy''s own passing proposals. Canonical token edit distance. No public GitHub as of 2026-11-30.'
last_reviewed: '2026-11-30'
papers:
- paper:repair-witnesses
recipes:
- recipe:repair-witnesses
claims:
- benchmark: 'HumanEval+ T=0.2 repair, 19 settings (1.7B–32B)'
  metric: 'pass rate vs GRPO'
  value: '73.2–82.2%, 37.1–58.2 points above GRPO; 19/19 wins'
  baseline: 'GRPO'
  date: '2026-11-30'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.35651'
  notes: '78–98% of GRPO updates have all-zero advantages on HumanEval+. No public code.'
- benchmark: 'Qwen3-14B self-bootstrapped Hanoi-Hard'
  metric: 'pass / verifier calls / GPU'
  value: '93.6% in 230 calls vs GRPO 68.3% in 1,600; 6.5× less GPU time'
  baseline: 'GRPO'
  date: '2026-11-30'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2611.35651'
  notes: 'Cold-start with a self-generated program: MBPP+ Qwen3-1.7B 52.1% vs GRPO 0.9%; LCB Qwen3-8B 47.1% vs 3.8%.'
tags:
- rl-alignment
- code-repair
- all-fail
- active
---

# Repair Witnesses

## Method Overview
Repair Witnesses supervise each failed GRPO proposal with the nearest verified program in a bank under canonical token edit distance. The bank bootstraps from the model's own passing proposals; no teacher or gold reference is required. Offline, online, and success-projected operating points share one retrieval rule.

## When to Use
- Code-repair RLVR where GRPO groups are mostly all-fail and a verified program bank can be self-bootstrapped.

## When NOT to Use
Pass@1 dense math/code remains CISPO. Silent-group joint decoding remains PICO. Peer-trajectory salvage remains GRAFT. Splice salvage remains SPLICE.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does **not** replace `method:cispo`, `method:verigate`, `method:splice`, `method:graft`, `method:pico`, or `method:srd`.

## Gotchas & Failure Modes
- Needs a programmatic checker and at least some passing programs to seed the bank.
- No public train code as of 2026-11-30.
- Not a VeriGate process-gating recipe.
