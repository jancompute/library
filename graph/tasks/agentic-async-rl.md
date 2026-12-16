---
id: task:agentic-async-rl
type: task
title: "Agentic Asynchronous Reinforcement Learning"
domain: "post-training"
summary: "Asynchronous policy optimization for multi-turn agentic environments with external tools, code interpreters, and web sandbox execution."
scope: "Training a tool-use / sandbox policy with asynchronous RL. Not choosing a software-engineering harness."
out_of_scope:
  - "Building or choosing a software-engineering agent loop (mini-SWE-agent / CCA / OpenHands)"
  - "Dumped long-prompt offload (RLM)"
  - "GUI computer-use without policy training"
  - "Outcome-only long-horizon agent RL where the failure is signal starvation / policy drift, not async latency"
  - "Live-web multi-hop search-agent training (Iris SFT-RL climbing)"
  - "Production post-train engine rather than the async algorithm (Miles)"
  - "Routing-harness RSI post-train (NeoHorse-1)"
  - "Adaptive math/code sampling until ≥1 correct (NGU); that is a CISPO-host sampler, not SAO straggler replay"
  - "Privileged self-OPD then Adaptive Retirement into pure agent RL (RetireOPD / ALFWorld/WebShop)"
  - "Data/env construction for coding-agent RL from source code (CodeMidas)"
  - "Diagnosing which multi-turn tool calls are trainable (Critical-State RL)"
  - "Harness distillation into weights under a fixed target harness (Harness-Zero)"
  - "Multi-stage agent continual learning (ACLArena)"
  - "Category-aware SWE expert RL (Category-Aware SWE Experts)"
  - "Structural tool vs summary credit under GRPO (SLCA-GRPO)"
