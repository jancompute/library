---
id: method:cispo
type: method
title: "CISPO (Clipped IS-weight Policy Optimization)"
category: "rl-alignment"
status: sota
sota_for:
  - task:math-code-rl-dense
  - task:reasoning-rl-alignment
supersedes:
  - method:dapo
do_not_use_for:
  - when: 'verifier-free think/stop self-distill (SkipStop; not Pass@1 CISPO / not When2Think)'
    reason: 'CISPO remains Pass@1 RLVR; SkipStop distills skip/stop from a frozen self-teacher without a domain verifier'
    use_instead: method:skipstop
  - when: 'weight-space programming as a GRPO substitute (WSP; not Pass@1 CISPO)'
    reason: 'Gotcha: WSP is format/termination repair, not a GRPO substitute. Does not retarget CISPO'
    use_instead: paper:wsp-vs-grpo
  - when: 'granularity-decoupled privileged OPD then RLVR (DIGE; not Pass@1 CISPO / not VISTA)'
    reason: 'CISPO remains Pass@1 RLVR; DIGE Stage II is teacher-free RLVR after privileged Stage I'
    use_instead: method:dige
  - when: 'data-source spike rewrite/filter (Content Clipping; not Pass@1 CISPO / not ARG / not AGN)'
    reason: 'CISPO remains Pass@1; Content Clipping rewrites or filters gradient-norm spike batches'
    use_instead: method:content-clipping
  - when: 'stop until both outcomes + predictable baseline (stopped-sum; not Pass@1 CISPO / not NGU / not ThinkPrior)'
    reason: 'CISPO remains Pass@1; stopped-sum waits until both outcomes appear then uses a predictable baseline'
    use_instead: method:stopped-sum
  - when: 'variance-aware GSPO sequence clip (VA-SPO; not Pass@1 CISPO / not GAPO)'
    reason: 'CISPO remains Pass@1; VA-SPO is a GSPO-host sequence clip from group reward σ_r'
    use_instead: method:va-spo
  - when: 'critical batch size / prompt vs rollout GRPO CBS (CBS-GRPO; not Pass@1 CISPO / not two-clocks)'
    reason: 'CISPO remains Pass@1; CBS-GRPO is a GRPO batch-scaling measurement, not a loss'
    use_instead: method:cbs-grpo
  - when: 'competence-aware mixed-outcome selection + error-targeted intermediates (CASE; not MagicBeanStalk / not NGU / not Pass@1 CISPO)'
    reason: 'CISPO remains Pass@1; CASE is a competence-boundary data plug-in on GRPO'
    use_instead: method:case
  - when: 'sequence-level score centering / optional-stopping mean-one running ratio (SeqSC; not Pass@1 CISPO / not RSC)'
    reason: 'CISPO remains Pass@1; SeqSC is sequence-level centering of IS weights'
    use_instead: method:seqsc
  - when: 'entropy-rank token keep-mask on DAPO/GRPO (CreditFilter; not GMTS |E·ω|)'
    reason: 'CISPO remains Pass@1; CreditFilter is a DAPO-host within-response entropy-rank window'
    use_instead: method:creditfilter
  - when: 'LoRA RLVR rank collapse / structure over scale (not rsLoRA + LR sweep / not CISPO default)'
    reason: 'Gotcha: vanilla LoRA collapses at high rank under cold-start GRPO; does not retarget CISPO'
    use_instead: paper:lora-rlvr-rank-collapse
  - when: 'critic-free single-rollout async RL (FlashREINFORCE; not Pass@1 CISPO)'
    reason: 'CISPO remains Pass@1; FlashREINFORCE is critic-free one-rollout async REINFORCE'
    use_instead: method:flashreinforce
  - when: 'likelihood-gated on-policy RLVR / drop old-policy logp (LGPO; not Pass@1 CISPO)'
    reason: 'CISPO remains Pass@1; LGPO drops old-policy likelihoods and gates on current logp'
    use_instead: method:lgpo
  - when: 'trait hitchhiking / non-targeted trait drift under GRPO'
    reason: 'Gotcha: unrewarded traits hitchhike with GRPO selection; does not retarget CISPO'
    use_instead: paper:trait-hitchhiking
  - when: 'AI-designed RLVR scaffolds / AutoScaffold (not Pass@1 CISPO / not RGPO GT-rationale)'
    reason: 'CISPO remains Pass@1; AutoScaffold is a frozen-teacher prompt-scaffold overlay'
    use_instead: method:autoscaffold
  - when: 'verifiable RL misalignment / reward-context shortcuts'
    reason: 'Gotcha: a checker can certify a context-illegal shortcut; does not retarget CISPO'
    use_instead: paper:verifiable-rl-misalignment
  - when: 'margin-credit token reweight of GRPO advantages (MCPO; not Pass@1 CISPO)'
    reason: 'CISPO remains Pass@1; MCPO redistributes the same GRPO advantage by top-2 margin'
    use_instead: method:mcpo
  - when: 'dense Monte-Carlo process rewards vs outcome GRPO at matched tokens'
    reason: 'Gotcha: MC process rewards can lose at equal tokens; does not retarget CISPO'
    use_instead: paper:dense-rewards-grpo
  - when: 'coverage collapse / APMD reference resets in post-train PG'
    reason: 'Gotcha: REINFORCE/PPO/GRPO can drop mass on optimal responses; does not retarget CISPO'
    use_instead: paper:coverage-collapse-reference-resets
  - when: 'adaptive entropy-sparing length control (AES; not Pass@1 CISPO)'
    reason: 'CISPO remains Pass@1; AES is a GRPO-host entropy-sparing length plug-in'
    use_instead: method:aes
  - when: 'fixed-budget RLVR trades test-time scaling for in-budget accuracy'
    reason: 'Gotcha: a rollout cap can be internalized; does not retarget CISPO'
    use_instead: paper:budget-internalization
  - when: 'routed off-mode GRPO diversity (ROAM-GRPO; not Pass@1 CISPO)'
    reason: 'CISPO remains Pass@1; ROAM is coverage/diversity on a GRPO host'
    use_instead: method:roam-grpo
  - when: 'conformal adaptive GRPO group size (C-GRPO; not Pass@1 CISPO)'
    reason: 'CISPO remains Pass@1; C-GRPO is a conformal group-size plug-in on GRPO'
    use_instead: method:c-grpo
  - when: 'local continue-vs-conclude length control (LoCo)'
    reason: 'CISPO remains Pass@1; LoCo is a frozen-prefix length plug-in'
    use_instead: method:loco
  - when: 'recoverable RLVR frontier / one-shot restage (ReSI-Math)'
    reason: 'CISPO remains Pass@1; ReSI-Math restages one-shot RLVR'
    use_instead: method:resi-math
  - when: 'RLVR sharpens existing paths rather than internal error probes'
    reason: 'Gotcha: this RLVR run reorders paths; does not retarget CISPO'
    use_instead: paper:rlvr-sharpens
  - when: 'RLVR ID derivation collapses to brute-force under OOD'
    reason: 'Gotcha: ID derivation is not OOD strategy transfer; does not retarget CISPO'
    use_instead: paper:not-all-reasoning-generalizes
  - when: 'factored ability-difficulty RLVR scheduler (FADE)'
    reason: 'CISPO remains Pass@1; FADE is a prompt scheduler'
    use_instead: method:fade
  - when: 'group-dependent rewards / Team-GRPO (alpha=+1; not Pass@1 CISPO)'
    reason: 'CISPO remains Pass@1 with independent verifier rewards'
    use_instead: method:team-grpo
  - when: 'scramble-order CoT causality reward (CRoS)'
    reason: 'CISPO remains Pass@1; CRoS adds a scramble-order causality reward on a GRPO host'
    use_instead: method:cros
  - when: 'steering-vector advantage-repair on all-wrong GRPO groups (SV-Training)'
    reason: 'CISPO remains Pass@1; SV-Training repairs GRPO advantages on all-wrong groups'
    use_instead: method:sv-training
  - when: 'sequence confidence-aligned RL (SCARL)'
    reason: 'CISPO remains Pass@1; SCARL reshapes advantages by confidence gap'
    use_instead: method:scarl
  - when: 'hierarchical hint-based reward for math RLVR (H2R)'
    reason: 'CISPO remains Pass@1; H2R adds sub-question hint rewards'
    use_instead: method:h2r
  - when: 'pass@1 vs pass@k no-free-lunch under RLVR'
    reason: 'Gotcha: every pass@1 gain has a pass@k price; does not retarget CISPO'
    use_instead: paper:rlvr-no-free-lunch
  - when: 'policy-intrinsic exploration then self-distill (SEPO)'
    reason: 'CISPO remains Pass@1; SEPO elicits then distills in-distribution solutions'
    use_instead: method:sepo
  - when: 'rollout-agreement reward on verified-correct GRPO traces (RoAR)'
    reason: 'CISPO remains Pass@1; RoAR adds agreement among verified-correct traces'
    use_instead: method:roar
  - when: 'budgeted strong-verifier audits on low-pass GRPO groups (Hack-Audit / LB)'
    reason: 'CISPO remains Pass@1; LB spends a strong-verifier budget on low-pass groups'
    use_instead: method:hack-audit
  - when: 'sign law for entropy drift under sampler mismatch'
    reason: 'Gotcha: sampler mismatch sets the sign of entropy drift; does not retarget CISPO'
    use_instead: paper:sign-law-entropy-rlvr
  - when: 'intervention-certified / sigma-weighted SFT-RL amplification gate'
    reason: 'Gotcha: hybrid SFT/RL can amplify pretrained tool-pattern behavior; does not retarget CISPO'
    use_instead: paper:intervention-certified
  - when: 'Stabilized Selective Scalable Actor-Critic (S3AC), not Pass@1'
    reason: 'CISPO remains Pass@1; S3AC is a long-CoT critic recipe'
    use_instead: method:s3ac
  - when: "gradient-informed filtering of distillation tokens inside distillation-augmented RL (GIFT)"
    reason: "GIFT is a distill+RL token filter; method:cispo remains Pass@1"
    use_instead: "method:gift"
  - when: "mix-policy RL under expert prefix guidance with selective rollback (MOER)"
    reason: "CISPO remains on-policy Pass@1; MOER mixes expert prefixes then rolls back unhelpful guidance"
    use_instead: "method:moer"
  - when: "direction-aware token credit from reward-model gradients (DATC)"
    reason: "CISPO remains sequence-IS Pass@1; DATC reweights tokens by the RM-gradient component along the sampled action"
    use_instead: "method:datc"
  - when: "causal bounds / intervention-aware CoT monitorability (not Pass@1)"
    reason: "Gotcha on CoT monitor evals; does not retarget CISPO"
    use_instead: "paper:monitorability-causal"
  - when: "retry-aware policy optimization for RLVR (ReAPO)"
    reason: "CISPO remains Pass@1; ReAPO serializes failed GRPO attempts as SSP credit"
    use_instead: "method:reapo"
  - when: "sharpness-aware RLVR against distribution sharpening (Flat-RLVR)"
    reason: "CISPO remains Pass@1; Flat-RLVR searches flat-reward regions on a GRPO host"
    use_instead: "method:flat-rlvr"
  - when: "exact-KL prefix importance-ratio clipping (EPIC)"
    reason: "CISPO remains token-IS Pass@1; EPIC clips the prefix reverse-KL coordinate r-1-log r"
    use_instead: "method:epic"
  - when: "unsupervised post-training for CoT monitorability"
    reason: "CISPO remains Pass@1; this stage maximizes mutual information between CoT and the output"
    use_instead: "method:monitorability-trainable"
  - when: "predicting detectable reward-hacking onset before an RL run (SimHack)"
    reason: "Gotcha: onset is recipe-dependent; does not retarget CISPO"
    use_instead: "paper:simhack"
  - when: "on-policy verifier audit collapse as the policy masters one conjunct"
    reason: "Gotcha: component-verifier AUC can invert as the policy improves; does not retarget CISPO"
    use_instead: "paper:on-policy-audit-collapse"
  - when: "activation-space steering exploration for RLVR (ASE)"
    reason: "CISPO remains Pass@1; ASE diversifies GRPO rollouts"
    use_instead: "method:ase"
  - when: "sparse RL relaxation for LLM reasoning (SpaRLax / soft-CoT)"
    reason: "CISPO remains discrete-token Pass@1; SpaRLax is soft-CoT RL"
    use_instead: "method:sparlax"
  - when: "reward misspecification vs CoT monitorability"
    reason: "Gotcha: misspecified rewards degrade CoT monitors; does not retarget CISPO"
    use_instead: "paper:reward-misspecification-cot"
  - when: "adaptive replay for RLVR reasoning diversity (TAR)"
    reason: "CISPO remains Pass@1; TAR replays undersampled correct modes"
    use_instead: "method:tar-rlvr"
  - when: "sparse prefix probes then redistributed GRPO credit (ProbePO)"
    reason: "CISPO remains Pass@1; ProbePO is critic-free segment credit on a GRPO host"
    use_instead: "method:probe-po"
  - when: "what RL brings to reasoning (sparse decision replace)"
    reason: "Gotcha: most GRPO pass@1 lives in ~4% of greedy tokens; does not retarget CISPO"
    use_instead: "paper:what-rl-brings"
  - when: "what outcome RL buys (finishing / reliability / rarely reach)"
    reason: "Gotcha: most pass@1 at tight budgets is finishing, not reach; does not retarget CISPO"
    use_instead: "paper:outcome-rl-buys"
  - when: "GRPO vs rejection-sampling FT controlled comparison"
    reason: "Gotcha: GRPO still beats tuned RFT on a procedural task; does not retarget CISPO"
    use_instead: "paper:grpo-vs-rft"
  - when: "anatomy of off-policy PG (IS / KL / baselines)"
    reason: "Gotcha on off-policy PG consistency; does not retarget CISPO"
    use_instead: "paper:off-policy-pg-anatomy"
  - when: "single-rollout token credit via causal vs hindsight JSD (HP-RLVR)"
    reason: "CISPO remains Pass@1; HP-RLVR is G=1 hindsight credit"
    use_instead: "method:hp-rlvr"
  - when: "scale RLVR EMA beta with eta so eta/(1-beta) stays in a safe regime"
    reason: "CISPO remains Pass@1; this is a momentum-coefficient rule on GRPO/AdamW"
    use_instead: "method:rlvr-momentum"
  - when: "Neyman prefix resampling μ(s)∝d(s)σ(s) via a prefix replay buffer"
    reason: "CISPO remains Pass@1; VSR resamples prefixes inside a GRPO/GiGPO host"
    use_instead: "method:vsr"
  - when: "rollout-level drop of high-probability positive-advantage traces"
    reason: "CISPO remains Pass@1; GRPODropout filters easy positives inside a GRPO-family group"
    use_instead: "method:grpodropout"
  - when: "novelty-rewarded explorer policies distilled into a student without novelty"
    reason: "CISPO remains Pass@1; ExpDis decouples exploration from the deployed reward"
    use_instead: "method:expdis"
  - when: "semifactual prompt-stability token credit on a GRPO host"
    reason: "CISPO remains Pass@1; SCAPO rescales token credit by semifactual drift"
    use_instead: "method:scapo"
  - when: "two-branch alpha-divergence sequence kernel instead of IS clip"
    reason: "CISPO remains Pass@1; ReSPO reshapes off-policy sequence weights"
    use_instead: "method:respo"
  - when: "hindsight-to-foresight distillation when verifier groups are silent"
    reason: "CISPO remains Pass@1; SRD distills hindsight into foresight on all-equal groups"
    use_instead: "method:srd"
  - when: "exploration-preserving advantage shaping (surprisal + pass rate) for RLVR"
    reason: "CISPO remains Pass@1; ExPPO reshapes the existing group advantage"
    use_instead: "method:exppo"
  - when: "low-rank gradient sketches + predicted-KL step control for RL memory"
    reason: "CISPO remains Pass@1; LoGRA is an RL memory sketch"
    use_instead: "method:logra"
  - when: "critic-free PMD / Bellman telescoping RLVR (not CISPO default)"
    reason: "CISPO remains Pass@1; BPO is a matched-settings candidate that replaces the IS ratio with a complementary-token weight"
    use_instead: "method:bpo"
  - when: "Actor-then-Critic IS-aligned critic after axiomatic token credit (not CISPO default)"
    reason: "CISPO remains Pass@1; PACT is an actor-critic / credit-alignment recipe"
    use_instead: "method:pact"
  - when: "multi-stage agent capability stacking / continual learning"
    reason: "CISPO is a Pass@1 loss; ACLArena stacks heterogeneous post-train stages"
    use_instead: "task:agent-continual-learning"
  - when: "structural credit split for tool-call vs natural-language-summary tokens (not Pass@1)"
    reason: "CISPO remains Pass@1; SLCA-GRPO routes GRPO advantages on tool-calling agents"
    use_instead: "task:tool-agent-segment-credit"
  - when: "asymmetric entropy×sign exploration credit (not Pass@1 default)"
    reason: "CISPO remains Pass@1; EAPO redistributes an existing group advantage"
    use_instead: "method:eapo"
  - when: "MoE/VL RLVR train–infer engine mismatch (calibrated IS on log-odds displacement)"
    reason: "CISPO is the dense Pass@1 loss; CIS-RL caps the train–infer mismatch ratio"
    use_instead: "method:cis-rl"
  - when: "multi-model / all-fail group salvage by peer trajectory exchange"
    reason: "CISPO remains Pass@1; GRAFT replaces all-fail groups with peer traces"
    use_instead: "method:graft"
  - when: "length-scaling tax under RLVR; route solved prompts to EMA OPD"
    reason: "CISPO remains Pass@1; LSD distills solved groups against an EMA of the online policy"
    use_instead: "method:lsd"
  - when: "branchy RLVR token cost; hindsight-divergence prefix reuse"
    reason: "CISPO remains Pass@1; HDL reuses prefixes inside a GRPO-family group"
    use_instead: "method:hdl"
  - when: "multi-reward GRPO aggregation (Pearson covariance or density-aware)"
    reason: "CISPO remains Pass@1; CorrGRPO/DARA own multi-reward aggregation"
    use_instead: "task:multi-reward-rlvr"
  - when: "cancellation-aware off-policy response mask (absolute token log-ratios)"
    reason: "CISPO remains Pass@1; CARM is a sequence-level off-policy mask"
    use_instead: "method:carm"
  - when: "catastrophic strategy collapse in RLVR (coach prompting + strategy-balancing heads)"
    reason: "CISPO remains Pass@1; Mesh Learning keeps concurrent strategy heads from collapsing"
    use_instead: "method:mesh-learning"
  - when: "on-policy parameter update direction SFT (OPSFT), not Pass@1 RLVR"
    reason: "CISPO remains Pass@1; OPSFT is cheaper SFT aligned with the on-policy gradient"
    use_instead: "method:opsft"
  - when: "adaptive ground-truth rationale scaffolding for sparse-reward RLVR"
    reason: "CISPO remains Pass@1; RGPO scaffolds GT rationales"
    use_instead: "method:rgpo"
