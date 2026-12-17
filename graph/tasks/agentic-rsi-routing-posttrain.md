---
id: task:agentic-rsi-routing-posttrain
type: task
title: "Agentic RSI Routing-Harness Post-Training"
domain: "post-training"
summary: "Post-train an agent-native model from routing-harness traces: capability-demand curriculum, routing-guided OPD, and evaluation-selection-update loops toward recursive self-improvement. Not a SWE harness, not SAO, not CANOPY, not Iris."
scope: "Agentic post-training that converts routing-harness records (predicted demand, selected tier, interaction) into SFT curriculum and routing-guided OPD, then reallocates the next mix from capability feedback."
out_of_scope:
  - "SWE issue-to-patch harness (mini-SWE-agent)"
  - "Async tool-latency / straggler RL (SAO)"
  - "AppWorld outcome-only coverage / anti-drift (CANOPY)"
  - "Live-web multi-hop search-agent climbing (Iris)"
  - "Single-turn dense math/code RLVR (CISPO)"
  - "Text-only single-teacher distillation default (OPD)"
  - "Regularized harness RSI with a frozen backbone (RRSI)"
  - "Harness distillation into weights under a fixed target harness (Harness-Zero)"
  - "Recursive self-rewrite of a research-agent harness (AIDE2)"
  - "Harness curriculum as a non-stationary bandit over failure-pattern arms (ActiveSaddler)"
redirects:
  - when: "multi-objective harness RSI via evolving Pareto frontier + NavSkill (NavRSI; not routing-guided OPD)"
    to: "method:navrsi"
  - when: "blackbox-observation SFT-first RSI (Sage Evolve; not routing-guided OPD / not J-Zero)"
    to: "method:sage-evolve"
  - when: "criteria exposure / verifier leakage in embodied RSI"
    to: "paper:criteria-exposure"
  - when: "first-vs-last RSI comparisons mislead on web-search (RHI)"
    to: "paper:rhi-web-search"
  - when: "frozen-weight 7-layer search harness RSI (SearchEvo; not routing-guided OPD)"
    to: "method:searchevo"
  - when: "RSI-Craft post-train env gym (RSI-Dojo; not routing-guided OPD)"
    to: "method:rsi-dojo"
  - when: "harness scaling / train through a factorized harness space (Harness Scaling)"
    to: "method:harness-scaling"
  - when: "alternating harness+policy optimization (Self-HPO), not routing-guided OPD"
    to: "method:self-hpo"
  - when: "build a SWE / issue-to-patch harness rather than post-train from routing traces"
    to: "task:software-engineering-agent-harness"
  - when: "variable environment latency / async stragglers, not RSI routing post-train"
    to: "task:agentic-async-rl"
  - when: "outcome-only long-horizon agent RL (AppWorld coverage / anti-drift or rubric credit)"
    to: "task:outcome-only-long-horizon-agent-rl"
  - when: "train a live-web multi-hop search agent (SFT-RL climbing)"
    to: "task:web-search-agent-rl"
  - when: "single-turn math/code Pass@1 RLVR"
    to: "task:math-code-rl-dense"
  - when: "single-teacher text distillation without a routing harness"
    to: "task:student-distillation"
  - when: "token-efficient Pi harness mechanisms from auto-research, not routing-harness OPD"
    to: "task:agent-harness-runtime"
  - when: "regularized harness RSI with a frozen backbone, not routing-guided OPD"
    to: "method:rrsi"
  - when: "distill optimized-harness behaviors into weights under a fixed target harness"
    to: "task:harness-distillation"
  - when: "recursive self-rewrite of a research-agent harness, not routing-guided OPD"
    to: "method:aide2"
  - when: "harness curriculum as a non-stationary bandit over failure-pattern arms"
    to: "method:activesaddler"
current_sota:
  - method: method:neohorse-1
    as_of: "2026-09-09"
    benchmark: "10-bench macro (agentic / coding / IF) vs Qwen3.5 same size"
    metric: "macro-average"
    value: "4B 58.94→64.87; 9B 65.60→69.04"
    notes: "NeoHorse-1 (2609.08183). First hop for routing-harness RSI post-train only. Does not replace mini-SWE-agent, SAO, CANOPY, Iris, CISPO, or OPD."
methods:
  - method:navrsi
  - method:sage-evolve
  - method:searchevo
  - method:rsi-dojo
  - method:harness-scaling
  - method:self-hpo
  - method:neohorse-1
  - method:mini-swe-agent
  - method:sao
  - method:canopy
  - method:iris
  - method:opd
  - method:harness-onpolicy-correction
  - method:sol-pi
  - method:rrsi
  - method:harness-zero
  - method:aide2
  - method:activesaddler