redirects:
  - when: "multi-orchestration GRPO pool / D-UCB orchestration curriculum (MORL; not async stragglers / not Iris / not CANOPY)"
    to: "method:morl"
  - when: "end-to-end NVFP4/MXFP8 async RL with SR at weight-sync (not async stragglers / not TRACE / not BF16+SR)"
    to: "method:e2e-lowprec-rl"
  - when: "dense BF16 anchor plus sparse consecutive-step deltas (CoRoll; not async stragglers / not NeMo-DCR)"
    to: "method:coroll"
  - when: "sampler-side transport KL / HCT (Transport KL; not async stragglers / not TRACE / not Grace)"
    to: "method:transport-kl"
  - when: "BCE critic + proximal value smoothing (PAC; not async stragglers / not Actor-then-Critic)"
    to: "method:proximal-actor-critic"
  - when: "off-policy hindsight distillation of teacher GRPO traces (OPHD; not async stragglers / not live reverse-KL OPD)"
    to: "method:ophd"
  - when: "refresh vs reweight for lag vs engine discrepancy / leak from top-K logp (Grace; not async stragglers / not TRACE / not DLC)"
    to: "method:grace"
  - when: "observation-masked GRPO / veil latest-obs update (VeilGRPO; not async stragglers / not CANOPY coverage)"
    to: "method:veilgrpo"
  - when: "adaptive env-pool / academic-compute terminal RL (TMin; not async stragglers / not CodeMidas factory)"
    to: "method:tmin"
  - when: "original Gradient-Aware Scheduling coupling / record behavior logp then clip (GAS replication; not a method)"
    to: "paper:gradient-aware-scheduling"
  - when: "sequence-level score centering / optional-stopping mean-one running ratio (SeqSC; not async stragglers / not RSC)"
    to: "method:seqsc"
  - when: "train the sampler not the trainer / replay hidden states logits routing (Sampler Replay; not async stragglers / not TRACE)"
    to: "method:sampler-replay"
  - when: "all-fail GRPO splice salvage (SPLICE; not async stragglers)"
    to: "method:splice"
  - when: "quota MixRL + tri-buffer sampling for agentic skill add (Maco-RL; not async stragglers)"
    to: "method:maco-rl"
  - when: "shared-Gumbel sampler/trainer token substitution (Gumbel Substitution; not async stragglers)"
    to: "method:gumbel-substitution"
  - when: "Neyman task budgets plus watershed forks (Weir; not async stragglers)"
    to: "method:weir"
  - when: "reverse-KL score centering for async/off-policy IS (RSC; not async stragglers / not DLC)"
    to: "method:rsc"
  - when: "critic-free single-rollout async RL (FlashREINFORCE; not async stragglers)"
    to: "method:flashreinforce"
  - when: "colocated on-policy GPU reclaim (TIDE; not async stragglers)"
    to: "method:tide"
  - when: "state-contrast RL for multi-turn tool hallucination (StateAlign; not async stragglers)"
    to: "method:statealign"
  - when: "multi-turn RL mainly error recovery / long-horizon, not per-step quality"
    to: "paper:multi-turn-rl-budget"
  - when: "decision-plane RL for executable actions (RLiD), not async stragglers"
    to: "method:rlid"
  - when: "group-relative actor-critic bootstrap then single-rollout GAE (Li2SAO)"
    to: "method:li2sao"
  - when: "discrepancy-lag correction of sampler/trainer mismatch (DLC)"
    to: "method:dlc"
  - when: "environment-task rollout scheduling under a finite budget (EnvSched)"
    to: "method:envsched"
  - when: "turn-scale advantage plus turn-level IS (MPO), not async stragglers"
    to: "method:mpo"
  - when: "harness scaling / train through a factorized harness space (Harness Scaling)"
    to: "method:harness-scaling"
  - when: "stateful data-centric agentic RL / SQL env isolation (BIRD-RL)"
    to: "method:bird-rl"
  - when: "calibrated MCP rollout budgets / Discord harness tests (BRACE)"
    to: "method:brace"
  - when: "Qwen3.8-Flash-Next long-horizon agentic RL systems (FlashNext-RL)"
    to: "method:flashnext-rl"
  - when: "async SWE RL co-design baseline / overfit-on-small-pool (Arctic-SWE)"
    to: "method:arctic-swe"
  - when: "windowed interaction RL for autonomous MLE agents (MLExpert / WIRL)"
    to: "method:mlexpert"
  - when: "multi-session agentic RL (compaction / subagent forking; session-aware advantages)"
    to: "method:mosaic"
  - when: "sampler-anchored KL least-squares without IS clipping (KLPO)"
    to: "method:klpo"
  - when: "coupled policy-side IS and advantage-staleness TD correction (COPC)"
    to: "method:copc"
  - when: "lossless (no-staleness) overlap of GRPO/OPD gradient computation with rollout"
    to: "method:thundersyncrl"
  - when: "build an agent rather than train a policy"
    to: "task:software-engineering-agent-harness"
  - when: "outcome-only long-horizon agent RL (coverage / anti-drift), not async stragglers"
    to: "task:outcome-only-long-horizon-agent-rl"
  - when: "train a live-web multi-hop search agent (SFT-RL climbing), not async stragglers"
    to: "task:web-search-agent-rl"
  - when: "production post-train stack (SGLang / Megatron / LoRA RL / OPD), not the async algorithm"
    to: "task:frontier-rl-posttrain-stack"
  - when: "agentic RSI / routing-harness post-train, not async stragglers"
    to: "task:agentic-rsi-routing-posttrain"
  - when: "adaptive sampling until ≥1 correct on math/code prompts, not tool stragglers"
    to: "task:math-code-rl-dense"
  - when: "privileged self-OPD then retire to RL (ALFWorld/WebShop), not async stragglers"
    to: "task:outcome-only-long-horizon-agent-rl"
  - when: "data/env construction for coding-agent RL from source code"
    to: "task:coding-agent-rl-environment-construction"
  - when: "diagnose which multi-turn tool calls are trainable (nested sampling / contextual bandit)"
    to: "method:critical-state-rl"
  - when: "distill optimized-harness behaviors into weights under a fixed target harness"
    to: "task:harness-distillation"
  - when: "multi-stage agent capability stacking / continual learning"
    to: "task:agent-continual-learning"
  - when: "category see-saw on heterogeneous SWE RL"
    to: "task:swe-agent-category-expert-rl"
  - when: "Actor-then-Critic IS-aligned critic rather than async stragglers"
    to: "method:pact"
  - when: "structural credit split for tool-call vs natural-language-summary tokens, not async stragglers"
    to: "task:tool-agent-segment-credit"
  - when: "CEM-style critic-free RFT from replay when group rollouts are impractical (stateful sandboxes)"
    to: "method:ftw"
  - when: "unified EventLog lifecycle library for tool-using LLM agents (not the async algorithm)"
    to: "method:agenttune"
  - when: "replace IS weight ρ by ρ^α to hit a target ESS (TETPO)"
    to: "method:tetpo"
  - when: "INT4 KV-cache async RLVR rollouts with INT8 sink/recent protection"
    to: "method:kv4-rl"
  - when: "async single-rollout SWE recipe (Muon + token-avg loss + truncated IS)"
    to: "method:muon-lh-rl"
