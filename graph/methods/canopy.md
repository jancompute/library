---
id: method:canopy
type: method
title: "CANOPY (Coverage-Anchored On-Policy RL)"
category: "rl-alignment"
status: sota
sota_for:
  - task:outcome-only-long-horizon-agent-rl
supersedes: []
do_not_use_for:
  - when: 'hindsight process RM / full-trajectory scoring mask (HPRM; not CANOPY coverage / not TIPS)'
    reason: 'CANOPY remains sparse-outcome coverage; HPRM is a hindsight process RM'
    use_instead: method:hprm
  - when: 'progress-aware partial-rollout curriculum from execution feedback (PACE; not CANOPY coverage / not method:pace)'
    reason: 'CANOPY remains sparse-outcome coverage; PACE curriculum schedules a persistent pre-error pool'
    use_instead: method:pace-curriculum
  - when: 'multi-orchestration GRPO pool / D-UCB orchestration curriculum (MORL; not CANOPY coverage)'
    reason: 'CANOPY remains sparse-outcome coverage; MORL diversifies training-time orchestrations'
    use_instead: method:morl
  - when: 'adaptive online task rewrite from traces (ArtRL; not CANOPY coverage / not CodeMidas / not TMin)'
    reason: 'CANOPY remains sparse-outcome coverage; ArtRL rewrites live training tasks during agentic RL'
    use_instead: method:artrl
  - when: 'reasoning-induced action lock-in / reconsideration marker (ReActOPSD; not CANOPY coverage)'
    reason: 'CANOPY remains sparse-outcome coverage; ReActOPSD is privileged OPSD of action lock-in'
    use_instead: method:reactopsd
  - when: 'adaptive OPD / prefix replay of teacher histories (AdaOPD; not CANOPY coverage / not CARE-OPD)'
    reason: 'CANOPY remains sparse-outcome coverage; AdaOPD is adaptive teacher-history OPD'
    use_instead: method:adaopd
  - when: 'deferred summarization + suffix-compatibility local reward (SuffiCE; not CANOPY coverage)'
    reason: 'CANOPY remains sparse-outcome coverage; SuffiCE is suffix-compatibility compaction reward'
    use_instead: method:suffice
  - when: 'all-fail GRPO splice salvage (SPLICE; not GRAFT / not Harness-S / not CANOPY coverage)'
    reason: 'CANOPY remains sparse-outcome coverage; SPLICE splices frozen-proposal options at a branch point'
    use_instead: method:splice
  - when: 'draft-then-act in-context salvage of all-fail GRPO groups (TRACE-GRPO; not CANOPY coverage / not VeriGate)'
    reason: 'CANOPY remains sparse-outcome coverage; TRACE-GRPO is in-context salvage of silent groups. MUST NOT reuse slug trace'
    use_instead: method:trace-grpo
  - when: 'prefix-replay OPD (CARE-OPD; not CANOPY coverage / not CARE-PO)'
    reason: 'CANOPY remains sparse-outcome coverage; CARE-OPD is prefix-replay distillation'
    use_instead: method:care-opd
  - when: 'RL with verifiable beliefs / simulator posterior commit-vs-continue (RLVB; not CANOPY coverage)'
    reason: 'CANOPY remains sparse-outcome coverage; RLVB scores commit-vs-continue from a simulator posterior'
    use_instead: method:rlvb
  - when: 'behavior-distortion compaction RL (RECAP; not CANOPY coverage)'
    reason: 'CANOPY remains sparse-outcome coverage; RECAP jointly trains compaction with the policy'
    use_instead: method:recap
  - when: 'action-only distill with empty think block / CoT-proxies (CoT-Proxy; not CANOPY coverage)'
    reason: 'CANOPY remains sparse-outcome coverage; CoT-Proxy is teacher-action distill'
    use_instead: method:cot-proxy
  - when: 'Neyman task budgets plus watershed forks (Weir; not CANOPY coverage)'
    reason: 'CANOPY remains sparse-outcome coverage; Weir is prefix-tree shrinkage plus Neyman budgets'
    use_instead: method:weir
  - when: 'black-box NL consult then privileged OPSD+RL (COPD; not CANOPY coverage)'
    reason: 'CANOPY remains sparse-outcome coverage; COPD is black-box teacher distill'
    use_instead: method:copd
  - when: 'experience-calibrated OPD for multi-turn agents (ECOD; not CANOPY coverage)'
    reason: 'CANOPY remains sparse-outcome coverage; ECOD reweights teacher OPD losses'
    use_instead: method:ecod
  - when: 'Experience-Handoff RL of ACE actor/reflector/curator (ACE-RL; not CANOPY coverage)'
    reason: 'CANOPY remains sparse-outcome coverage; ACE-RL rewards memory handoff by a downstream actor'
    use_instead: method:acerl
  - when: 'state-contrast RL for multi-turn tool hallucination (StateAlign; not CANOPY coverage)'
    reason: 'CANOPY remains sparse-outcome coverage; StateAlign is BFCL-v4 tool-state contrast'
    use_instead: method:statealign
  - when: 'AI-designed RLVR scaffolds / AutoScaffold (not CANOPY coverage)'
    reason: 'CANOPY remains sparse-outcome coverage; AutoScaffold is a frozen-teacher scaffold overlay'
    use_instead: method:autoscaffold
  - when: 'verifiable RL misalignment / reward-context shortcuts'
    reason: 'Gotcha: a checker can certify a context-illegal shortcut; does not retarget CANOPY'
    use_instead: paper:verifiable-rl-misalignment
  - when: 'environment-calibrated command-only OPSD (ECOS; not CANOPY coverage)'
    reason: 'CANOPY remains sparse-outcome coverage; ECOS is command-only privileged OPSD'
    use_instead: method:ecos
  - when: 'controllable tool-call efficiency / anchored reference budget (CARE-PO)'
    reason: 'CANOPY remains checker coverage; CARE-PO is a tool-budget efficiency plug-in'
    use_instead: method:care-po
  - when: 'mine discarded GRPO checkpoints via HCN+LAD (Agentic-OPD; not coverage)'
    reason: 'CANOPY remains sparse-outcome coverage; Agentic-OPD is checkpoint-mined distill'
    use_instead: method:agentic-opd
  - when: 'sibling-harness rescue of all-fail GRPO groups (Harness-S; not CANOPY coverage)'
    reason: 'CANOPY remains checker coverage; Harness-S re-rolls the same policy under frozen sibling harnesses'
    use_instead: method:harness-s
  - when: 'multi-view OPSD of skill memory (MDSkill; not AppWorld coverage)'
    reason: 'CANOPY remains checker coverage; MDSkill is skill-memory OPSD'
    use_instead: method:mdskill
  - when: 'tree Root/Branch allocator plus sibling/observation-group advantages (TSBPO)'
    reason: 'CANOPY remains checker coverage; TSBPO is a tree allocator plus sibling/observation-group credit'
    use_instead: method:tsbpo
  - when: 'critical-step OPSD for agents (SCOPE; not Fisher SCOPE-OPSD)'
    reason: 'CANOPY remains checker coverage; this SCOPE distills only error steps'
    use_instead: method:scope-agent-opsd
  - when: 'capability-aware policy+rubric co-evolution (CoCA)'
    reason: 'CANOPY remains coverage; CoCA co-evolves a rubric with capability diagnosis'
    use_instead: method:coca
  - when: 'reward-adaptive co-evolution of policy and rubric (RACE)'
    reason: 'CANOPY remains coverage; RACE routes groups and switches rubric phases'
    use_instead: method:race-rubric
  - when: 'rubric precision objective against coverage-only verbosity (FORK; not ForkGRPO)'
    reason: 'CANOPY remains checker coverage; FORK adds a precision/necessity rubric objective'
    use_instead: method:fork-precision
  - when: 'progress-aware advantage shaping / Agentic Reference Graph (ProAS)'
    reason: 'CANOPY remains coverage; ProAS reshapes group advantages with a reference graph'
    use_instead: method:proas
  - when: 'turn-scale advantage plus turn-level IS (MPO)'
    reason: 'CANOPY remains coverage; MPO anchors credit at turns'
    use_instead: method:mpo
  - when: 'when fine-grained process credit helps vs hurts (video-edit horizon)'
    reason: 'Gotcha: decaying process rewards help long-horizon edits and can fail on shorter ones'
    use_instead: paper:credit-helps-hurts
  - when: "conflict-aware joint RL and distillation (CORD)"
    reason: "CANOPY remains checker outcome-only; CORD is a joint RL+distill gradient projector"
    use_instead: "method:cord"
  - when: "effect-marginal policy optimization for long-horizon agents (EMPO)"
    reason: "CANOPY remains checker coverage; EMPO couples updates across textual realizations of the same executable effect"
    use_instead: "method:empo"
  - when: "Self-Credit agentic RL credit assignment (intra-group citation rescaling)"
    reason: "CANOPY remains coverage; Self-Credit densifies sparse outcome groups"
    use_instead: "method:self-credit"
  - when: "TrajEvolve hindsight credit assignment / trajectory evolution"
    reason: "CANOPY remains coverage; TrajEvolve evolves traces and binary step necessity"
    use_instead: "method:trajevolve"
  - when: "AtomSD self-distillation for agents (procedural atoms)"
    reason: "CANOPY remains coverage; AtomSD distills Intent/When/Do/Avoid atoms"
    use_instead: "method:atomsd"
  - when: "tree-aware posterior self-distillation for long-horizon agent RL (TreeOPSD)"
    reason: "CANOPY remains coverage/anti-drift; TreeOPSD is critic-free tree posterior self-distill"
    use_instead: "method:treeopsd"
  - when: "Lean4 multi-level process rewards for SWE/terminal agent RL"
    reason: "CANOPY remains checker coverage; Lean4AgenticRL adds Lean4-formalized process rewards"
    use_instead: "method:lean4-agentic-rl"
  - when: "variable tool latency / async stragglers is the bottleneck"
    reason: "CANOPY is coverage+anti-drift for sparse outcome groups, not an async replay engine"
    use_instead: "method:sao"
  - when: "the problem is folding a long tool trajectory into a small active context"
    reason: "FoldGRPO is the folding default; CANOPY does not fold history"
    use_instead: "method:foldgrpo"
  - when: "single-turn math/code Pass@1 RLVR"
    reason: "Dense labeled RLVR stays CISPO"
    use_instead: "method:cispo"
  - when: "build a SWE / issue-to-patch harness rather than train a policy"
    reason: "mini-SWE-agent is the harness; CANOPY used it as the SWE eval scaffold"
    use_instead: "method:mini-swe-agent"
  - when: "production harness kernel (rewind, sandbox, remote, TUI)"
    reason: "That shelf is omp2"
    use_instead: "method:omp2-harness"
  - when: "no programmatic checker exists and the reward must come from process criteria"
    reason: "DRACO is the outcome-blind rubric sibling"
    use_instead: "method:draco"
  - when: "train a live-web multi-hop search agent (SFT-RL climbing)"
    reason: "CANOPY is AppWorld coverage/anti-drift, not a live-web search data+climbing recipe"
    use_instead: "method:iris"
  - when: "diagnose which multi-turn tool calls are trainable (nested sampling / contextual bandit)"
    reason: "CANOPY is AppWorld TGC coverage; Critical-State RL is a BFCL multi-turn diagnostic"
    use_instead: "method:critical-state-rl"
  - when: "distill optimized-harness behaviors into weights under a fixed target harness"
    reason: "CANOPY is outcome-only agent RL; AppWorld in Harness-Zero is a distillation eval, not TGC"
    use_instead: "method:harness-zero"
  - when: "multi-stage agent capability stacking / continual learning"
    reason: "CANOPY is AppWorld TGC coverage; ACLArena stacks sequential post-train stages"
    use_instead: "task:agent-continual-learning"
  - when: "multi-turn agent OPD at pivotal early mistakes (prevent reverse-KL + recover forward-KL)"
    reason: "CANOPY is AppWorld TGC coverage; PivotOPD is prevent+recover multi-turn OPD"
    use_instead: "method:pivotopd"
  - when: "act-first / reason-later multi-turn OPD (inverse dynamics + async full-response distill)"
    reason: "CANOPY is AppWorld TGC coverage; ActFirst-OPD is a wall-clock acting/reasoning split"
    use_instead: "method:actfirst-opd"
  - when: "branchy RLVR token cost; hindsight-divergence prefix reuse"
    reason: "CANOPY is AppWorld TGC coverage; HDL reuses prefixes inside a GRPO-family group"
    use_instead: "method:hdl"
  - when: "structured planning/subtask credit + local-context distillation for long-horizon agents"
    reason: "CANOPY remains coverage / anti-drift; SCAD is structured planning/execution credit plus local distill"
    use_instead: "method:scad"
  - when: "pairwise + rubric-criteria curriculum for non-verifiable domains (RcRL)"
    reason: "CANOPY remains checker-exists coverage; RcRL is pairwise rubric curriculum without a verifier"
    use_instead: "method:rcrl"
  - when: "inactive rubric recovery (Teacher for unreachable, Critic for saturated; RuACT)"
    reason: "CANOPY remains checker coverage; RuACT recovers inactive rubric criteria on a GRPO host"
    use_instead: "method:ruact"
  - when: "multi-turn RL mainly error recovery / long-horizon, not per-step quality"
    reason: "Gotcha on what multi-turn RL buys; does not retarget CANOPY"
    use_instead: "paper:multi-turn-rl-budget"
  - when: "learning rubric rewards for rubric-based RL (vacuous credit)"
    reason: "CANOPY needs a programmatic checker; MetaRubric learns the rubric judge"
    use_instead: "method:metarubric"
  - when: "per-state shrinkage of step-level advantage for agentic RL (GiGPO-style groups)"
    reason: "CANOPY scales same-task groups; AdaStep shrinks GiGPO step advantages"
    use_instead: "method:adastep"