last_reviewed: '2026-12-17'
tags:
  - post-training
  - agentic
  - rsi
  - routing
  - neohorse
---

# Agentic RSI Routing-Harness Post-Training

## Problem Definition
Recursive self-improvement needs a concrete loop: observe capability demand from a deployed routing harness, convert traces into training examples, admit them, curriculum-train, then reallocate the next mix from evaluation. Nearby shelves (SWE harness, async stragglers, AppWorld coverage, live-web search, Pass@1 RLVR, plain OPD) do not own this loop.

## Evaluation Protocol
- **Primary Benchmarks**: harness agents (QwenClawBench, PinchBench, WorkBuddy, VitaBench, τ²-Bench), tool use (BFCL v4), coding (HumanEval, LiveCodeBench v6), instruction following (IFBench, IFEval). Macro-average vs same-size base.
- **Evaluation Pitfalls**: Do not mix this with SWE-bench harness choice. Routing-guided OPD is a curriculum on OPD, not a replacement of `method:opd`.

## SOTA Recommendation (as of 2026-09-09)
- **Related multi-objective harness RSI (not this first hop)**: `method:navrsi` (`arXiv:2612.25663`) on `task:agent-harness-runtime`. Frozen-weight Pareto+NavSkill search. Highest HV in 23/30. Code UCSB-AI/NavRSI. Does not replace NeoHorse-1.
- **Gotcha (criteria exposure)**: `paper:criteria-exposure` (`arXiv:2611.08318`). Reading the verifier scores $51.6\%$ vs $27.8\%$ under original criteria and $45.0\%$ vs $47.2\%$ under instruction-faithful criteria. Skills transfer poorly. Does not retarget NeoHorse-1.
- **Gotcha (first-vs-last RSI on web-search)**: `paper:rhi-web-search` (`arXiv:2612.14010`). First-versus-last RHI scores look like progress; intermediate checkpoints do not. Complements `paper:harness-elicitation-expansion`. Does not retarget NeoHorse-1 or SearchEvo.
- **Related frozen-weight search harness RSI (not this first hop)**: `method:searchevo` (`arXiv:2612.15230`) on `task:agent-harness-runtime`. 9B DRACO 52.85 (+10.09). Distinct from routing-guided OPD. Does not replace NeoHorse-1.
- **Optional RSI-Craft env gym (not this first hop)**: `method:rsi-dojo` (`arXiv:2611.03698`). 281 post-train envs; SFT Qwen3.5-9B / Qwen3.6-35B-A3B +8.74 / +16.87 PostTrainBench. No public code. Does not replace NeoHorse-1.
- **Primary Method**: **NeoHorse-1** (`method:neohorse-1`, `paper:neohorse-1` `arXiv:2609.08183`). Code: TokenRhythm/NeoHorse. Weights: hf.co/collections/TokenRhythm/neohorse-1.
- **Not This Task**: `method:mini-swe-agent` remains the SWE harness; `method:sao` remains async; `method:canopy` remains AppWorld; `method:iris` remains search-agent climbing; `method:cispo` remains Pass@1; `method:opd` remains text distill.
- **Gotcha (evolved-harness full-traj SFT)**: `method:harness-onpolicy-correction` (`arXiv:2609.09134`). Does not replace NeoHorse-1.
- **Not this task (Pi token-efficiency extension)**: `method:sol-pi` (`arXiv:2609.20519`) on `task:agent-harness-runtime`. Harness RSI that yields Pi mechanisms, not a routing-guided weight curriculum.
- **Active regularized harness RSI (frozen backbone, not this first hop)**: `method:rrsi` (`arXiv:2609.24972`) on `task:agent-harness-runtime`. Does not replace NeoHorse-1.
- **Not this task (harness distillation into weights)**: `method:harness-zero` on `task:harness-distillation`. Agent-as-harness SFT, not routing-guided OPD.
- **Active recursive harness RSI (not this first hop)**: `method:aide2` (`arXiv:2609.26457`) on `task:agent-harness-runtime`. Accepted rewrite is the next incumbent codebase. Does not replace NeoHorse-1, RRSI, omp2, or Harness-Zero.
- **Active harness curriculum (not this first hop)**: `method:activesaddler` (`arXiv:2610.00906`) on `task:agent-harness-runtime`. Failure-pattern bandit over training scenarios. Does not replace NeoHorse-1, RRSI, AIDE2, or omp2.