current_sota:
  - method: method:sao
    as_of: "2026-08-26"
    benchmark: "Agentic Tool-Use & Multi-Turn Sandbox Benchmarks"
    metric: "async rollout throughput & task success rate"
    value: "Default SOTA for agentic async RL"
    notes: "SAO (2607.07508) decouples environment tool execution from policy optimization with importance-corrected replay buffers."
methods:
  - method:morl
  - method:e2e-lowprec-rl
  - method:coroll
  - method:transport-kl
  - method:proximal-actor-critic
  - method:ophd
  - method:veilgrpo
  - method:tmin
  - method:grace
  - method:seqsc
  - method:sampler-replay
  - method:splice
  - method:maco-rl
  - method:gumbel-substitution
  - method:weir
  - method:rsc
  - method:flashreinforce
  - method:tide
  - method:statealign
  - method:rlid
  - method:li2sao
  - method:dlc
  - method:envsched
  - method:mpo
  - method:harness-scaling
  - method:bird-rl
  - method:brace
  - method:flashnext-rl
  - method:arctic-swe
  - method:mlexpert
  - method:mosaic
  - method:muon-lh-rl
  - method:tetpo
  - method:kv4-rl
  - method:agenttune
  - method:klpo
  - method:copc
  - method:thundersyncrl
  - method:sao
  - method:bpco
  - method:dr-grpo
  - method:grpo
  - method:pta
  - method:iris
  - method:miles
  - method:neohorse-1
  - method:t1-terminal-rl
  - method:ngu
  - method:actobs
  - method:retireopd
  - method:codemidas
  - method:critical-state-rl
  - method:harness-zero
  - method:aclarena
  - method:category-aware-swe-experts
  - method:pact
  - method:slca-grpo
  - method:ftw
last_reviewed: '2026-12-16'
tags:
  - post-training
  - agentic
  - async-rl
  - sao
---

# Agentic Asynchronous Reinforcement Learning

## Problem Definition
Training agentic foundation models to interact with multi-turn environments (bash shells, code execution sandboxes, web browsers) where variable environment latency causes severe worker straggler bottlenecks under synchronous group RL algorithms.

This is **policy training**. Building a software-engineering agent loop is `task:software-engineering-agent-harness` (`method:mini-swe-agent`), not this task.

## SOTA Recommendation (as of 2026-09-08)