assumptions:
  - "A held-out unit-test / patch verifier exists. Sparse fully-correct reward, not pass-fraction."
  - "Paper: Qwen3-14B on AppWorld train split (90 tasks), veRL, n=32, 50 turns / 32k train, 100 turns / 61k test, KL β=1e-4, lr 3e-6, 90 steps, hardest tier kept."
  - "SWE transfer retunes n=16, KL 1e-2, 80 turns / 36k, and -0.2 for no-patch terminals. Not a literal hyperparameter copy."
last_reviewed: '2026-12-17'
papers:
  - paper:trace-grpo
  - paper:hprm
  - paper:adaopd
  - paper:suffice
  - paper:splice
  - paper:care-opd
  - paper:rlvb
  - paper:recap
  - paper:cot-proxy
  - paper:weir
  - paper:ecod
  - paper:statealign
  - paper:autoscaffold
  - paper:verifiable-rl-misalignment
  - paper:ecos
  - paper:care-po
  - paper:agentic-opd
  - paper:ruact
  - paper:multi-turn-rl-budget
  - paper:rcrl
  - paper:credit-helps-hurts
  - paper:agentic-self-distill-reality
  - paper:actionopd
  - paper:hp-rlvr
  - paper:canopy
  - paper:treeopsd
  - paper:lean4-agentic-rl
