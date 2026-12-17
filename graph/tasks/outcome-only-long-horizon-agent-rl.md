---
id: task:outcome-only-long-horizon-agent-rl
type: task
title: "Outcome-Only Long-Horizon Agent RL"
domain: "post-training"
summary: "Train a long-horizon interactive agent from sparse end-of-task verification (or, when no checker exists, from rubric credit) without denser step rewards, SFT priors, or multi-agent scaffolding."
scope: "Policy training for multi-turn agents judged only at episode end, where the failure modes are signal starvation (all-success / all-fail groups) and policy drift on a small revisited task pool. Includes the outcome-blind rubric variant when no programmatic checker exists."
out_of_scope:
  - "Async straggler / tool-latency RL (SAO)"
  - "Folding a long tool/web/SWE trajectory into a small active context (FoldGRPO)"
  - "Single-turn dense math/code RLVR (CISPO)"
  - "Building or choosing a SWE harness rather than training a policy (mini-SWE-agent)"
  - "Production harness kernel (omp2)"
  - "Live-web multi-hop search-agent training (Iris)"
  - "Data/env construction for coding-agent RL from source code (CodeMidas)"
  - "Multi-stage agent continual learning (ACLArena)"
redirects:
  - when: "hindsight process RM / full-trajectory scoring mask (HPRM; not CANOPY coverage / not TIPS / not VeriGate)"
    to: "method:hprm"
  - when: "progress-aware partial-rollout curriculum from execution feedback (PACE; not CANOPY coverage / not ReTerm / not method:pace)"
    to: "method:pace-curriculum"
  - when: "multi-orchestration GRPO pool / D-UCB orchestration curriculum (MORL; not CANOPY coverage / not SAO)"
    to: "method:morl"
  - when: "adaptive online task rewrite from traces (ArtRL; not CANOPY coverage / not CodeMidas / not TMin)"
    to: "method:artrl"
  - when: "off-policy hindsight distillation of teacher GRPO traces (OPHD; not CANOPY coverage / not live reverse-KL OPD)"
    to: "method:ophd"
  - when: "BCE critic + proximal value smoothing (PAC; not CANOPY coverage / not Actor-then-Critic)"
    to: "method:proximal-actor-critic"
  - when: "reasoning-induced action lock-in / reconsideration marker (ReActOPSD; not CANOPY coverage / not ActionOPD / not PivotOPD)"
    to: "method:reactopsd"
  - when: "robot-use LLM RL / tree-structured curriculum + staged context annealing (Neso; not CANOPY coverage / not TD-MPC2)"
    to: "method:neso"
  - when: "observation-masked GRPO / veil latest-obs update (VeilGRPO; not CANOPY coverage / not RECAP / not SuffiCE)"
    to: "method:veilgrpo"
  - when: "adaptive env-pool / academic-compute terminal RL (TMin; not CANOPY coverage / not CodeMidas factory)"
    to: "method:tmin"
  - when: "adaptive OPD for multi-turn agents / prefix replay of teacher histories (AdaOPD; not CANOPY coverage / not CARE-OPD)"
    to: "method:adaopd"
  - when: "deferred summarization + suffix-compatibility local reward (SuffiCE; not CANOPY coverage / not FoldGRPO / not RECAP)"
    to: "method:suffice"
  - when: "short-horizon lookahead at teacher-student action disagreements (LookAheadOPD; not CANOPY coverage / not Delta-OPD)"
    to: "method:lookaheadopd"
  - when: "progress-aware FKL/RKL from answer-readiness (Delta-OPD; not CANOPY coverage / not LookAheadOPD)"
    to: "method:progress-aware-opd"
  - when: "graph-grounded skill evolution without extra LLM generation (G-Skill; not CANOPY coverage / not ACE playbook)"
    to: "method:g-skill"
  - when: "preregistered TreeOPSD replication / posterior vs clipped TreePO"
    to: "paper:treeopsd-replication"
  - when: "all-fail GRPO splice salvage (SPLICE; not GRAFT / not Harness-S / not CANOPY coverage)"
    to: "method:splice"
  - when: "draft-then-act all-fail salvage (TRACE-GRPO; not CANOPY coverage / not SPLICE / not method:trace)"
    to: "method:trace-grpo"
  - when: "prefix-replay OPD (CARE-OPD; not CANOPY coverage / not CARE-PO)"
    to: "method:care-opd"
  - when: "RL with verifiable beliefs / simulator posterior commit-vs-continue (RLVB; not CANOPY coverage)"
    to: "method:rlvb"
  - when: "behavior-distortion compaction RL (RECAP; not CANOPY coverage)"
    to: "method:recap"
  - when: "action-only distill with empty think block / CoT-proxies (CoT-Proxy; not CANOPY coverage)"
    to: "method:cot-proxy"
  - when: "hide student thoughts from the OPD teacher / tail-only reverse-KL (Muted Distillation; not CANOPY coverage)"
    to: "method:muted-distillation"
  - when: "Neyman task budgets plus watershed forks (Weir; not CANOPY coverage)"
    to: "method:weir"
  - when: "black-box NL consult then privileged OPSD+RL (COPD; not CANOPY coverage)"
    to: "method:copd"
  - when: "skill-conditioned teacher rollouts then SFT (AutoMaster; not CANOPY coverage)"
    to: "method:automaster"
  - when: "reverse-KL score centering for off-policy agent IS (RSC; not CANOPY coverage)"
    to: "method:rsc"
  - when: "experience-calibrated OPD for multi-turn agents (ECOD; not CANOPY coverage)"
    to: "method:ecod"
  - when: "Experience-Handoff RL of ACE actor/reflector/curator (ACE-RL; not CANOPY coverage)"
    to: "method:acerl"
  - when: "state-contrast RL for multi-turn tool hallucination (StateAlign; not CANOPY coverage)"
    to: "method:statealign"
  - when: "AI-designed RLVR scaffolds / AutoScaffold (not CANOPY coverage)"
    to: "method:autoscaffold"
  - when: "verifiable RL misalignment / reward-context shortcuts (not CANOPY coverage)"
    to: "paper:verifiable-rl-misalignment"
  - when: "failure-only LCS action-sequence OPD (LCS-OPD; not CANOPY coverage)"
    to: "method:lcs-opd"
  - when: "environment-calibrated command-only OPSD (ECOS; not CANOPY coverage)"
    to: "method:ecos"
  - when: "controllable tool-call efficiency / anchored reference budget (CARE-PO)"
    to: "method:care-po"
  - when: "mine discarded GRPO checkpoints via HCN+LAD (Agentic-OPD; not coverage)"
    to: "method:agentic-opd"
  - when: "sibling-harness rescue of all-fail GRPO groups (Harness-S; not CANOPY coverage)"
    to: "method:harness-s"
  - when: "multi-view OPSD of skill memory (MDSkill; not AppWorld coverage)"
    to: "method:mdskill"
  - when: "subgoal-graph privileged OPSD (SGR-OPSD)"
    to: "method:sgr-opsd"
  - when: "decision-plane RL for executable actions (RLiD)"
    to: "method:rlid"
  - when: "tree Root/Branch allocator plus sibling/observation-group advantages (TSBPO)"
    to: "method:tsbpo"
  - when: "critical-step OPSD for agents (SCOPE; not Fisher SCOPE-OPSD, not T2I SCOPE)"
    to: "method:scope-agent-opsd"
  - when: "pairwise + rubric-criteria curriculum for non-verifiable domains (RcRL)"
    to: "method:rcrl"
  - when: "inactive rubric recovery (Teacher for unreachable, Critic for saturated; RuACT)"
    to: "method:ruact"
  - when: "capability-aware policy+rubric co-evolution (CoCA)"
    to: "method:coca"
  - when: "reward-adaptive co-evolution of policy and rubric (RACE)"
    to: "method:race-rubric"
  - when: "continuation-sharing action-value calibration (ConCal)"
    to: "method:concal"
  - when: "rubric precision objective against coverage-only verbosity (FORK; not ForkGRPO)"
    to: "method:fork-precision"
  - when: "progress-aware advantage shaping / Agentic Reference Graph (ProAS)"
    to: "method:proas"
  - when: "turn-scale advantage plus turn-level IS (MPO)"
    to: "method:mpo"
  - when: "when fine-grained process credit helps vs hurts (video-edit horizon)"
    to: "paper:credit-helps-hurts"
  - when: "conflict-aware joint RL and distillation (CORD)"
    to: "method:cord"
  - when: "effect-marginal policy optimization for long-horizon agents (EMPO)"
    to: "method:empo"
  - when: "Self-Credit agentic RL credit assignment (intra-group citation rescaling)"
    to: "method:self-credit"
  - when: "TrajEvolve hindsight credit assignment / trajectory evolution"
    to: "method:trajevolve"
  - when: "AtomSD self-distillation for agents (procedural atoms)"
    to: "method:atomsd"
  - when: "success-preserving agentic OPD overshoot (SPOD), not AppWorld coverage"
    to: "method:spod"
  - when: "just-in-time rubric training harness (HarnessRL), not CANOPY coverage"
    to: "method:harnessrl"
  - when: "tree-aware posterior self-distillation for long-horizon agent RL (TreeOPSD)"
    to: "method:treeopsd"
  - when: "Lean4 multi-level process rewards for SWE/terminal agent RL (Lean4AgenticRL)"
    to: "method:lean4-agentic-rl"
  - when: "executable oracle continuations from policy-reached states (SERO)"
    to: "method:sero"
  - when: "variable environment latency / async stragglers, not sparse-outcome coverage"
    to: "task:agentic-async-rl"
  - when: "the problem is context folding of a long tool trajectory, not the RL signal"
    to: "task:long-horizon-tool-agent"
  - when: "single-turn math/code Pass@1 RLVR"
    to: "task:math-code-rl-dense"
  - when: "build an agent loop rather than train a policy"
    to: "task:software-engineering-agent-harness"
  - when: "production engine (rewind, sandbox, remote, TUI)"
    to: "task:agent-harness-runtime"
  - when: "train a live-web multi-hop search agent (SFT-RL climbing)"
    to: "task:web-search-agent-rl"
  - when: "production post-train stack rather than sparse-outcome coverage"
    to: "task:frontier-rl-posttrain-stack"
  - when: "agentic RSI / routing-harness post-train, not AppWorld coverage"
    to: "task:agentic-rsi-routing-posttrain"
  - when: "noisy pairwise preference labels (PLC-DPO), not outcome-only agent RL"
    to: "task:direct-preference-alignment"
  - when: "data/env construction for coding-agent RL from source code"
    to: "task:coding-agent-rl-environment-construction"
  - when: "multi-stage agent capability stacking / continual learning"
    to: "task:agent-continual-learning"
  - when: "multi-turn agent OPD at pivotal early mistakes (prevent reverse-KL + recover forward-KL)"
    to: "method:pivotopd"
  - when: "act-first / reason-later multi-turn OPD (inverse dynamics + async full-response distill)"
    to: "method:actfirst-opd"
  - when: "branchy RLVR token cost; hindsight-divergence prefix reuse"
    to: "method:hdl"
  - when: "per-state shrinkage of step-level advantage for agentic RL (GiGPO-style groups)"
    to: "method:adastep"
  - when: "structured planning/subtask credit + local-context distillation for long-horizon agents"
    to: "method:scad"
  - when: "learning rubric rewards for rubric-based RL (vacuous credit)"
    to: "method:metarubric"
  - when: "hierarchical MoE routing control during agentic RL (operation-type experts)"
    to: "method:hierarchical-moe-routing-control"
  - when: "state-grounded on-policy distillation for multi-turn agents (matched interaction state, not student CoT)"
    to: "method:state-opd"
  - when: "matched-context group policy optimization (pairwise credit on sibling agent rollouts)"
    to: "method:mcgpo"
  - when: "hindsight-guided tree exploration and turn-level credit for multi-turn LLM agents"
    to: "method:treehca"
  - when: "branch-and-resample OPD at uncertain / teacher-disagreement tokens (protocol-boundary repair)"
    to: "method:branchopd"
  - when: "protocol-level rubrics so criteria cannot compensate (ProRubric)"
    to: "method:prorubric"
  - when: "Neyman prefix resampling on GiGPO-style agent groups (VSR)"
    to: "method:vsr"
  - when: "fork RL rollouts from the agent's own failure states (ReTerm)"
    to: "method:reterm"
  - when: "privileged representation OPSD after GRPO (PR-OPD / invisible advantage)"
    to: "method:pr-opd"
  - when: "action-level OPD without teacher token probabilities"
    to: "method:actionopd"
  - when: "single-rollout token credit via causal vs hindsight JSD (HP-RLVR)"
    to: "method:hp-rlvr"
  - when: "self-distillation methods vs GRPO on agent benches (no consistent win)"
    to: "paper:agentic-self-distill-reality"
  - when: "multi-turn RL mainly error recovery / long-horizon, not per-step quality"
    to: "paper:multi-turn-rl-budget"