last_reviewed: '2026-12-17'
papers:
  - paper:stopped-sum
  - paper:skipstop
  - paper:wsp-vs-grpo
  - paper:va-spo
  - paper:content-clipping
  - paper:seqsc
  - paper:creditfilter
  - paper:lora-rlvr-rank-collapse
  - paper:budget-internalization
  - paper:flashreinforce
  - paper:lgpo
  - paper:trait-hitchhiking
  - paper:autoscaffold
  - paper:verifiable-rl-misalignment
  - paper:mcpo
  - paper:dense-rewards-grpo
  - paper:coverage-collapse-reference-resets
  - paper:aes
  - paper:rlvr-sharpens
  - paper:not-all-reasoning-generalizes
  - paper:rlvr-no-free-lunch
  - paper:sign-law-entropy-rlvr
  - paper:intervention-certified
  - paper:monitorability-causal
  - paper:simhack
  - paper:on-policy-audit-collapse
  - paper:reward-misspecification-cot
  - paper:what-rl-brings
  - paper:outcome-rl-buys
  - paper:grpo-vs-rft
  - paper:off-policy-pg-anatomy
  - paper:hp-rlvr
  - paper:rlvr-momentum
  - paper:two-clocks-rlvr
  - paper:thinking-leakage
  - paper:llm-abstention
  - paper:exppo
  - paper:logra
  - paper:minimax-m1
  - paper:scalerl
  - paper:spurious-advantage-grpo
  - paper:rlvr-group-correlation
  - paper:sharpening-tax