recipes:
  - recipe:canopy
claims:
  - benchmark: "AppWorld Test-Normal / Test-Challenge TGC, Qwen3-14B, Feb 2026 leaderboard"
    metric: "TGC mean@1"
    value: "86.9 / 67.6"
    baseline: "ESAT Qwen3-14B 75.2 / 58.5; LOOP Qwen2.5-32B 72.6 / 47.2; SAGE 72.0 / 50.1"
    date: "2026-09-04"
    verified: true
    evidence_level: "preprint"
    source_url: "https://arxiv.org/abs/2609.01245"
    notes: "SGC 80.4 / 50.4. Training-free frontier systems (HCL-GP, ASSAY) are not trained-policy comparators."
  - benchmark: "SWE-bench Verified, Qwen3.5-9B, mini-swe-agent, matched 80-turn/36k budget"
    metric: "resolve rate mean@4"
    value: 47.9
    baseline: "Base 31.3; Δ +16.6. Enlarged budget 50.2 / best@4 60.8"
    date: "2026-09-04"
    verified: true
    evidence_level: "preprint"
    source_url: "https://arxiv.org/abs/2609.01245"
    notes: "Table 4. Repository-level de-duplication vs Verified. Five missing Docker images scored 0."
tags:
  - post-training
  - agentic
  - outcome-only
  - canopy
  - sota
