---
id: method:sao
type: method
title: "SAO (Single-Rollout Asynchronous Optimization)"
category: "rl-alignment"
status: sota
sota_for:
  - task:agentic-async-rl
supersedes:
  - method:grpo
  - method:dr-grpo
do_not_use_for:
  - when: 'multi-orchestration GRPO pool / D-UCB orchestration curriculum (MORL; not async stragglers)'
    reason: 'SAO remains async straggler replay; MORL jointly trains a shared policy over a fixed orchestration pool'
    use_instead: method:morl
  - when: 'refresh vs reweight for lag vs engine discrepancy / leak from top-K logp (Grace; not async stragglers / not TRACE / not DLC)'
    reason: 'SAO remains async straggler replay; Grace is refresh vs reweight on leak from top-K logp'
    use_instead: method:grace
  - when: 'original Gradient-Aware Scheduling coupling / record behavior logp then clip (GAS replication; not a method)'
    reason: 'Gotcha: original coupling fails; record behavior logp, clip, keep data. Does not retarget SAO'
    use_instead: paper:gradient-aware-scheduling
  - when: 'sequence-level score centering / optional-stopping mean-one running ratio (SeqSC; not async stragglers / not RSC)'
    reason: 'SAO remains async straggler replay; SeqSC is sequence-level centering of IS weights'
    use_instead: method:seqsc
  - when: 'all-fail GRPO splice salvage (SPLICE; not async stragglers)'
    reason: 'SAO remains async straggler replay; SPLICE splices frozen-proposal options at a branch point'
    use_instead: method:splice
  - when: 'quota MixRL + tri-buffer sampling for agentic skill add (Maco-RL; not async stragglers)'
    reason: 'SAO remains async straggler replay; Maco-RL is quota MixRL skill-add'
    use_instead: method:maco-rl
  - when: 'shared-Gumbel sampler/trainer token substitution (Gumbel Substitution; not async stragglers)'
    reason: 'SAO remains async straggler replay; Gumbel substitution removes untrusted-sampler drift'
    use_instead: method:gumbel-substitution
  - when: 'Neyman task budgets plus watershed forks (Weir; not async stragglers)'
    reason: 'SAO remains async straggler replay; Weir is prefix-tree shrinkage plus Neyman budgets'
    use_instead: method:weir
  - when: 'critic-free single-rollout async RL (FlashREINFORCE; not async stragglers)'
    reason: 'SAO remains async straggler replay; FlashREINFORCE is critic-free one-pass REINFORCE'
    use_instead: method:flashreinforce
  - when: 'colocated on-policy GPU reclaim (TIDE; not async stragglers)'
    reason: 'SAO remains async straggler replay; TIDE is colocated on-policy GPU reclaim'
    use_instead: method:tide
  - when: 'state-contrast RL for multi-turn tool hallucination (StateAlign; not async stragglers)'
    reason: 'SAO remains async straggler replay; StateAlign is BFCL-v4 tool-state contrast'
    use_instead: method:statealign
  - when: 'multi-turn RL mainly error recovery / long-horizon, not per-step quality'
    reason: 'Gotcha on what multi-turn RL buys; does not retarget SAO'
    use_instead: paper:multi-turn-rl-budget
  - when: 'group-relative actor-critic bootstrap then single-rollout GAE (Li2SAO)'
    reason: 'SAO remains async straggler replay; Li2SAO bootstraps a light critic then switches to single-rollout GAE'
    use_instead: method:li2sao
  - when: 'discrepancy-lag correction of sampler/trainer mismatch (DLC)'
    reason: 'SAO remains async stragglers; DLC splits numerical discrepancy from policy lag'
    use_instead: method:dlc
  - when: 'turn-scale advantage plus turn-level IS (MPO), not async stragglers'
    reason: 'SAO remains async; MPO is multiscale credit'
    use_instead: method:mpo
  - when: "harness scaling / train through a factorized harness space (Harness Scaling)"
    reason: "SAO remains async stragglers; Harness Scaling varies the execution harness"
    use_instead: "method:harness-scaling"
  - when: "stateful data-centric agentic RL / SQL env isolation (BIRD-RL)"
    reason: "SAO remains async tool-latency; BIRD-RL is a four-stage curriculum plus trajectory-scoped DB replica reuse"
    use_instead: "method:bird-rl"
  - when: "calibrated MCP rollout budgets / Discord harness tests (BRACE)"
    reason: "SAO remains async stragglers; BRACE allocates group rollouts from a correlated success bank"
    use_instead: "method:brace"
  - when: "Qwen3.8-Flash-Next long-horizon agentic RL systems (FlashNext-RL)"
    reason: "SAO remains the async algorithm; FlashNext-RL is a Flash-Next systems recipe"
    use_instead: "method:flashnext-rl"
  - when: "async SWE RL co-design baseline / overfit-on-small-pool (Arctic-SWE)"
    reason: "SAO remains the async algorithm; Arctic-SWE is a Prime-RL SWE co-design recipe"
    use_instead: "method:arctic-swe"
  - when: "windowed interaction RL for autonomous MLE agents (MLExpert / WIRL)"
    reason: "SAO remains async stragglers; MLExpert is WIRL on MLE trajectories"
    use_instead: "method:mlexpert"
  - when: "async single-rollout SWE recipe (Muon + token-avg loss + truncated IS)"
    reason: "SAO remains async straggler replay; muon-lh-rl is an optimizer/loss recipe on SPO"
    use_instead: "method:muon-lh-rl"
  - when: "replace IS weight ρ by ρ^α to hit a target ESS"
    reason: "SAO remains async straggler replay; TETPO tempers IS weights"
    use_instead: "method:tetpo"
  - when: "sampler-anchored KL least-squares without IS clipping"
    reason: "SAO remains async straggler replay; KLPO is a one-rollout sampler-anchored update"
    use_instead: "method:klpo"
  - when: "coupled policy-side IS and advantage-staleness TD correction"
    reason: "SAO remains async straggler replay; COPC couples actor IS with advantage TD reweighting"
    use_instead: "method:copc"
  - when: "lossless (no-staleness) overlap of GRPO/OPD gradient computation with rollout"
    reason: "SAO remains async straggler replay; ThunderSyncRL overlaps gradient with rollout without staleness"
    use_instead: "method:thundersyncrl"
  - when: "sparse-outcome coverage / anti-drift on a small revisited task pool, not async latency"
    reason: "SAO is the async straggler default; CANOPY/DRACO own outcome-only long-horizon agent RL"
    use_instead: "task:outcome-only-long-horizon-agent-rl"
  - when: "train a live-web multi-hop search agent (SFT-RL climbing), not async stragglers"
    reason: "Iris owns that search-agent recipe; SAO remains straggler replay"
    use_instead: "method:iris"
  - when: "build an agent rather than train a policy"
    reason: "SAO trains a policy; the harness default is mini-SWE-agent"
    use_instead: "method:mini-swe-agent"
  - when: "diagnose which multi-turn tool calls are trainable (nested sampling / contextual bandit)"
    reason: "SAO is async straggler replay; Critical-State RL selects which turns receive gradient"
    use_instead: "method:critical-state-rl"
  - when: "distill optimized-harness behaviors into weights under a fixed target harness"
    reason: "SAO is async RL; Harness-Zero is agent-as-harness SFT"
    use_instead: "method:harness-zero"
  - when: "multi-stage agent capability stacking / continual learning"
    reason: "SAO is async straggler replay; ACLArena stacks sequential post-train stages"
    use_instead: "task:agent-continual-learning"
  - when: "category see-saw on heterogeneous SWE RL"
    reason: "SAO is the async algorithm; Category-Aware SWE Experts split and reintegrate categories"
    use_instead: "task:swe-agent-category-expert-rl"
  - when: "Actor-then-Critic IS-aligned critic rather than async stragglers"
    reason: "SAO remains async first hop; PACT's SWE lift does not retarget SAO"
    use_instead: "method:pact"
  - when: "structural credit split for tool-call vs natural-language-summary tokens, not async stragglers"
    reason: "SAO remains async first hop; SLCA-GRPO routes segment advantages"
    use_instead: "task:tool-agent-segment-credit"
  - when: "CEM-style critic-free RFT from replay when group rollouts are impractical (stateful sandboxes)"
    reason: "SAO remains async straggler replay; FTW is CEM-style ordinal filter on replay when GRPO groups cannot be reconstructed"
    use_instead: "method:ftw"