current_sota:
  - method: method:canopy
    as_of: "2026-09-04"
    benchmark: "AppWorld Test-Normal / Test-Challenge TGC, Qwen3-14B (Feb 2026 leaderboard)"
    metric: "TGC mean@1"
    value: "86.9 / 67.6"
    notes: "CANOPY (2609.01245). Sparse outcome reward, n=32, KL-anchored on-policy. Does not replace SAO, FoldGRPO, CISPO, mini-swe-agent, or omp2-harness. DRACO is the outcome-blind rubric sibling, not a supersession."
methods:
  - method:hprm
  - method:pace-curriculum
  - method:morl
  - method:artrl
  - method:ophd
  - method:proximal-actor-critic
  - method:reactopsd
  - method:veilgrpo
  - method:tmin
  - method:neso
  - method:adaopd
  - method:suffice
  - method:lookaheadopd
  - method:progress-aware-opd
  - method:g-skill
  - method:splice
  - method:trace-grpo
  - method:care-opd
  - method:rlvb
  - method:recap
  - method:cot-proxy
  - method:muted-distillation
  - method:weir
  - method:copd
  - method:automaster
  - method:rsc
  - method:ecod
  - method:acerl
  - method:statealign
  - method:autoscaffold
  - method:lcs-opd
  - method:ecos
  - method:care-po
  - method:agentic-opd
  - method:harness-s
  - method:ruact
  - method:rcrl
  - method:mdskill
  - method:sgr-opsd
  - method:rlid
  - method:tsbpo
  - method:scope-agent-opsd
  - method:coca
  - method:race-rubric
  - method:concal
  - method:fork-precision
  - method:proas
  - method:mpo
  - method:cord
  - method:empo
  - method:self-credit
  - method:trajevolve
  - method:atomsd
  - method:spod
  - method:harnessrl
  - method:treeopsd
  - method:lean4-agentic-rl
  - method:sero
  - method:actionopd
  - method:hp-rlvr
  - method:prorubric
  - method:vsr
  - method:reterm
  - method:pr-opd
  - method:branchopd
  - method:state-opd
  - method:mcgpo
  - method:treehca
  - method:canopy
  - method:draco
  - method:sao
  - method:foldgrpo
  - method:cispo
  - method:mini-swe-agent
  - method:iris
  - method:t1-terminal-rl
  - method:evors
  - method:ddo
  - method:retireopd
  - method:actobs
  - method:codemidas
  - method:aclarena
  - method:pivotopd
  - method:actfirst-opd
  - method:hdl
  - method:adastep
  - method:scad
  - method:metarubric
  - method:hierarchical-moe-routing-control