---

# CANOPY (Coverage-Anchored On-Policy RL)

## Method Overview
CANOPY is a protocol, not a new optimizer. It keeps GRPO's group-relative advantage and attacks two failures of outcome-only agent RL:

1. **Explore more (signal starvation).** Sparse reward yields gradient only when a same-task group mixes success and failure. Size $n$ from a pilot $\hat{p}_{\min}$ so $P_{\mathrm{sig}}\approx 1-(1-p)^n$ hits a target coverage; keep the hardest tasks; do not cap per-turn generation.
2. **Drift less.** One update per rollout batch (no stale mini-batches); sparse fully-correct reward (no pass-fraction proxy); pooled token-mean loss over action tokens only; KL to the frozen base; quarantine serving-layer faults so they do not look like agent failures.

Test-time budget transfer raises turns and context without search. Differentiated from `method:draco`: CANOPY assumes a programmatic checker; DRACO redistributes rubric scores when none exists.

## When to Use
- Long-horizon interactive agents with a unit-test / patch verifier, where prior work dropped hard tasks or added dense rewards because groups of n≤8 were silent.
- Transferring the same coverage+anti-drift principles to SWE repair (retune n, KL, horizon; do not copy AppWorld HPs).

## When NOT to Use
- Async tool-latency training -> `method:sao`.
- Context folding -> `method:foldgrpo`.
- Single-turn math/code -> `method:cispo`.
- Choosing a harness -> `method:mini-swe-agent`.
- No checker -> `method:draco`.
- Multi-turn trainability diagnostic -> `method:critical-state-rl`.
- Harness distillation into weights -> `method:harness-zero`.
- Multi-stage agent continual learning -> `method:aclarena`.
- Pivotal-mistake multi-turn OPD -> `method:pivotopd`.
- Act-first multi-turn OPD -> `method:actfirst-opd`.
- Hindsight-divergence prefix reuse -> `method:hdl`.

## Relation to Existing SOTA
- SOTA only for `task:outcome-only-long-horizon-agent-rl`. Does **not** supersede `method:sao`, `method:foldgrpo`, `method:cispo`, `method:mini-swe-agent`, `method:omp2-harness`, or `method:draco`.
- Tool-using pre-RL OPKD (`method:pta`) does not scale sparse episode-end groups and does not replace CANOPY.
- Active notes on this task: `method:evors` (open-ended Reward-DAG evolution) and `method:ddo` (successful-strategy coverage). Neither replaces CANOPY or DRACO.
- Multi-stage agent continual learning (`method:aclarena`) does not replace CANOPY.

## Gotchas & Failure Modes
- Dense pass-fraction rewards manufacture within-group variance but can reward wrong approaches. CANOPY's claim is that scaled exploration removes the need to densify.
- Importance clip is inert when there is one update per batch; do not read a CISPO-style clip as the method.
- SWE HPs are not AppWorld HPs. Copying n=32 / β=1e-4 onto expensive SWE episodes is a waste of GPU-weeks.
- Leaderboard TGC is mean@1 at 100 turns / 61k; do not compare to training-budget mean@4 without saying so.