recipes:
  - recipe:cispo
claims:
  - benchmark: "MATH-500 / AIME 2024 / LiveCodeBench"
    metric: "pass@1 accuracy & sample efficiency"
    value: "Default SOTA for dense long-CoT reasoning RL"
    baseline: "DAPO / GRPO / PPO"
    date: "2026-08-26"
    verified: true
    notes: "MiniMax-M1 and ScaleRL recipe with clipped importance sampling."
tags:
  - post-training
  - rl-alignment
  - dense-rl
  - cispo
  - sota
---

# CISPO (Clipped IS-weight Policy Optimization)

## Method Overview
CISPO (Clipped IS-weight Policy Optimization) establishes the state-of-the-art reinforcement learning standard for dense reasoning models:
1. **Clipped IS-Weight Formulation**: Clips \(\text{sg}(\text{clip}(\rho))\) directly on the importance sampling weight (with stop-gradient) rather than standard PPO-surrogate objective clipping, ensuring every token (including rare forks) receives a non-zero gradient.
2. **Dense Reasoning Alignment**: Maximizes verifiable pass@1 accuracy across competitive math and programming benchmarks.

## Implementation & Frameworks
- Repository: `https://github.com/MiniMax-AI/MiniMax-M1`
- Supported in NeMo-RL and ms-swift via `loss_type=cispo`.