last_reviewed: '2026-12-17'
tags:
  - post-training
  - agentic
  - outcome-only
  - long-horizon
  - canopy
  - draco
---

# Outcome-Only Long-Horizon Agent RL

## Problem Definition
Train a multi-turn interactive policy (AppWorld-style application operation, SWE repair, similar) when the only trustworthy label is end-of-episode verification — or, when no checker exists, a rubric scored once per trajectory. The typical failure of nearby methods is compensating around the policy (dense step rewards, SFT priors, skill libraries, orchestration) instead of restoring coverage and stopping drift.

Two siblings share this task and are not substitutes:
- **CANOPY**: programmatic checker exists; scale same-task exploration and KL-anchor so sparse outcome RL suffices.
- **DRACO**: no programmatic checker; dynamic rubrics plus closed-form step credit redistribution.

## Evaluation Protocol
- **Primary Benchmarks**: AppWorld TGC/SGC (Test-Normal, Test-Challenge); SWE-bench Verified resolve rate when transferring the same design principles; τ-bench for outcome-blind transfer.
- **Evaluation Pitfalls**: Do not mix training-free frontier harness numbers (HCL-GP / ASSAY) with trained-policy TGC. Do not treat AppWorld leaderboard wins as a reason to drop SAO for async training or mini-SWE-agent for the harness.