- **Related end-to-end NVFP4/MXFP8 with SR at weight-sync (not this async default)**: `method:e2e-lowprec-rl` (`arXiv:2612.18291`) on `task:fp4-rl-train-rollout-alignment`. Inkling 2 Mini 26B TMax FP4-SR 8.0±1.1 vs FP4-RN 3.3±0.7. MUST NOT reuse slug `bf16-sr`. Distinct from TRACE / BF16+SR / Fair Cast. No public code. Does not replace SAO or TRACE / TRIAGE.
- **Related dense BF16 anchor plus sparse consecutive-step deltas (not this async default)**: `method:coroll` (`arXiv:2612.16393`) on `task:frontier-rl-posttrain-stack`. Consecutive 0.32–0.43% of BF16 bytes; up to 2.90× vs Laminar. Distinct from NeMo-DCR / ThunderSyncRL / TIDE. No public code. Does not replace SAO or Miles.
- **Related sampler-side transport KL (not this async default)**: `method:transport-kl` (`arXiv:2612.08976`) on `task:fp4-rl-train-rollout-alignment`. HCT 43.37/52.69 vs No KL +2.51/+1.43. Distinct from TRACE / Grace / Gumbel. No public code. Does not replace SAO or TRACE / TRIAGE.
- **Related BCE critic + proximal value smoothing (not this async default)**: `method:proximal-actor-critic` (`arXiv:2612.10857`) on `task:token-level-critic-rl`. MUST NOT reuse slug `pact`. Qwen3-8B SearchGym 3.7× sample / 2.4× wall vs GRPO. Distinct from BPCO / PACT. No public code. Does not replace SAO.
- **Related off-policy hindsight distill (not this async default)**: `method:ophd` (`arXiv:2612.08251`) on `task:student-distillation`. Qwen3-8B MOPHD (D) 38.9 vs GRPO 35.7. Distinct from OPD / Rollout Reuse. No public code. Does not replace SAO or OPD.
- **Related observation-masked GRPO (not this async default)**: `method:veilgrpo` (`arXiv:2612.05497`) on `task:outcome-only-long-horizon-agent-rl`. Full-context sample, observation mask at the loss. WebShop 4.60%→43.87%; ALFWorld 16.42%→63.43%. Distinct from CANOPY / SAO / RECAP. No public code. Does not replace SAO.
- **Related academic-compute terminal RL / ZPD env-pool rotation (not this async default)**: `method:tmin` (`arXiv:2612.04874`) on `task:coding-agent-rl-environment-construction`. TMin-4B AVG 47.6 vs TMax-4B 48.4. Distinct from CodeMidas / T1. Code joykirat18/Tmin. Does not replace SAO or CodeMidas.
- **Related refresh-vs-reweight leak (not this async default)**: `method:grace` (`arXiv:2612.02058`) on `task:fp4-rl-train-rollout-alignment`. Center every step; refresh when lag leak exceeds budget; truncate when engine discrepancy grows. Highest in 9/9; 7–9× fewer refreshes; +up to 4.4 pts vs SC+TIS. Distinct from TRACE / TRIAGE / DLC / Sampler Replay. No public code. Does not replace SAO or TRACE / TRIAGE.
- **Gotcha (original GAS coupling fails)**: `paper:gradient-aware-scheduling` (`arXiv:2612.00091`). Record behavior logp, clip, keep data. Unfiltered async matches sync, 1.9× faster. Original coupling is not a library method. No public code. Does not retarget SAO.
- **Related sequence-level score centering (not this async default)**: `method:seqsc` (`arXiv:2612.02448`) on `task:fp4-rl-train-rollout-alignment`. Optional stopping on a mean-one running ratio. Distinct from RSC / Grace / TRACE. No public code. Does not replace SAO.
- **Related sampler replay (not this async default)**: `method:sampler-replay` (`arXiv:2611.41862`) on `task:fp4-rl-train-rollout-alignment`. Train the sampler; Score Centering is logits-only special case. No public code. Does not replace SAO or TRACE / TRIAGE.
- **Related all-fail GRPO splice salvage (not this async default)**: `method:splice` (`arXiv:2611.34777`) on `task:outcome-only-long-horizon-agent-rl`. Frozen proposal splices bounded options. +2.8–9.8pp vs GRPO. No public code. Does not replace SAO or CANOPY.
- **Optional quota MixRL skill-add (not this async default)**: `method:maco-rl` (`arXiv:2611.34703`). Tight/balanced/sparse tri-buffer plus 20/60/20 quotas. Qwen3.5-27B 43.6→54.2→60.1; Qwen3.8-27B MixRL overall 67.0 vs 61.4. No public code. Mention on `task:agent-continual-learning`. Does not replace SAO, ACLArena, or Category-Aware SWE Experts.
- **Related shared-Gumbel token substitution (not this async default)**: `method:gumbel-substitution` (`arXiv:2611.27375`) on `task:fp4-rl-train-rollout-alignment`. Public Gumbel; trainer substitutes \(v^*=\arg\max(\ell^p+G)\). 9B Reliquary 158 steps / 15.75B tokens match 0.979. Code reliquadotai/reliquary. Does not replace SAO or TRACE / TRIAGE.
- **Related Neyman budgets plus watershed forks (not this async default)**: `method:weir` (`arXiv:2611.27570`) on `task:outcome-only-long-horizon-agent-rl`. 3B/7B vs CAPO at 0.71–0.72× tokens. No public code. Does not replace SAO or CANOPY.
- **Optional reverse-KL score centering (not this async default)**: `method:rsc` (`arXiv:2611.21791`). Score centering plus reverse-KL next-token matching. AppWorld 14.04 vs SC 12.28 (+14.3%); BabyAI 18.06 vs IS-PPOClip 1.83 (9.9×). GitHub BiEchi/rsc announced empty. Mentions on `task:math-code-rl-dense` / `task:outcome-only-long-horizon-agent-rl`. Does not replace SAO, CISPO, DLC, or CANOPY. Does not supersede `paper:score-centering-pg`.
- **Optional critic-free one-rollout async RL (not this async default)**: `method:flashreinforce` (`arXiv:2611.18627`). One-Batch REINFORCE + Sequence Trust Region + Sample-Mean Optimization. Qwen2.5-Math-1.5B 38.0 vs GRPO +1.7 at 256k vs 512k rollouts; ALFWorld 98.3%/96.5%; 6k updates at lag ~4. Code NVIDIA-NeMo/labs-molt. Distinct from `method:flash-opd`. Mention on `task:math-code-rl-dense`. Does not replace SAO, CISPO, FTW, or muon-lh-rl.
- **Related colocated on-policy GPU reclaim (not this async default)**: `method:tide` (`arXiv:2611.17924`) on `task:frontier-rl-posttrain-stack`. Reclaim finished colocated rollout GPUs; stays on-policy. Distinct from ThunderSyncRL. Does not replace SAO or Miles.
- **Optional state-contrast tool RL (not this async default)**: `method:statealign` (`arXiv:2611.16304`). Qwen3-8B BFCL v4 multi-turn 45.5%→55.2%; no-tool hallucination 62.2%→56.1% vs outcome-only. Code ZhexiLu/StateAlign. Mention on `task:outcome-only-long-horizon-agent-rl`. Does not replace SAO or CANOPY.
- **Not this async default (decision-plane RL)**: `method:rlid` (`arXiv:2611.02455`) on `task:outcome-only-long-horizon-agent-rl`. Does not replace SAO.
- **Primary Method**: **SAO** (`method:sao`, 2607.07508). Unchanged.
- **Gotcha (multi-turn RL budget)**: `paper:multi-turn-rl-budget` (`arXiv:2611.06483`). Trajectory gains need large T; step quality is not uniformly better. Mention here, not a SAO replacement.
- **Related pre-RL tool OPKD (not this async-train default)**: `method:pta` (`arXiv:2609.04773`) teacher-commits tool turns before Search-R1 / DeepEyes RL. Lookahead fills idle distill capacity; it is not SAO's straggler replay.
- **Not This Task**: sparse-outcome coverage / anti-drift on AppWorld-style agents is `task:outcome-only-long-horizon-agent-rl` (`method:canopy` / `method:draco`). Folding is `task:long-horizon-tool-agent`. Live-web search-agent climbing is `task:web-search-agent-rl` (`method:iris`). Production post-train engine is `task:frontier-rl-posttrain-stack` (`method:miles`). Routing-harness RSI post-train is `task:agentic-rsi-routing-posttrain` (`method:neohorse-1`). Terminal-MoE recipe `method:t1-terminal-rl` (`arXiv:2609.11042`) is not SAO. Adaptive math/code sampling until ≥1 correct is `method:ngu` on `task:math-code-rl-dense` (uses async refill; not SAO). Privileged self-OPD then Adaptive Retirement is `method:retireopd` on `task:outcome-only-long-horizon-agent-rl` (not SAO).
- **Optional observation-token SFT init (not this async default)**: `method:actobs` (`arXiv:2609.20715`) supervises observation tokens before GRPO and changes later exploration (Terminal-Bench / aider-polyglot). Does not replace SAO.
- **Not this task (coding-agent RL env construction)**: `method:codemidas` on `task:coding-agent-rl-environment-construction`. Source-code-only env factory, not straggler replay.
- **Optional multi-turn trainability diagnostic (not this async default)**: `method:critical-state-rl` (`arXiv:2609.24985`) nested-samples which calls are trainable, then contextual-bandit at those states. BFCL v4 miss_func ~+14 pp. No public code. Does not replace SAO, CANOPY, CISPO, or FoldGRPO.
- **Not this task (harness distillation into weights)**: `method:harness-zero` on `task:harness-distillation`.
- **Not this task (multi-stage agent continual learning)**: `method:aclarena` on `task:agent-continual-learning`. Sequential capability stacking on slime, not straggler replay.
- **Not this task (category-aware SWE expert RL)**: `method:category-aware-swe-experts` on `task:swe-agent-category-expert-rl`. Does not replace SAO.
- **Optional Actor-then-Critic IS (not this async default)**: `method:pact` (`arXiv:2609.26355`) on `task:token-level-critic-rl`. SWE-Verified +3.8 vs SAO is mention-only. SAO remains the straggler first hop.
- **Not this task (structural tool/summary credit)**: `method:slca-grpo` on `task:tool-agent-segment-credit`. Does not replace SAO.
- **Optional CEM-style critic-free RFT from replay (not this async default)**: `method:ftw` (`arXiv:2610.03361`, NeurIPS 2026) when group rollouts are impractical. Search-R1 Qwen2.5-3B-Instruct FTW-K1-C4 35.46±0.15 vs GRPO 33.6 vs PPO 32.5. Does not replace SAO.
- **Gotcha (stale-data RL harness)**: `paper:probe-the-harness` (`arXiv:2610.02911`). TIS vs SAN ranking reversals in verl. SAN is not a library method. Does not replace SAO, CIS-RL, or CARM.
- **Optional sampler-anchored KL least-squares (not this async default)**: `method:klpo` (`arXiv:2610.08963`) one-rollout update without IS clipping. Code yifanzhang-pro/KLPO. Abstract has no numeric bake-off. Does not replace SAO, BPO, or CISPO.
- **Optional coupled policy/advantage staleness correction (not this async default)**: `method:copc` (`arXiv:2610.09597`) actor IS plus TD reweighting; 1.7× vs sync PPO; stable at 64-step staleness. No public code. Does not replace SAO or KLPO.
- **Optional tool-agent lifecycle library (not this async default)**: `method:agenttune` (`arXiv:2610.13335`) shared EventLog for train/eval/distill/audit. Code Lexsi-Labs/AgentTune. No Pass@1 bake-off vs SAO. Does not replace SAO or Miles.
- **Optional target-ESS IS temper (not this async default)**: `method:tetpo` (`arXiv:2610.14440`). Qwen3-Base-1.7B avg@16 44.4 vs M2PO 42.3 / GSPO 39.0. No public code. Does not replace SAO or CISPO.
- **Related INT4 KV rollouts (not this async default)**: `method:kv4-rl` (`arXiv:2610.14448`) on `task:fp4-rl-train-rollout-alignment`. Does not replace SAO or TRACE / TRIAGE.
- **Optional long-horizon SWE Muon recipe (not this async default)**: `method:muon-lh-rl` (`arXiv:2610.20256`). Muon + token-avg loss + truncated IS (C=2) + length/tool-error penalties on SPO/SPO++. MiniCPM5-2B / Qwen3.5-4B R2E-Gym. No public code. Does not replace SAO or mini-SWE-agent.
- **Optional multi-session credit (not this async default)**: `method:mosaic` (`arXiv:2610.22174`). Session-aware trajectory advantage plus marginal-contribution shaping. BrowseComp Qwen3.5-4B compaction 38.86 vs 35.31 (sessions 3.17→2.35). Code LARK-AI-Lab/Mosaic. Does not replace SAO.
- **Optional MLE windowed interaction RL**: `method:mlexpert` (`arXiv:2610.22344`). MLE-Bench Lite 37.9→72.7; code InternScience/MLExpert. Does not replace SAO.
- **Optional async SWE co-design baseline**: `method:arctic-swe` (`arXiv:2610.24914`). Qwen3.5-4B 62.0% SWE-bench Verified pass@1 on raw R2E-Gym; 65.0 curated. Unsealed eval inflates scores. Does not replace SAO, Miles, or mini-SWE-agent.