## When to Use
- Default SOTA optimizer for dense model math and code reasoning RL.

## Relation to Existing SOTA
- Remains the dense math/code RLVR default for Pass@1 when labels exist. GRPO inside `method:j-zero` is that method's inner self-play optimizer, not a change to this default.
- Optional critic-free PMD candidate (`method:bpo`): Bellman telescoping; complementary-token mismatch weight. Matched AIME24–26 Avg@32 50.5% vs this method 47.4% on Qwen3-30B-A3B-Base. Does not replace CISPO. No public code.
- Optional Actor-then-Critic IS (`method:pact`): axiomatic token credit then critic IS. Does not replace CISPO. Empty GitHub stub.
- For Pass@K / reasoning coverage or a no-backward memory budget, use `method:es-reasoning` on `task:passk-reasoning-coverage`. That is not a GRPO revival and does not replace CISPO.
- Optional token-filter plug-in: `method:gmts`. Example-reweight plug-in: `method:diem`. First-mistake process credit: `method:cliff` (not a PRM; does not replace VeriGate). Sample-level GRPO/OPSD router: `method:self-routing`. Adaptive IS clip: `method:gapo` (does not replace CISPO). RLVR+self-OPD loop: `method:rise` (does not replace CISPO, OPD, or OPSA). Tool-using pre-RL OPKD: `method:pta` (does not replace CISPO). Teacher-free unlabeled train-time self-adaptation: `method:opsa`. Olympiad NL proof TTC: `method:nemotron-imo-gold` (does not replace CISPO). None of these replace CISPO when labels exist.

## Supersession
- Supersedes `method:dapo` as the dense RL default (DAPO remains as a systems reference).

## Gotchas & Failure Modes
- Group-relative magnitude $|\hat{A}|=\sqrt{n^-/n^+}$ can reward lucky guesses on bounded-answer items, bounded sub-cases inside open math (~56% of MATH-7.5K by answer shape), and search-agent trajectories that cash out via outcome-only exact match (`paper:spurious-advantage-grpo`). CISPO still clips IS weights, not this composition-dependent scale. Do not revive GRPO or promote SignBalance over CISPO.
- Within-group verifier errors are correlated (`method:rlvr-group-correlation`, ρ≈0.53, Kish n_eff≈1.70 at k=8). Hygiene, not a CISPO replacement.