## SOTA Recommendation (as of 2026-09-04)

- **Optional hindsight process RM (not this coverage default)**: `method:hprm` (`arXiv:2612.25436`). Scoring token at each step reads the full trajectory in one forward pass. +11.7pp vs sparse / +2.6 BiPRM / +5.7 Causal PRM; ALFWorld/ScienceWorld/Endless-Terminal F1 vs causal +7.0/+4.1/+5.1. Mentions on `task:all-zero-verifier-groups` / `task:token-level-critic-rl`. GitHub WLS04/HPRM empty. Distinct from TIPS / VeriGate / BPCO. Does not replace CANOPY.
- **Related off-policy hindsight distill (not this coverage default)**: `method:ophd` (`arXiv:2612.08251`) on `task:student-distillation`. Qwen3-8B MOPHD (D) 38.9 vs GRPO 35.7. Distinct from OPD / Rollout Reuse. No public code. Does not replace CANOPY or OPD.
- **Related BCE critic + proximal value smoothing (not this coverage default)**: `method:proximal-actor-critic` (`arXiv:2612.10857`) on `task:token-level-critic-rl`. MUST NOT reuse slug `pact`. Qwen3-8B SearchGym 3.7× sample / 2.4× wall vs GRPO. Distinct from BPCO / PACT. No public code. Does not replace CANOPY.
- **Optional observation-masked GRPO (not this coverage default)**: `method:veilgrpo` (`arXiv:2612.05497`). Sample full-context trajectories; mask tool observations at the update and drop the next response. WebShop latest-obs 4.60%→43.87%; ALFWorld latest-step 16.42%→63.43%. Distinct from CANOPY / RECAP / SuffiCE / FoldGRPO. No public code. Mention on `task:agentic-async-rl`. Does not replace CANOPY.
- **Related academic-compute terminal RL / ZPD env-pool rotation (not this coverage default)**: `method:tmin` (`arXiv:2612.04874`) on `task:coding-agent-rl-environment-construction`. TMin-4B AVG 47.6 vs TMax-4B 48.4 (~20× cheaper). Distinct from CodeMidas / T1 / ReTerm / TerminalHorizon. Code joykirat18/Tmin. Does not replace CANOPY or CodeMidas.
- **Optional robot-use LLM RL (not this coverage default)**: `method:neso` (`arXiv:2612.02557`). Tree-structured curriculum, verifiable progress, staged context annealing; distill 27B RL into 4B then refine. LIBERO-Spatial 27B 0.2%→70.6%, 4B 71.6%. Mention on `task:visuomotor-servo-control`. Distinct from CANOPY / TD-MPC2 / RecreationWorld. No public code. Does not replace CANOPY or TD-MPC2.
- **Related adaptive prefix-replay of teacher histories (not this coverage default)**: `method:adaopd` (`arXiv:2612.00078`) on `task:student-distillation`. Adaptive history sampling plus token-prefix weights. Qwen3-30B-A3B-Instruct → Qwen3-8B 58.7 vs ReOPD 57.4 vs published online OPD 56.5. Distinct from CARE-OPD. Code announced. Does not replace CANOPY or OPD.
- **Related suffix-compatibility compaction reward (not this coverage default)**: `method:suffice` (`arXiv:2611.41420`) on `task:long-horizon-tool-agent`. Deferred summarization plus suffix-compatibility. Qwen3-4B / Qwen2.5-7B-Instruct ALFWorld 87.6%/97.1%. Distinct from RECAP / FoldGRPO. Code xxyQwQ/SuffiCE. Does not replace CANOPY or FoldGRPO.
- **Optional env-action lookahead OPD (not this coverage default)**: `method:lookaheadopd` (`arXiv:2611.38242`). Short-horizon progress at teacher/student env-action disagreements. ALFWorld / ScienceWorld / WebShop; 4B student > 30B teacher. Mention on `task:student-distillation`. Distinct from Delta-OPD / PivotOPD / CARE-OPD / State-OPD. No public code. Does not replace CANOPY or OPD.
- **Related progress-aware FKL/RKL OPD (not this coverage default)**: `method:progress-aware-opd` (`arXiv:2611.40952`) on `task:student-distillation`. OmniGAIA 40.8%→45.4%; budget exhaustion 15.3%→9.8%. Distinct from LookAheadOPD. Supplementary code only. Does not replace CANOPY or OPD.
- **Optional graph-grounded skill evolution (not this coverage default)**: `method:g-skill` (`arXiv:2611.36935`). Persistent task graphs; Task / Step Skills via reverse BFS; no extra LLM generation. Qwen2.5-3B WebShop 62.8±3.4→89.4±2.0; Qwen3-4B ALFWorld 38.7→77.6 with GRPO. Code XMUDeepLIT/G-Skill. Mention on `task:agent-memory`. Distinct from ACE / Code2Skill / MDSkill. Does not replace CANOPY.
- **Gotcha (preregistered TreeOPSD replication)**: `paper:treeopsd-replication` (`arXiv:2611.35156`). vs unclipped TreePO QA +3.76 [+2.81,+4.76], BC+ +3.45 with seed CIs including 0; posterior term 1.05% < 2%. vs clipped TreePO BC+ +0.08 [−1.24,+1.41]. Unclipped TreePO destabilizes. Does not retarget CANOPY.
- **Optional all-fail GRPO splice salvage (not this coverage default)**: `method:splice` (`arXiv:2611.34777`). Frozen proposal splices bounded options at a branch point; learner-conditioned continuations. +2.8–9.8pp vs GRPO on SWE-Verified and BrowseComp-Plus; +10.8pp graduation on initially failed SWE. Mentions on `task:all-zero-verifier-groups` / `task:agentic-async-rl`. Distinct from GRAFT / Harness-S / PICO / VeriGate. No public code. Does not replace CANOPY.
- **Related draft-then-act all-fail salvage (not this coverage default)**: `method:trace-grpo` (`arXiv:2612.14890`) on `task:all-zero-verifier-groups`. FrozenLake Qwen3-0.6B 0.706 vs GRPO 0.578; BFCL v4 Qwen3-8B 52.5 vs 45.0/40.0/45.0/42.5. MUST NOT reuse slug `trace`. Code Andyldm/trace-grpo. Does not replace CANOPY or VeriGate.
- **Related prefix-replay OPD (not this coverage default)**: `method:care-opd` (`arXiv:2611.34756`) on `task:student-distillation`. SWE-Verified 59.5% vs async online OPD; −45% E2E / −44% env actions. Distinct from CARE-PO. No public code. Does not replace CANOPY or OPD.
- **Optional verifiable-belief RL (not this coverage default)**: `method:rlvb` (`arXiv:2611.32884`). Simulator posterior over a hidden answer; never reads the written belief. +17.1% vs base; GRPO/PPO fall below base. Code declare-lab/RLVB. Does not replace CANOPY or CISPO.
- **Related behavior-distortion compaction RL (not this coverage default)**: `method:recap` (`arXiv:2611.31258`) on `task:long-horizon-tool-agent`. Qwen3.5-4B 32K BrowseComp-Plus +4.6 / SWE-Verified +4.3 vs GRPO. Code eth-medical-ai-lab/recap. Does not replace CANOPY or FoldGRPO.
- **Related action-only / CoT-proxy distill (not this coverage default)**: `method:cot-proxy` (`arXiv:2611.33148`) on `task:student-distillation`. Qwen3-4B AppWorld 7%→18% / 35%; closed teacher 7%→48%. No public code. Does not replace CANOPY or OPD.
- **Related muted-thought OPD (not this coverage default)**: `method:muted-distillation` (`arXiv:2611.28445`) on `task:student-distillation`. Hide student thoughts from the teacher; OfficeQA Pro / SpreadsheetBench tokens −57% / −53% vs OPD. No public code. Does not replace CANOPY or OPD.
- **Optional Neyman budgets plus watershed forks (not this coverage default)**: `method:weir` (`arXiv:2611.27570`). 3B/7B vs CAPO QA 32.18/37.85 vs 28.99/35.63; ALFWorld 84.83/87.81 vs 81.09/84.33; WebShop 78.47/81.90 vs 76.27/80.40; 0.71–0.72× tokens. CAPO is not a library node. No public code. Mention on `task:agentic-async-rl`. Does not replace CANOPY.
- **Related black-box communicative OPD (not this coverage default)**: `method:copd` (`arXiv:2611.23673`) on `task:student-distillation`. CAMG-II 4B 45.3→59.8 vs ActionOPD 51.2; TB 2.1 / SWE-Bench Pro V2 transfer. No public train code. Does not replace CANOPY or OPD.
- **Related skill-conditioned teacher SFT (not this coverage default)**: `method:automaster` (`arXiv:2611.26510`) on `task:student-distillation`. Skill-FT. Qwen3.5-4B/9B TB2.1 22.47→28.09 / 26.59→35.58. Code RUCAIBox/AutoMaster. Does not replace CANOPY.
- **Related reverse-KL score centering (not this coverage default)**: `method:rsc` (`arXiv:2611.21791`) on `task:agentic-async-rl`. AppWorld 14.04 vs SC 12.28 (+14.3%). GitHub BiEchi/rsc announced empty. Does not replace CANOPY. Does not supersede `paper:score-centering-pg`.
- **Optional experience-calibrated multi-turn OPD (not this coverage default)**: `method:ecod` (`arXiv:2611.18656`). Weights teacher losses by student-teacher comparison plus a temporal prior. Up to +4.06% vs OPD ALFWorld unseen; paired +6.20% / +7.05% WebShop. No public code. Mention on `task:student-distillation`. Does not replace CANOPY or OPD.
- **Related Experience-Handoff memory RL (not this coverage default)**: `method:acerl` (`arXiv:2611.16409`) on `task:agent-memory`. Freeze ACE; reward handoff artifacts by a downstream actor. Does not replace CANOPY or ACE.
- **Related state-contrast tool RL (not this coverage default)**: `method:statealign` (`arXiv:2611.16304`) on `task:agentic-async-rl`. Qwen3-8B BFCL v4 45.5%→55.2%; hallucination 62.2%→56.1%. Code ZhexiLu/StateAlign. Does not replace CANOPY or SAO.
- **Related AI-designed RLVR scaffolds (not this coverage default)**: `method:autoscaffold` (`arXiv:2611.14515`) on `task:math-code-rl-dense`. Frozen-teacher class/instance scaffolds on GiGPO/GRPO. ALFWorld $+7.2$ vs GiGPO. Does not replace CANOPY.
- **Gotcha (verifiable RL shortcuts)**: `paper:verifiable-rl-misalignment` (`arXiv:2611.12865`). A programmatic checker can certify a context-illegal shortcut. Does not retarget CANOPY.
- **Optional failure-only LCS OPD (not this coverage default)**: `method:lcs-opd` (`arXiv:2611.13135`). Longest common executed-action subsequence. ALFWorld Unseen Qwen2.5-3B $78.4\to 85.8$ / 7B $83.6\to 94.0$. Distilling successes hurts. No public code. Does not replace CANOPY or OPD.
- **Optional environment-calibrated OPSD (not this coverage default)**: `method:ecos` (`arXiv:2611.12232`). Command-only teacher plus one-token env-calibration suffix. 3B/7B ALFWorld seen $90.5/93.3$, WebShop $75.5/80.5$; unseen ALFWorld $+11.0/+7.6$ vs GRPO; 3B WebShop command-only $75.0$ vs full-response $52.3$. Mention on `task:privileged-teacher-opsd`. No public code. Does not replace CANOPY or VISTA.
- **Optional tool-budget efficiency (not this coverage default)**: `method:care-po` (`arXiv:2611.12125`). Fixed per-task reference budget. 5 of 6 GAIA points improve success and calls; sixth matches success at $58.6\%$ fewer calls. 27B efficiency-reward collapses to zero calls. Mention on `task:web-search-agent-rl`. No public code. Does not replace CANOPY or Iris.
- **Related discarded-checkpoint OPD (not this coverage default)**: `method:agentic-opd` (`arXiv:2611.12799`) on `task:student-distillation`. HCN+LAD over GRPO checkpoints. Does not replace CANOPY.
- **Optional multi-view skill OPSD (not this coverage default)**: `method:mdskill` (`arXiv:2611.05313`) on `task:agent-memory`. ALFWorld/WebShop +7.1/+8.1. Does not replace CANOPY.
- **Optional subgoal-graph OPSD**: `method:sgr-opsd` (`arXiv:2611.02414`). ALFWorld Qwen2.5-7B 85.8%, +7.4 vs GRPO. No public code. Does not replace CANOPY.
- **Optional decision-plane RL**: `method:rlid` (`arXiv:2611.02455`). ALFWorld 99.3% in 12.7 H100-h vs token-level 86.6% in 17.3h. Mention on `task:agentic-async-rl`. No public code. Does not replace CANOPY or SAO.
- **Primary Method (checker exists)**: **CANOPY** (`method:canopy`, `paper:canopy` `arXiv:2609.01245`).
- **Outcome-blind / no checker**: **DRACO** (`method:draco`, `paper:draco` `arXiv:2609.04094`). Active, does not replace CANOPY when a verifier exists.
- **Optional sibling-harness rescue (not this coverage default)**: `method:harness-s` (`arXiv:2611.04277`) on `task:agent-harness-runtime`. Frozen sibling pool; all-fail GRPO rescue; AppWorld 4B Avg@3 $56.87$ vs GRPO $48.98$. Does not replace CANOPY.
- **Optional pairwise rubric curriculum (not this coverage default)**: `method:rcrl` (`arXiv:2611.06244`). Pairwise preferences plus a criterion curriculum for non-verifiable domains. Qwen3-4B 70.5% human win; HealthBench +14.60% / +25.38% vs RaR. No public code. Sibling of DRACO / MetaRubric / CoCA / RACE. Does not replace CANOPY or DRACO.
- **Optional inactive-rubric recovery (not this coverage default)**: `method:ruact` (`arXiv:2611.09597`). Teacher OPSD for unreachable criteria, Critic child-rubrics for saturated. ResearchQA $64.82\to 69.44$ vs GRPO. Code ZJU-REAL/RuACT. Sibling of DRACO / MetaRubric / CoCA / RACE / RcRL. Does not replace CANOPY or DRACO.
- **Gotcha (multi-turn RL budget)**: `paper:multi-turn-rl-budget` (`arXiv:2611.06483`). Gains need large T; step quality is not uniformly better. BudgetMix is not a library method. Does not retarget CANOPY.
- **Not This Task**: `method:sao` remains async-straggler RL; `method:foldgrpo` remains trajectory folding; `method:cispo` remains dense Pass@1; `method:mini-swe-agent` remains the harness; `method:omp2-harness` remains the production engine; `method:iris` remains live-web search-agent training; `method:miles` remains the frontier post-train stack; `method:neohorse-1` remains routing-harness RSI.
- **Optional 122B terminal-MoE recipe (not this first hop)**: `method:t1-terminal-rl` (`arXiv:2609.11042`) on slime. Terminal-Bench 2.1 43.8%→64.0%. Does not replace CANOPY, SAO, or Miles.
- **Active open-ended reward-system evolution (not this first hop)**: `method:evors` (`arXiv:2609.12459`) co-evolves a reward model from on-policy traces. Does not replace CANOPY or DRACO.
- **Active successful-strategy coverage regularizer (not this first hop)**: `method:ddo` (`arXiv:2609.10052`). Preference-pair primary; mention here for open-ended coverage. Does not replace CANOPY or DRACO.
- **Active privileged self-OPD then retirement (not this first hop)**: `method:retireopd` (`arXiv:2609.20784`). Adaptive Retirement drops the privileged teacher when discrepancy stops shrinking and the student hits a fraction of teacher success, then pure RL. ALFWorld +14.1–18.8% SR vs RL; WebShop +11.8–19.0%. Does not replace CANOPY, SAO, OPD, or VISTA.
- **Related SFT init (not this first hop)**: `method:actobs` (`arXiv:2609.20715`) on `task:agentic-async-rl` — observation-token SFT before GRPO. Does not replace CANOPY.
- **Not this task (coding-agent RL env construction)**: `method:codemidas` (`arXiv:2609.22068`) on `task:coding-agent-rl-environment-construction` — source-code-only env factory then GRPO. Does not replace CANOPY.
- **Not this task (multi-stage agent continual learning)**: `method:aclarena` (`arXiv:2609.23989`) on `task:agent-continual-learning`. Sequential capability stacking, not AppWorld TGC.
- **Optional multi-turn agent OPD at pivotal mistakes (not this first hop)**: `method:pivotopd` (`arXiv:2609.40285`). Reverse-KL prevent + forward-KL recovery. Strongest average on ALFWorld/WebShop/Search-QA; +3.2 SWE-Bench Verified. Does not replace CANOPY or OPD.
- **Optional act-first multi-turn OPD (not this first hop)**: `method:actfirst-opd` (`arXiv:2609.36608`). Inverse dynamics + async full-response distill. 2.3× / 1.8× / 4.9× wall-clock vs Vanilla OPD on ALFWorld/WebShop/ScienceWorld. Does not replace CANOPY or OPD.
- **Optional per-state step-advantage shrinkage (not this first hop)**: `method:adastep` (`arXiv:2610.03223`) on `task:tool-agent-segment-credit`. Mention here for long-horizon agent RL. Does not replace CANOPY or SLCA-GRPO.
- **Optional structured planning/subtask credit (not this first hop)**: `method:scad` (`arXiv:2610.03372`). Qwen3-4B text Avg 46.10 vs ATOD 41.62 / FoldGRPO 39.60. Does not replace CANOPY or PivotOPD.
- **Optional learned rubric rewards (not this first hop)**: `method:metarubric` (`arXiv:2610.02824`). Qwen3-4B PubMedQA 78.40 vs GRPO 72.40. Code metarubric/metarubric. Does not replace CANOPY or DRACO.
- **Related branchy RLVR token-cost plug-in (not this first hop)**: `method:hdl` (`arXiv:2609.36864`) on `task:math-code-rl-dense`. Hindsight-divergence prefix reuse; ScienceWorld-style agent gains. Does not replace CANOPY.
- **Optional state-grounded multi-turn OPD (not this first hop)**: `method:state-opd` (`arXiv:2610.13238`) matches teacher continuations on the objective interaction state. Qwen3-4B macro 31.74 vs 26.07. No public code. Does not replace CANOPY, OPD, PivotOPD, or ActFirst-OPD.
- **Optional matched-context GPO (not this first hop)**: `method:mcgpo` (`arXiv:2610.13755`) pairwise credit on matched sibling supports. +3.96 / +5.16pp WebShop Qwen3-4B/8B vs GraphGPO. No public code. Does not replace CANOPY or SAO.
- **Optional hindsight-guided tree credit (not this first hop)**: `method:treehca` (`arXiv:2610.12828`) branches on reference-answer likelihood jumps and backups turn advantages. GitHub TheBlackCat22/TreeHCA 404. Does not replace CANOPY or PACT.
- **Optional branch-and-resample OPD (not this first hop)**: `method:branchopd` (`arXiv:2610.13481`) on `task:student-distillation`. Protocol-boundary repair on ALFWorld/WebShop. +13.8pp ALFWorld vs vanilla OPD. Does not replace CANOPY or OPD.
- **Optional protocol-level rubrics (not this first hop)**: `method:prorubric` (`arXiv:2609.38847`). HealthBench 4B appropriateness 36.8 vs Rubric-RL 26.0. Code Estrellajer/ProRubric. HF Daily 2026-10-14. Does not replace CANOPY, DRACO, or MetaRubric.
- **Related Neyman prefix resampling (not this first hop)**: `method:vsr` (`arXiv:2610.15888`) on `task:math-code-rl-dense`. GiGPO+VSR BabyAI 47.6 vs 30.4. Does not replace CANOPY.
- **Related recovery-fork terminal RL (not this first hop)**: `method:reterm` (`arXiv:2610.18484`) on `task:coding-agent-rl-environment-construction`. Does not replace CANOPY or CodeMidas.
- **Related privileged representation OPSD (not this first hop)**: `method:pr-opd` (`arXiv:2609.36642`) on `task:privileged-teacher-opsd`. +4.7 ALFWorld / +11.7 WebShop after GRPO. Does not replace CANOPY or VISTA.
- **Optional action-level OPD (not this first hop)**: `method:actionopd` (`arXiv:2610.19820`) on `task:student-distillation`. Black-box teacher, no token logp. Qwen3-4B/8B +3.3–6.9pp OOD. Code thu-nics/ActionOPD. Does not replace CANOPY or OPD.
- **Related single-rollout hindsight token credit (not this first hop)**: `method:hp-rlvr` (`arXiv:2610.20497`) on `task:math-code-rl-dense`. G=1 causal vs hindsight JSD. ALFWorld GRPO zero-grad 43.2%/49.0% vs none. Distinct from HDL. Does not replace CANOPY or CISPO.
- **Gotcha (self-distillation vs GRPO on agent benches)**: `paper:agentic-self-distill-reality` (`arXiv:2610.19789`). 10 methods, 132 runs, 12124.4 H800-h; no method consistently beats GRPO. Does not retarget CANOPY.

- **Optional executable oracle continuations**: `method:sero` (`arXiv:2610.19397`). 1.5B GraphGPO ALFWorld 90.63/88.02→95.83/91.67. No public code. Does not replace CANOPY.
- **Optional tree-aware posterior self-distill**: `method:treeopsd` (`arXiv:2610.23181`). Qwen3-30B-A3B Deep Research +4.97 vs GRPO. Does not replace CANOPY.
- **Optional Lean4 process-reward agent RL**: `method:lean4-agentic-rl` (`arXiv:2610.22448`). LAR-27B TB2.1 77.3%. Does not replace CANOPY or Terminal-RSI.
- **Related success-preserving agentic OPD (not this coverage default)**: `method:spod` (`arXiv:2610.25034`) on `task:student-distillation`. ALFWorld overshoot then erosion without SPOD. Does not replace CANOPY.
- **Related JIT rubric harness (not this coverage default)**: `method:harnessrl` (`arXiv:2610.26426`) on `task:agent-harness-runtime`. Does not replace CANOPY or DRACO.
