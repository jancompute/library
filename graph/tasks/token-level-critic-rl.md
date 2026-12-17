---
id: task:token-level-critic-rl
type: task
title: "Token-Level Advantage Estimation with Single-Sample Critics"
domain: "post-training"
summary: "Stabilizing single-response actor-critic reinforcement learning for LLMs with token-level advantage estimation without group sampling."
current_sota:
  - method: method:bpco
    as_of: "2026-08-27"
    benchmark: "Mathematical Reasoning & Rubric Evaluation (1.5B to 30B-A3B)"
    metric: "sample efficiency & accuracy at 1 sample/prompt"
    value: "Matches or exceeds group-relative GRPO baseline with 1 response per prompt"
    notes: "BPCO (2608.23566) actor-critic recipe with DPPO, bounded value head, MC targets, and length-adaptive GAE."
methods:
  - method:hprm
  - method:proximal-actor-critic
  - method:s3ac
  - method:probe-po
  - method:tppo
  - method:bpco
  - method:pact
  - method:sao
  - method:grpo
  - method:dapo
  - method:dr-grpo
  - method:slca-grpo
redirects:
  - when: "hindsight process RM / full-trajectory scoring mask (HPRM; not Actor-then-Critic / not BPCO default)"
    to: "method:hprm"
  - when: "BCE critic + proximal value smoothing (PAC; not Actor-then-Critic / not BPCO default)"
    to: "method:proximal-actor-critic"
  - when: "Stabilized Selective Scalable Actor-Critic for long-CoT (S3AC)"
    to: "method:s3ac"
  - when: "sparse prefix probes then redistributed GRPO credit (ProbePO), not a learned critic"
    to: "method:probe-po"
  - when: "Actor-then-Critic IS-aligned critic after axiomatic token credit"
    to: "method:pact"
  - when: "structural credit split for tool-call vs natural-language-summary tokens (not Actor-then-Critic)"
    to: "task:tool-agent-segment-credit"
  - when: "cumulative log-odds value parameterization (TPPO / Tracking-Value PPO)"
    to: "method:tppo"
last_reviewed: '2026-12-17'
tags:
  - post-training
  - rl-alignment
  - actor-critic
---

# Token-Level Advantage Estimation with Single-Sample Critics

## Problem Definition
Reinforcement learning alignment often relies on group-relative comparisons (such as GRPO) to circumvent training a value model, which requires generating 8 to 16 samples per prompt. Critic-based optimization enables single-response training with dense per-token advantages, but standard PPO implementations suffer from value unboundedness, normalization drift, and horizon mismatch.

## SOTA Recommendation (as of 2026-08-27)
- **Related hindsight process RM (not this critic default)**: `method:hprm` (`arXiv:2612.25436`) on `task:outcome-only-long-horizon-agent-rl`. Full-trajectory scoring mask; +11.7pp vs sparse / +5.7 Causal PRM. GitHub WLS04/HPRM empty. Distinct from BPCO / TIPS / VeriGate. Does not replace BPCO.
- **Optional BCE critic + proximal value smoothing (PAC; not Actor-then-Critic / not this first hop)**: `method:proximal-actor-critic` (`arXiv:2612.10857`). MUST NOT reuse slug `pact`. Qwen3-8B SearchGym 8×H100 vs GRPO 3.7× sample / 2.4× wall at ≥90% ID; peak ID 97.2 vs 93.9; OOD 43.9 vs 36.5 (+7.4); 3.1× fewer tokens (853 vs 2672); 26% fewer tool calls (5.3 vs 7.1). Distinct from BPCO / PACT / TPPO / S3AC. No public code. Mentions on `task:agentic-async-rl` / `task:outcome-only-long-horizon-agent-rl`. Does not replace BPCO.
- **Primary Method**: **BPCO** (`method:bpco`, `paper:bpco` `arXiv:2608.23566`) for robust single-sample actor-critic training with DPPO and bounded value heads.
- **Active Actor-then-Critic IS plug-in (not this first hop)**: `method:pact` (`arXiv:2609.26355`) axiomatic token credit then Actor-then-Critic with IS on the critic. Agentic-math avg 72.87%; SWE-Verified 67.4% (+3.8 SAO) is mention-only. Empty GitHub stub. Does not replace BPCO, CISPO, or SAO.
- **Not this task (structural tool/summary GRPO credit)**: `method:slca-grpo` on `task:tool-agent-segment-credit`. Does not replace BPCO or PACT.
- **Optional Tracking-Value PPO (not this first hop)**: `method:tppo` (`arXiv:2610.16794`). +7.0 / +8.4 vs PPO on Qwen3-4B/8B-Base math. Code LINs-lab/TPPO. HF Daily 2026-10-14. Distinct from `method:pact`. Does not replace BPCO or PACT.
- **Related critic-free sparse probes (not this learned-critic default)**: `method:probe-po` (`arXiv:2610.24515`) on `task:math-code-rl-dense`. Does not replace BPCO or PACT.