last_reviewed: '2026-12-16'
papers:
  - paper:grace
  - paper:gradient-aware-scheduling
  - paper:seqsc
  - paper:maco-rl
  - paper:splice
  - paper:gumbel-substitution
  - paper:weir
  - paper:flashreinforce
  - paper:statealign
  - paper:multi-turn-rl-budget
  - paper:muon-lh-rl
  - paper:sao
  - paper:probe-the-harness
  - paper:mlexpert
recipes:
  - recipe:sao
claims:
  - benchmark: "Agentic Async Trajectories & Tool-Use RL"
    metric: "async rollout throughput & reward"
    value: "Default SOTA for agentic async RL"
    baseline: "Group-GRPO"
    date: "2026-08-26"
    verified: true
    notes: "Decouples environment tool execution from policy gradient updates with importance-corrected replay buffers."
tags:
  - post-training
  - rl-alignment
  - agentic
  - async-rl
  - sao
  - sota
---

# SAO (Single-Rollout Asynchronous Optimization)

## Method Overview
SAO (Single-Rollout Asynchronous Optimization) solves the straggler bottleneck in multi-turn agent environments (tool calls, code sandboxes, SWE benchmarks):
1. **Single Rollout per Prompt**: Uses 1 rollout per prompt coupled with a learned value model, avoiding costly multi-sample synchronization under variable execution latency.
2. **Double-Sided Token Clipping**: Applies symmetric token-level clipping bounds for stable asynchronous updates.
3. **Agentic Async Scale**: Successfully adopted in large-scale agentic training (e.g. GLM-5.2). Does not replace dense math/code optimizers like CISPO.

## When to Use
- Default SOTA optimizer for agentic async RL and tool-calling environments.

## Relation to Existing SOTA
- Remains SOTA for `task:agentic-async-rl`. Does **not** own outcome-only long-horizon coverage (`method:canopy`) or outcome-blind rubric credit (`method:draco`).
- Pre-RL tool OPKD with persistent lookahead (`method:pta`) is not this shelf: lookahead fills idle distill capacity under a fixed teacher; SAO owns async policy-train stragglers.
- Multi-turn trainability diagnostic (`method:critical-state-rl`) selects which calls receive gradient; it does not replace SAO. Harness distillation into weights is `method:harness-zero`.
- Multi-stage agent continual learning is `method:aclarena`. Category-aware SWE expert RL is `method:category-aware-swe-experts`. Neither replaces SAO.
- Actor-then-Critic IS (`method:pact`) is a token-level critic recipe. SWE-Verified +3.8 vs SAO is mention-only and does not retarget this async first hop.

## Supersession
- Supersedes synchronous `method:grpo` / `method:dr-grpo` for agentic asynchronous tasks.
