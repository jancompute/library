---
id: method:cair
type: method
title: CaIR
category: rl-algorithm
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'train expected success under a distribution over test-time sampling budgets (BDRL; not CaIR)'
  reason: 'CaIR is an intra-group consensus bonus; BDRL reweights prompts by expected success under a budget distribution'
  use_instead: method:bdrl
- when: 'single-turn dense math/code Pass@1 RLVR'
  reason: 'CISPO remains Pass@1; CaIR is an exploration bonus on a GRPO/DAPO host'
  use_instead: method:cispo
- when: 'novelty-rewarded explorer policies distilled into a student without novelty (ExpDis)'
  reason: 'ExpDis trains a separate explorer; CaIR bonuses intra-prompt diversity on the same policy'
  use_instead: method:expdis
- when: 'routed off-mode GRPO diversity (ROAM-GRPO; not Pass@1 CISPO)'
  reason: 'ROAM-GRPO mines off-mode approaches; CaIR clusters on-policy rollouts'
  use_instead: method:roam-grpo
- when: 'adaptive replay for RLVR reasoning diversity (TAR)'
  reason: 'TAR is replay; CaIR is an on-batch cluster bonus'
  use_instead: method:tar-rlvr
- when: 'Pass@K / coverage / no-backward rather than Pass@1'
  reason: 'ES-reasoning remains Pass@K; CaIR is a GRPO-host bonus'
  use_instead: method:es-reasoning
assumptions:
- 'Outcome verifier plus an auxiliary LLM for correlation clustering. β=1.0. Code shi-rq/CaIR (`code_status: released`). Distinct from CISPO / ExpDis / ExPPO / ROAM-GRPO / TAR.'
last_reviewed: '2026-12-11'
papers:
- paper:cair
recipes:
- recipe:cair
claims:
- benchmark: 'AIME2025 Qwen3-8B mixed training vs GRPO / DAPO (Table 1)'
  metric: 'Pass@1 / Pass@256'
  value: '42.2 / 81.6 vs GRPO 36.5 / 67.8 vs DAPO 41.3 / 77.4'
  baseline: GRPO / DAPO
  date: '2026-12-11'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.16560
  notes: 'Does not replace CISPO. MATH mixed Qwen3-8B Pass@1 89.3 vs GRPO 88.6 / DAPO 89.5.'
- benchmark: 'Codeforces Qwen2.5-Coder-7B-Instruct; SuperGPQA Llama-3-8B-Instruct (Table 1)'
  metric: 'Pass@1 / Pass@16'
  value: 'Codeforces 24.1 / 40.5 vs GRPO 17.0 / 25.5 vs DAPO 22.3 / 34.0; SuperGPQA 35.5 / 54.2 vs 32.8 / 52.0 vs 34.1 / 49.3'
  baseline: GRPO / DAPO
  date: '2026-12-11'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.16560
  notes: 'Table 2 AIME2025 Pass@256 Qwen3-1.7B / 4B / 8B 60.3 / 78.1 / 81.6 vs GRPO 50.6 / 66.8 / 67.8.'
tags:
- rlvr
- exploration
- diversity
- active
---

# CaIR

## Method Overview
Cluster a GRPO/DAPO group with an auxiliary LLM. \(r_{\mathrm{in}}=(N-|C_p|)/(N-1)\). Scale the verifier reward: \(r=r_{\mathrm{ex}}(1+\beta r_{\mathrm{in}})\). \(\beta=1.0\). Qwen3-0.6B-AUX distilled from Qwen3-32B.

## When to Use
- Outcome RLVR where Pass@K / intra-prompt diversity is starving and you can afford an auxiliary clusterer.

## When NOT to Use
Pass@1 kernel remains `method:cispo`. Separate explorer then distill remains `method:expdis`. Off-mode mining remains `method:roam-grpo`. Replay remains `method:tar-rlvr`. Pass@K first hop remains `task:passk-reasoning-coverage`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:math-code-rl-dense` with a mention on `task:passk-reasoning-coverage`. Distinct from CISPO / ExpDis / ExPPO / ROAM-GRPO / TAR. Does **not** replace CISPO.

## Gotchas & Failure Modes
- **code: released** shi-rq/CaIR as of 2026-12-11.
- MATH mixed Pass@1 vs DAPO is 89.3 vs 89.5; the headline is AIME / code Pass@K.
- Auxiliary LLM is extra inference; 0.6B AUX is the paper default.
