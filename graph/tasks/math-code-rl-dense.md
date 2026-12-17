---
id: task:math-code-rl-dense
type: task
title: "Mathematical and Code RL Reasoning (Dense Policies)"
domain: "post-training"
summary: "Reinforcement learning on verifiable mathematical and coding tasks using dense transformer policies."
scope: "Single-turn (or short-CoT) dense math/code RLVR with a programmatic verifier. Pass@1 default is CISPO."
out_of_scope:
  - "Long-horizon interactive agents judged only at episode end (CANOPY / DRACO)"
  - "Async tool-latency RL (SAO)"
  - "Live-web multi-hop search-agent training (Iris)"
  - "Pass@K / coverage / no-backward (ES-reasoning / DATPO)"
  - "Olympiad NL proofs / IMO TTC (Nemotron IMO Gold)"
  - "Multimodal VL prompt scaffolding / online EPS curriculum (not dense text Pass@1)"
  - "Multi-stage agent capability stacking / continual learning (ACLArena)"
  - "Structural tool vs summary credit under GRPO (SLCA-GRPO)"
  - "MoE train–infer engine mismatch IS (CIS-RL)"
  - "Multi-reward GRPO aggregation (CorrGRPO / DARA)"
  - "Cancellation-aware off-policy sequence masking (CARM)"
  - "MCMC projection sampling then ordinary SFT (Sampling SFT)"
redirects:
  - when: "verifier-free think/stop self-distillation (SkipStop; not Pass@1 CISPO / not When2Think / not LoCo)"
    to: "method:skipstop"
  - when: "weight-space programming is format/termination repair, not a GRPO substitute (WSP)"
    to: "paper:wsp-vs-grpo"
  - when: "granularity-decoupled privileged OPD then RLVR (DIGE; not Pass@1 CISPO / not VISTA)"
    to: "method:dige"
  - when: "train expected success under a distribution over test-time sampling budgets (BDRL; not Pass@1 CISPO / not ES-reasoning)"
    to: "method:bdrl"
  - when: "concave power utilities for multi-objective RL (PowerRL; not Pass@1 CISPO / not Harmony / not CorrGRPO)"
    to: "method:powerrl"
  - when: "intra-group consensus reward plus extrinsic outcome (CaIR; not Pass@1 CISPO / not ExpDis / not ROAM-GRPO)"
    to: "method:cair"
  - when: "gradient-norm spike rewrite/filter at the data source (Content Clipping; not Pass@1 CISPO / not ARG / not AGN)"
    to: "method:content-clipping"
  - when: "stop until both outcomes + predictable baseline (stopped-sum; not Pass@1 CISPO / not NGU / not ThinkPrior)"
    to: "method:stopped-sum"
  - when: "variance-aware GSPO sequence clip from group reward std (VA-SPO; not Pass@1 CISPO / not GAPO / not skipped VASPO)"
    to: "method:va-spo"
  - when: "asymmetric reread / outcome-gated reread credit (ARG; not Pass@1 CISPO / not Cliff / not GMTS)"
    to: "method:arg"
  - when: "adaptive group number against endogenous forgetting (AGN; not Pass@1 CISPO / not TAR / not endogenous-forgetting-rl)"
    to: "method:agn"
  - when: "off-policy hindsight distillation of teacher GRPO traces (OPHD; not Pass@1 CISPO / not live reverse-KL OPD)"
    to: "method:ophd"
  - when: "critical batch size / prompt vs rollout GRPO CBS (CBS-GRPO; not Pass@1 CISPO / not two-clocks)"
    to: "method:cbs-grpo"
  - when: "competence-aware mixed-outcome selection + error-targeted intermediates (CASE; not MagicBeanStalk / not NGU / not Pass@1 CISPO)"
    to: "method:case"
  - when: "sequence-level score centering / optional-stopping mean-one running ratio (SeqSC; not Pass@1 CISPO / not RSC)"
    to: "method:seqsc"
  - when: "Thompson-sampled GRPO prompt curriculum / zero-variance groups (TSC; not NGU / not ThinkPrior / not Pass@1 CISPO)"
    to: "method:tsc-grpo"
  - when: "train the sampler not the trainer / replay hidden states logits routing (Sampler Replay; not TRACE / not Gumbel / not Pass@1 CISPO)"
    to: "method:sampler-replay"
  - when: "nearest-verified-program SFT on failed GRPO rollouts (Repair Witnesses; not Pass@1 CISPO / not PICO / not GRAFT)"
    to: "method:repair-witnesses"
  - when: "activation-fitted QR projection for 24GB RLVR (PocketRL / ActGRA; not Pass@1 CISPO / not SCALE)"
    to: "method:pocketrl"
  - when: "three-signal fusion of verifier + teacher discrepancy + teacher adaptation (MOPA; not Pass@1 CISPO / not OPDVR)"
    to: "method:mopa"
  - when: "endogenous forgetting in on-policy RL / successful-trajectory replay (not Pass@1 CISPO / not TAR diversity replay)"
    to: "paper:endogenous-forgetting-rl"
  - when: "attention process RM mixed into GRPO/GPG/DAPO (APRM; not TIPS / not Pass@1 CISPO)"
    to: "method:aprm"
  - when: "SAE-guided token credit on GRPO/GSPO (SAEPO; not GMTS |E·ω| / not CreditFilter)"
    to: "method:saepo"
  - when: "entropy-rank token keep-mask on DAPO/GRPO (CreditFilter; not GMTS |E·ω|)"
    to: "method:creditfilter"
  - when: "LoRA RLVR rank collapse / structure over scale (not rsLoRA + LR sweep / not CISPO default)"
    to: "paper:lora-rlvr-rank-collapse"
  - when: "hint-augmented GRPO via residual activation steering (ASH; not Pass@1 CISPO / not H2R / not Guided-RLVR / not SV-Training)"
    to: "method:ash"
  - when: "reverse-KL score centering of regularized IS (RSC; not Pass@1 CISPO)"
    to: "method:rsc"
  - when: "critic-free single-rollout async RL (FlashREINFORCE; not Pass@1 CISPO)"
    to: "method:flashreinforce"
  - when: "likelihood-gated on-policy RLVR / drop old-policy logp (LGPO; not Pass@1 CISPO)"
    to: "method:lgpo"
  - when: "trait hitchhiking / non-targeted trait drift under GRPO (not Pass@1 CISPO)"
    to: "paper:trait-hitchhiking"
  - when: "AI-designed RLVR scaffolds / AutoScaffold (not Pass@1 CISPO / not RGPO GT-rationale)"
    to: "method:autoscaffold"
  - when: "verifiable RL misalignment / reward-context shortcuts (not Pass@1 CISPO)"
    to: "paper:verifiable-rl-misalignment"
  - when: "margin-credit token reweight of GRPO advantages (MCPO; not Pass@1 CISPO)"
    to: "method:mcpo"
  - when: "dense Monte-Carlo process rewards vs outcome GRPO at matched tokens"
    to: "paper:dense-rewards-grpo"
  - when: "coverage collapse / APMD reference resets in post-train PG"
    to: "paper:coverage-collapse-reference-resets"
  - when: "adaptive entropy-sparing length control (AES; not Pass@1 CISPO)"
    to: "method:aes"
  - when: "local continue-vs-conclude length control (LoCo; not Pass@1 CISPO)"
    to: "method:loco"
  - when: "recoverable RLVR frontier / one-shot restage (ReSI-Math; not Pass@1 CISPO)"
    to: "method:resi-math"
  - when: "factored ability-difficulty RLVR scheduler (FADE)"
    to: "method:fade"
  - when: "group-dependent rewards / Team-GRPO (alpha=+1; not Pass@1 CISPO)"
    to: "method:team-grpo"
  - when: "RLVR sharpens existing paths rather than internal error probes"
    to: "paper:rlvr-sharpens"
  - when: "RLVR ID derivation collapses to brute-force under OOD"
    to: "paper:not-all-reasoning-generalizes"
  - when: "scramble-order CoT causality reward (CRoS)"
    to: "method:cros"
  - when: "steering-vector advantage-repair on all-wrong GRPO groups (SV-Training)"
    to: "method:sv-training"
  - when: "sequence confidence-aligned RL (SCARL)"
    to: "method:scarl"
  - when: "hierarchical hint-based reward for math RLVR (H2R)"
    to: "method:h2r"
  - when: "pass@1 vs pass@k no-free-lunch under RLVR"
    to: "paper:rlvr-no-free-lunch"
  - when: "steering-token exploration for RLVR (Guided-RLVR)"
    to: "method:guided-rlvr"
  - when: "conformal adaptive GRPO group size (C-GRPO; not Pass@1 CISPO)"
    to: "method:c-grpo"
  - when: "offline BAMDP GRPO rollout allocation (AdaRoll-GRPO)"
    to: "method:adaroll-grpo"
  - when: "policy-compatible joint decoding when all rollouts fail (PICO; not Pass@1 default)"
    to: "method:pico"
  - when: "policy-intrinsic exploration then self-distill (SEPO)"
    to: "method:sepo"
  - when: "rollout-agreement reward on verified-correct GRPO traces (RoAR)"
    to: "method:roar"
  - when: "budgeted strong-verifier audits on low-pass GRPO groups (Hack-Audit / LB)"
    to: "method:hack-audit"
  - when: "sign law for entropy drift under sampler mismatch"
    to: "paper:sign-law-entropy-rlvr"
  - when: "intervention-certified / sigma-weighted SFT-RL amplification gate"
    to: "paper:intervention-certified"
  - when: "Stabilized Selective Scalable Actor-Critic (S3AC), not Pass@1"
    to: "method:s3ac"
  - when: "gradient-informed filtering of distillation tokens inside distillation-augmented RL (GIFT)"
    to: "method:gift"
  - when: "mix-policy RL under expert prefix guidance with selective rollback (MOER)"
    to: "method:moer"
  - when: "direction-aware token credit from reward-model gradients (DATC)"
    to: "method:datc"
  - when: "causal bounds / intervention-aware CoT monitorability (not Pass@1)"
    to: "paper:monitorability-causal"
  - when: "retry-aware policy optimization for RLVR (ReAPO)"
    to: "method:reapo"
  - when: "sharpness-aware RLVR against distribution sharpening (Flat-RLVR)"
    to: "method:flat-rlvr"
  - when: "exact-KL prefix importance-ratio clipping (EPIC)"
    to: "method:epic"
  - when: "unsupervised post-training for CoT monitorability"
    to: "method:monitorability-trainable"
  - when: "predicting detectable reward-hacking onset before an RL run (SimHack)"
    to: "paper:simhack"
  - when: "on-policy verifier audit collapse as the policy masters one conjunct"
    to: "paper:on-policy-audit-collapse"
  - when: "activation-space steering exploration for RLVR (ASE)"
    to: "method:ase"
  - when: "sparse RL relaxation for LLM reasoning (SpaRLax / soft-CoT)"
    to: "method:sparlax"
  - when: "reward misspecification vs CoT monitorability"
    to: "paper:reward-misspecification-cot"
  - when: "adaptive replay for RLVR reasoning diversity (TAR)"
    to: "method:tar-rlvr"
  - when: "sparse prefix probes then redistributed GRPO credit (ProbePO)"
    to: "method:probe-po"
  - when: "what RL brings to reasoning (sparse decision replace)"
    to: "paper:what-rl-brings"
  - when: "what outcome RL buys (finishing / reliability / rarely reach)"
    to: "paper:outcome-rl-buys"
  - when: "GRPO vs rejection-sampling FT controlled comparison"
    to: "paper:grpo-vs-rft"
  - when: "anatomy of off-policy PG (IS / KL / baselines)"
    to: "paper:off-policy-pg-anatomy"
  - when: "short-window RLVR via concurrent verifiable problems (CCR)"
    to: "method:ccr"
  - when: "embedding-space directional exploration / anchored noise (EDEN)"
    to: "method:eden"
  - when: "baselines and score centering under regularized importance sampling"
    to: "paper:score-centering-pg"
  - when: "rollout-level drop of high-probability positive-advantage traces (GRPODropout)"
    to: "method:grpodropout"
  - when: "novelty-rewarded explorer policies distilled into a student without novelty (ExpDis)"
    to: "method:expdis"
  - when: "semifactual prompt-stability token credit on a GRPO host (SCAPO)"
    to: "method:scapo"
  - when: "two-branch alpha-divergence sequence kernel instead of IS clip (ReSPO)"
    to: "method:respo"
  - when: "hindsight-to-foresight distillation when verifier groups are silent (SRD)"
    to: "method:srd"
  - when: "adaptive ground-truth rationale scaffolding for sparse-reward RLVR (RGPO / GA-GRPO)"
    to: "method:rgpo"
  - when: "exploration-preserving advantage shaping (surprisal + pass rate) for RLVR"
    to: "method:exppo"
  - when: "low-rank gradient sketches + predicted-KL step control for RL memory"
    to: "method:logra"
  - when: "outcome-only long-horizon interactive agent RL"
    to: "task:outcome-only-long-horizon-agent-rl"
  - when: "train asynchronous RL for a tool-use policy"
    to: "task:agentic-async-rl"
  - when: "train a live-web multi-hop search agent (SFT-RL climbing)"
    to: "task:web-search-agent-rl"
  - when: "Pass@K / coverage / no-backward rather than Pass@1"
    to: "task:passk-reasoning-coverage"
  - when: "olympiad-style natural-language proofs / IMO TTC rather than Pass@1"
    to: "task:olympiad-math-posttrain"
  - when: "in-language (L2) reasoning SFT rather than Pass@1"
    to: "task:multilingual-l2-reasoning-sft"
  - when: "multimodal VL prompt scaffolding (not dense text Pass@1)"
    to: "task:mllm-rl-prompt-curriculum"
  - when: "critic-free PMD / Bellman telescoping RLVR (not CISPO default)"
    to: "method:bpo"
  - when: "Actor-then-Critic IS-aligned critic after axiomatic token credit (not CISPO default)"
    to: "method:pact"
  - when: "multi-stage agent capability stacking / continual learning"
    to: "task:agent-continual-learning"
  - when: "structural credit split for tool-call vs natural-language-summary tokens (not Pass@1)"
    to: "task:tool-agent-segment-credit"
  - when: "MoE/VL RLVR train–infer engine mismatch (calibrated IS on log-odds displacement, not Pass@1 default)"
    to: "method:cis-rl"
  - when: "asymmetric entropy×sign exploration credit (not CISPO default, not first-mistake Cliff)"
    to: "method:eapo"
  - when: "multi-model / all-fail group salvage by peer trajectory exchange (not Pass@1 default)"
    to: "method:graft"
  - when: "length-scaling tax under RLVR; route solved prompts to EMA OPD"
    to: "method:lsd"
  - when: "branchy RLVR token cost; hindsight-divergence prefix reuse"
    to: "method:hdl"
  - when: "multi-reward GRPO aggregation (Pearson covariance or density-aware)"
    to: "task:multi-reward-rlvr"
  - when: "cancellation-aware off-policy response mask (absolute token log-ratios)"
    to: "method:carm"
  - when: "MCMC / Metropolis–Hastings projection sampling of expert traces then ordinary SFT (not CISPO default)"
    to: "method:sampling-sft"
  - when: "catastrophic strategy collapse in RLVR (coach prompting + strategy-balancing heads)"
    to: "method:mesh-learning"
  - when: "on-policy parameter update direction SFT (OPSFT), not Pass@1 RLVR"
    to: "method:opsft"
  - when: "trajectory-aware policy optimization (state-distribution gap at long horizon)"
    to: "method:tapo"
  - when: "generalized PPO via f-divergence trust-region geometry (not CISPO default)"
    to: "method:gppo"
  - when: "unified regression from offline demos plus on/off-policy rollouts (CBPO)"
    to: "method:cbpo"
  - when: "escaping the RLVR zero-advantage trap with recursive calibrated problem synthesis"
    to: "method:magicbeanstalk"
  - when: "fast and faithful RL rollouts via self-sparse speculative decoding (not the Pass@1 loss)"
    to: "method:s3r"
  - when: "outcome-only RL inducing process supervision / generative PRMs (TIPS)"
    to: "method:tips"
  - when: "Neyman prefix resampling μ(s)∝d(s)σ(s) via a prefix replay buffer (VSR)"
    to: "method:vsr"
  - when: "target-ESS tempered IS (TETPO) rather than Pass@1 CISPO"
    to: "method:tetpo"
  - when: "rollout batch size vs sqrt-LR rule; two clocks of progress vs failure"
    to: "paper:two-clocks-rlvr"
  - when: "NO-THINK-mode GRPO gains that reactivate THINK-mode behavior"
    to: "paper:thinking-leakage"
  - when: "fixed-budget RLVR trades test-time scaling for in-budget accuracy (budget internalization)"
    to: "paper:budget-internalization"
  - when: "routed off-mode GRPO diversity (ROAM-GRPO; not Pass@1 CISPO)"
    to: "method:roam-grpo"
  - when: "single-rollout token credit via causal vs hindsight JSD (HP-RLVR)"
    to: "method:hp-rlvr"
  - when: "scale RLVR EMA beta with eta so eta/(1-beta) stays in a safe regime"
    to: "method:rlvr-momentum"
current_sota:
  - method: method:cispo
    as_of: "2026-08-26"
    benchmark: "MATH-500 / AIME 2024 / LiveCodeBench"
    metric: "pass@1 accuracy & training stability"
    value: "Default SOTA for Dense RL"
    notes: "CISPO via MiniMax-M1 (2506.13585) + ScaleRL (2510.13786)."
methods:
  - method:skipstop
  - method:dige
  - method:bdrl
  - method:powerrl
  - method:cair
  - method:content-clipping
  - method:stopped-sum
  - method:va-spo
  - method:arg
  - method:agn
  - method:ophd
  - method:cbs-grpo
  - method:case
  - method:seqsc
  - method:tsc-grpo
  - method:sampler-replay
  - method:repair-witnesses
  - method:pocketrl
  - method:mopa
  - method:aprm
  - method:saepo
  - method:creditfilter
  - method:ash
  - method:rsc
  - method:flashreinforce
  - method:lgpo
  - method:autoscaffold
  - method:mcpo
  - method:aes
  - method:c-grpo
  - method:loco
  - method:resi-math
  - method:fade
  - method:team-grpo
  - method:roam-grpo
  - method:cros
  - method:sv-training
  - method:scarl
  - method:h2r
  - method:guided-rlvr
  - method:adaroll-grpo
  - method:pico
  - method:sepo
  - method:roar
  - method:hack-audit
  - method:s3ac
  - method:gift
  - method:moer
  - method:datc
  - method:reapo
  - method:flat-rlvr
  - method:epic
  - method:monitorability-trainable
  - method:ase
  - method:sparlax
  - method:tar-rlvr
  - method:probe-po
  - method:ccr
  - method:eden
  - method:hp-rlvr
  - method:rlvr-momentum
  - method:vsr
  - method:tetpo
  - method:tapo
  - method:gppo
  - method:cbpo
  - method:magicbeanstalk
  - method:s3r
  - method:tips
  - method:grpodropout
  - method:expdis
  - method:scapo
  - method:respo
  - method:srd
  - method:exppo
  - method:logra
  - method:cispo
  - method:es-reasoning
  - method:bpco
  - method:dapo
  - method:sspo
  - method:minpro
  - method:dr-grpo
  - method:grpo
  - method:gmts
  - method:diem
  - method:cliff
  - method:self-routing
  - method:opsa
  - method:gapo
  - method:rise
  - method:flowbalance
  - method:tgopd
  - method:sparse-opd-supervision
  - method:opd-then-rlvr
  - method:thinkprior
  - method:datpo
  - method:circuitlens
  - method:dataflex-rl
  - method:verpo
  - method:rlvr-group-correlation
  - method:nemotron-imo-gold
  - method:partial-reasoning-traces
  - method:mintrl
  - method:tiny-aya-l2-thinker
  - method:eps-prompt-scaffolding
  - method:ngu
  - method:when2think
  - method:bpo
  - method:aclarena
  - method:pact
  - method:slca-grpo
  - method:eapo
  - method:graft
  - method:cis-rl
  - method:lsd
  - method:hdl
  - method:corrgrpo
  - method:dara
  - method:carm
  - method:sampling-sft
  - method:mesh-learning
  - method:opsft
  - method:rgpo
last_reviewed: '2026-12-17'
tags:
  - post-training
  - reasoning
  - math
  - code
  - cispo
---

# Mathematical and Code RL Reasoning (Dense Policies)

## Problem Definition
Training dense language models to generate long chains of thought (CoT) and verifiable solutions for competitive math and coding problems.

## SOTA Recommendation (as of 2026-09-09)

- **Optional verifier-free think/stop self-distill (not Pass@1 CISPO)**: `method:skipstop` (`arXiv:2612.25461`). Frozen self as teacher; skip/stop without a domain verifier. Qwen3-8B LoRA 40% fewer tokens than thinking mode at −0.52 acc; easy skip 40% / −55% tokens; multi-turn 23–35% thinking-token save. Sibling of When2Think / LoCo / AES / LSD. No public code. Does not replace CISPO.
- **Gotcha (WSP vs GRPO)**: `paper:wsp-vs-grpo` (`arXiv:2612.25872`). Weight-space programming is format/termination repair, not a GRPO substitute. On parsed-base questions WSP improves 1/20 settings vs GRPO 12. Constrained decoding matches WSP. Code day333/wsp-vs-grpo. Does not retarget CISPO.
- **Related expected success under a budget distribution (not Pass@1 CISPO)**: `method:bdrl` (`arXiv:2612.18022`) on `task:passk-reasoning-coverage`. Qwen3-4B BeyondAIME BDRL-K8 pass@1 / pass@4096 9.6 / 83.0 vs GRPO 9.4 / 55.0. Distinct from ES-reasoning / CISPO / CaIR. No public code. Does not replace CISPO or ES-reasoning.
- **Related concave power utilities (not Pass@1 CISPO)**: `method:powerrl` (`arXiv:2612.17821`) on `task:multi-reward-rlvr`. AIME24/25/MMLU-Pro HV 0.356/0.275/0.395 vs ORBIT 0.319/0.243/0.377. Distinct from Harmony / CorrGRPO / DARA. GitHub Zanette-Labs/PowerRL HTML-only. Does not replace CISPO.
- **Optional intra-group consensus plus outcome reward (not Pass@1 CISPO)**: `method:cair` (`arXiv:2612.16560`). \(r_{\mathrm{in}}=(N-|C_p|)/(N-1)\); \(r=r_{\mathrm{ex}}(1+\beta r_{\mathrm{in}})\). AIME2025 Qwen3-8B Pass@1 42.2 vs GRPO 36.5 / DAPO 41.3, Pass@256 81.6 vs 67.8 / 77.4. Mention on `task:passk-reasoning-coverage`. Code shi-rq/CaIR. Distinct from CISPO / ExpDis / ROAM-GRPO. Does not replace CISPO or ES-reasoning.
- **Optional data-source spike rewrite/filter (not Pass@1 CISPO)**: `method:content-clipping` (`arXiv:2612.12169`). Qwen3.5-9B GRPO AIME24 64.6→82.3 / AIME25 56.0→78.7; Omega +7.9; SFT 95th-pct grad-norm −22.6%, downstream 45.8→47.4. Mention on `task:instruct-sft-alignment`. Distinct from CISPO / ARG / AGN. No public code. Does not replace CISPO.
- **Optional stop-until-both-outcomes sampler (not Pass@1 CISPO)**: `method:stopped-sum` (`arXiv:2612.14065`). Stop until both outcomes plus a predictable baseline. Qwen2.5-Math-1.5B LoRA MATH500 hard 30k-cap 0.463 vs GRPO 0.382; uncapped +5.7 [+4.8,+6.7]; MATH L3–5 0.434 vs GRPO 0.373 vs RA 0.339. Of 8.8 pp, 5.5 is the baseline and 3.3 is stopping. Distinct from NGU / ThinkPrior / C-GRPO. No public code. Does not replace CISPO.
- **Related variance-aware GSPO sequence clip (not Pass@1 CISPO)**: `method:va-spo` (`arXiv:2612.14253`) on `task:math-code-rl-moe`. Qwen3-1.7B/8B text 45.5/60.7 vs DAPO 44.6/59.5 / GSPO 44.4/59.7. Distinct from GAPO / skipped VASPO 2610.20516. Code shufangxun/vaspo. Does not replace CISPO or SAPO.
- **Optional asymmetric reread credit (not Pass@1 CISPO)**: `method:arg` (`arXiv:2612.11646`). Frozen reread tagger on mixed-group failures; mean-one weights. Qwen2.5-1.5B/3B, Llama-3.2-3B all-fact acc 67.88→75.29 (+7.42 pp) vs Uniform; commission −8.58 pp; 252 runs; 1.39% overhead. Distinct from Cliff / GMTS / CreditFilter / MCPO / SLCA-GRPO. Code ModeLiberaL/asymmetric-reread-grpo. Does not replace CISPO.
- **Optional adaptive group number (not Pass@1 CISPO)**: `method:agn` (`arXiv:2612.11064`). Reallocates a fixed GRPO budget off decided prompts near the plateau. At 3× default LR, removes 2/3 of within-task forgetting on Qwen3-0.6B Dr.GRPO and +2.4 val acc. Also Qwen3-1.7B / Llama-3.2-1B-Instruct / PPO / DAPO. Distinct from endogenous-forgetting-rl / TAR. No public code. Does not replace CISPO.
- **Related off-policy hindsight distill (not Pass@1 CISPO)**: `method:ophd` (`arXiv:2612.08251`) on `task:student-distillation`. Qwen3-8B MOPHD (D) 38.9 vs GRPO 35.7. Distinct from OPD / Rollout Reuse. No public code. Does not replace CISPO or OPD.
- **Related sequence-level score centering (not Pass@1 CISPO)**: `method:seqsc` (`arXiv:2612.02448`) on `task:fp4-rl-train-rollout-alignment`. Optional stopping on a mean-one running ratio. +14.6 / +12.7 / +6.6 vs token-level SC for Seq-TIS / GSPO / TOPR. Distinct from RSC / Grace / TRACE. No public code. Does not replace CISPO.
- **Optional Thompson-sampled GRPO curriculum (not Pass@1 CISPO)**: `method:tsc-grpo` (`arXiv:2611.39369`). Before-generation prediction of which prompts will have varied rewards. ~32% more accuracy gain; 55–96% fewer zero-variance groups; DAPO ~2× rollouts. Code +28%; 63% of uniform rollouts to best held-out. Distinct from NGU / ThinkPrior / AdaRoll / FADE / C-GRPO / DataFlex-RL. No public code. Does not replace CISPO.
- **Related sampler-gradient replay (not Pass@1 CISPO)**: `method:sampler-replay` (`arXiv:2611.41862`) on `task:fp4-rl-train-rollout-alignment`. Train the sampler; Score Centering is logits-only special case. No public code. Does not replace CISPO or TRACE / TRIAGE.
- **Optional nearest-verified-program SFT on failed GRPO rollouts (not Pass@1 CISPO)**: `method:repair-witnesses` (`arXiv:2611.35651`). Teacher-free bank of nearest verified programs. HumanEval+ T=0.2 73.2–82.2% vs GRPO 37.1–58.2 points below; 19/19 wins. Qwen3-14B Hanoi-Hard 93.6% in 230 calls vs GRPO 68.3% at 1600; 6.5× GPU. Mention on `task:all-zero-verifier-groups`. Distinct from VeriGate / SPLICE / GRAFT / PICO / projected-distillation / SRD. No public code. Does not replace CISPO.
- **Related 24GB RLVR memory stack (not Pass@1 CISPO)**: `method:pocketrl` (`arXiv:2611.37942`) on `task:full-param-memory-efficient-pretrain`. ActGRA rank 128 retains 45% vs LoGRA random 7%. 7B 113→18 GiB. MATH-500 79.9±0.6 vs LoGRA 77.6±0.4. Code dualverse-ai/pocketrl. Does not replace CISPO or SCALE.
- **Related three-signal OPD fusion (not Pass@1 CISPO)**: `method:mopa` (`arXiv:2611.37385`) on `task:student-distillation`. vs STAPO RLVR +6.76 accuracy at 4B. 79.9% of three-signal tokens conflict. No public code. Does not replace CISPO or OPD.
- **Gotcha (endogenous forgetting in on-policy RL)**: `paper:endogenous-forgetting-rl` (`arXiv:2611.35529`). Forgetting under i.i.d. prompts; ordered SFT on successful traces forgets more than shuffled; successful-trajectory replay mitigates. Distinct from TAR. No public code. Does not retarget CISPO.
- **Optional attention process RM (not Pass@1 CISPO)**: `method:aprm` (`arXiv:2611.30627`). ~46M attention process RM, ranking+counterfactual, \(\beta=0.3\). Average pass@8 +2.88%. Qwen3-1.7B GRPO 52.62→55.97; 4B GRPO 61.68→65.06. Distinct from TIPS / SAEPO. No public code. Does not replace CISPO.
- **Optional SAE-guided token credit (not Pass@1 CISPO)**: `method:saepo` (`arXiv:2611.29936`). Frozen SAE contrast of correct vs incorrect group tokens. Qwen3-1.7B GRPO math 35.56→38.68; 4B GRPO code 12.11→17.68. Distinct from GMTS / CreditFilter / APRM. No public code. Does not replace CISPO.
- **Optional within-response entropy-rank token window (not Pass@1 CISPO)**: `method:creditfilter` (`arXiv:2611.27227`). DAPO host. Three-seed vs DAPO MATH500 0.860±0.025 vs 0.783±0.107 (+7.7), AIME24 +10.5, AIME25 +9.1. Code yoctta/CreditFilter. Distinct from GMTS. Does not replace CISPO.
- **Gotcha (LoRA RLVR rank collapse)**: `paper:lora-rlvr-rank-collapse` (`arXiv:2611.27148`). Qwen3-8B DeepMath-Hard \(r=64\) 73.1% → \(r=128\) 4.7% / \(r=256\) 2.3%. Do not revive DoRA. Code Shrimpstanot/structure-over-scale. Does not retarget CISPO or lr-matters-lora.
- **Optional hint-augmented GRPO via residual steering (not Pass@1 CISPO)**: `method:ash` (`arXiv:2611.23124`). Qwen3-4B-Base pass@8 math avg 50.54 GRPO → 55.83 ASH; OOD 66.86 → 70.47 vs HILL 53.58 / 68.34. Distinct from H2R / Guided-RLVR / SV-Training / ASE. No public GitHub. Does not replace CISPO.
- **Gotcha (budget internalization)**: `paper:budget-internalization` (`arXiv:2611.26172`). Qwen3.5-4B 4k-trained: 4K +34.8 pp / 64K −30.2 pp vs base. SFT on truncated traces reproduces it. Complements When2Think / LoCo / AES / LSD / `paper:two-clocks-rlvr`. Does not retarget CISPO.
- **Related routed off-mode GRPO diversity (not Pass@1 CISPO)**: `method:roam-grpo` (`arXiv:2611.25926`) on `task:passk-reasoning-coverage`. pass@16 +4.7%. No public code. Does not replace CISPO.
- **Related reverse-KL score centering (not Pass@1 CISPO)**: `method:rsc` (`arXiv:2611.21791`) on `task:agentic-async-rl`. AppWorld 14.04 vs SC 12.28. GitHub BiEchi/rsc announced empty. Does not replace CISPO. Does not supersede `paper:score-centering-pg`.
- **Related critic-free one-rollout RL (not Pass@1 CISPO)**: `method:flashreinforce` (`arXiv:2611.18627`) on `task:agentic-async-rl`. Qwen2.5-Math-1.5B 38.0 vs GRPO +1.7 at half rollouts. Does not replace CISPO.
- **Optional likelihood-gated on-policy RLVR (not Pass@1 CISPO)**: `method:lgpo` (`arXiv:2611.15404`). Soft trust region from current-policy likelihood; drops old-policy logp. Qwen2.5-3B 3.37h→2.85h/epoch (~18%). Ratio clip is a no-op when ratio=1. No public code. Does not replace CISPO.
- **Gotcha (trait hitchhiking)**: `paper:trait-hitchhiking` (`arXiv:2611.14683`). Price equation for non-targeted traits under GRPO. Complements `paper:verifiable-rl-misalignment`. Does not retarget CISPO.
- **Optional AI-designed RLVR scaffolds (not Pass@1 CISPO)**: `method:autoscaffold` (`arXiv:2611.14515`). Frozen teacher writes class/instance scaffolds from the training log; scaffold-free eval. ALFWorld $+7.2$ / search QA $+4.0$ / math $\le +2.0$ / KernelBench $+3.0$ correctness. Mentions on `task:outcome-only-long-horizon-agent-rl` / `task:web-search-agent-rl`. No public code. Does not replace CISPO, RGPO, H2R, CANOPY, or Iris.
- **Gotcha (verifiable RL shortcuts)**: `paper:verifiable-rl-misalignment` (`arXiv:2611.12865`). Minority conflict exposure → $97.9\%$ certified profitable violations on Qwen3.5-4B GRPO. Complements `paper:simhack` / `paper:reward-misspecification-cot`. Does not retarget CISPO.
- **Optional GRPO margin-credit reweight**: `method:mcpo` (`arXiv:2611.14015`). Old-policy top-2 margin; MiniCPM5-2B $+6.55$ / Qwen3-4B $+4.75$ vs GRPO. No extra tokens. Pair with `paper:dense-rewards-grpo`. No public code. Does not replace CISPO.
- **Gotcha (dense process rewards vs tokens)**: `paper:dense-rewards-grpo` (`arXiv:2611.13560`). $1{,}668$ runs; MC process rewards $-14.3$ pp at equal tokens. Code vicky157/grpo-validation. Does not retarget CISPO or MCPO.
- **Gotcha (coverage collapse / reference resets)**: `paper:coverage-collapse-reference-resets` (`arXiv:2611.14467`). REINFORCE/PPO/GRPO can drop mass on optimal responses; APMD resets the KL reference. Complements `paper:rlvr-no-free-lunch`. Does not retarget CISPO. APMD is not a library method.
- **Optional adaptive entropy-sparing length control**: `method:aes` (`arXiv:2611.11901`). R1-1.5B mean acc $64.9\to 68.7$ ($+3.8$), len $6467\to 3048$ ($-52.9\%$); R1-7B $74.1\to 75.2$, $4712\to 2510$. GitHub MobiusDai/AES 404. Sibling of LoCo / When2Think / LSD. Does not replace CISPO.
- **Optional continue-vs-conclude length control**: `method:loco` (`arXiv:2611.04814`). Math length −41.7% to −45.4%; code −23.4% to −36.3%. Code MuyaoYuan/LoCo. Sibling of When2Think / LSD. Does not replace CISPO.
- **Optional recoverable RLVR restage**: `method:resi-math` (`arXiv:2611.04787`). Qwen3-VL-8B MATH500+WE-MATH 78.71→80.16 after 3 one-shot stages. Code CNU-Bot-Group/ReSI-Math. Does not replace CISPO.
- **Optional factored RLVR scheduler**: `method:fade` (`arXiv:2611.03625`). Ability vs item-difficulty filter. Distinct from ThinkPrior / NGU / AdaRoll-GRPO. No public code. Does not replace CISPO.
- **Optional group-dependent GRPO**: `method:team-grpo` (`arXiv:2611.02404`). α=+1; GlobalOpinionQA error 0.20→0.08 vs GRPO collapse. Mention on `task:passk-reasoning-coverage`. No public code. Does not replace CISPO.
- **Gotcha (RLVR sharpens paths, not probes)**: `paper:rlvr-sharpens` (`arXiv:2611.02574`). OLMo-2-1B GSM8K pass@1 58.0→61.3 but coverage 94.5→96.9. Does not retarget CISPO.
- **Gotcha (not all reasoning generalizes)**: `paper:not-all-reasoning-generalizes` (`arXiv:2611.03627`). ID derivation collapses to brute-force under OOD. Does not retarget CISPO.
- **Primary Method (Pass@1 labeled RLVR)**: **CISPO** (`method:cispo`, MiniMax-M1 2506.13585 + ScaleRL 2510.13786). Unchanged.
- **Systems Reference**: DAPO stays as systems paper reference. GRPO stays retired.
- **Related alternative (Pass@K / coverage / no-backward)**: `method:es-reasoning` (`arXiv:2608.27351`). Do not swap CISPO for ES or revive GRPO when the goal is Pass@1. Tree-rollout coverage sibling: `method:datpo` (`arXiv:2609.08650`) on `task:passk-reasoning-coverage`.
- **Optional token-filter plug-in**: `method:gmts` (`arXiv:2608.30632`) when using GRPO/DAPO/CISPO-family token truncation. Does not replace CISPO.
- **Optional example-reweight plug-in**: `method:diem` (`arXiv:2608.29252`) gradient-alignment batch reweight. Does not replace CISPO.
- **Optional first-mistake process credit**: `method:cliff` (`arXiv:2609.02817`). Active plug-in, not a PRM, not a CISPO replacement. VeriGate remains the gated-PRM default.
- **Optional sample-level recipe router**: `method:self-routing` (`arXiv:2609.01422`) GRPO / OPSD / REG / skip from rollout correctness+confidence. Does not replace CISPO or OPSA.
- **Optional adaptive IS clip**: `method:gapo` (`arXiv:2609.00444`, EMNLP 2026 Main) widens the GRPO/GSPO clip on scarce-correct hard-problem rollouts. Active plug-in. Does not replace CISPO.
- **Optional cold-start prompt prior**: `method:thinkprior` (`arXiv:2609.09075`) zero-rollout Beta difficulty prior. Cuts silent-group waste; no detected final-accuracy gain. Does not replace CISPO or GAPO.
- **Optional circuit data-selection signal**: `method:circuitlens` (`arXiv:2609.07183`, EMNLP 2026 Findings). Low-engagement decile can win on 7B medium math; regime-dependent.
- **Negative-result data-policy platform**: `method:dataflex-rl` (`arXiv:2609.06107`) — RLVR data policies do not beat uniform GRPO at 95% CI in that study.
- **Related RLVR+self-OPD loop**: `method:rise` (`arXiv:2609.05295`) builds a synthetic teacher from the model's own RLVR trajectory. Does not replace CISPO, OPD, or OPSA.
- **Optional verifier-grounded self-improvement**: `method:flowbalance` (`arXiv:2609.03241`) privileged same-model trajectory balance, sign-gated by group advantage. Does not replace CISPO, OPSA, OPD, VISTA, RISE, or CANOPY.
- **Optional verified-evidence regularizer**: `method:verpo` (`arXiv:2609.06100`) on `task:privileged-teacher-opsd`. Evidence as a proposal, not CISPO.
- **Gotcha**: group-relative magnitude can reward lucky guesses on bounded-answer / search-agent settings (`paper:spurious-advantage-grpo`). Do not promote SignBalance over CISPO.
- **Gotcha (verifier ICC)**: within-group verifier errors are correlated (ρ≈0.53, Kish n_eff≈1.70 at k=8; `method:rlvr-group-correlation`, arXiv:2609.06386). Not an optimizer.
- **Optional OPD teacher-reliability gate**: `method:tgopd` (`arXiv:2609.02998`) on `task:student-distillation`. Prompt-level probes then dense OPD or GRPO. Does not replace CISPO or OPD.
- **Optional sparse OPD token mask**: `method:sparse-opd-supervision` (`arXiv:2609.04565`). Does not replace CISPO or OPD.
- **Optional OPD-then-RL stack**: `method:opd-then-rlvr` (`arXiv:2609.04108`) when both OPD and RLVR will run; sequence them, do not fuse in one step. Stage-2 Pass@1 algorithm stays CISPO. Does not replace CISPO or OPD.
- **No labels / no teacher**: `method:opsa` on `task:teacher-free-on-policy-self-adaptation`. Does not replace CISPO when labels exist.
- **Olympiad NL proofs / IMO TTC (not this Pass@1 task)**: `method:nemotron-imo-gold` on `task:olympiad-math-posttrain`. Does not replace CISPO.
- **Optional partial-trace SFT shaping**: `method:partial-reasoning-traces` (`arXiv:2609.07103`). Does not replace CISPO or OLMo-3.
- **Optional sparse local off-policy intervention**: `method:mintrl` (`arXiv:2609.12419`). Judge patches short suffixes inside otherwise on-policy RLVR. Active plug-in. Does not replace CISPO / SAPO / SAO. Long-horizon agentic eval is future work in that paper.
- **Optional conformal adaptive group size**: `method:c-grpo` (`arXiv:2611.05591`, NeurIPS 2026). APS / first-success conformal stop; 49–70% fewer training rollouts vs G=32 at matched pass@1; Llama-3.1-8B GSM8K up to 82% savings. Code AryaFayyazi/CGRPO, `pip install trl-cgrpo`. Sibling of NGU / ThinkPrior / AdaRoll-GRPO. Distinct from THUDM/CaRR citation-aware C-GRPO. Does not replace CISPO.
- **Optional async adaptive sampler**: `method:ngu` (`arXiv:2609.13443`) keeps sampling a prompt until ≥1 correct (Matthew Effect / signal-efficiency fix). Does not replace CISPO / SAPO / GRPO loss. Distinct from ThinkPrior (cold-start prompt rank), DIEM/GMTS (example/token reweight), and DataFlex-RL (data-policy accuracy null).
- **Optional hybrid Think/NoThink length control**: `method:when2think` (`arXiv:2609.19671`) IDAC from offline reference accuracy/token stats. AIME24 Pass@3 +10.0% with tokens −27.9%. Does not replace CISPO.
- **Optional critic-free PMD candidate (not this Pass@1 default)**: `method:bpo` (`arXiv:2609.15987`) Bellman telescoping of Policy Mirror Descent; complementary-token mismatch weight instead of an IS ratio. Peak AIME24–26 Avg@32 50.5% vs CISPO 47.4% on Qwen3-30B-A3B-Base + DAPO-Math-17k. No public code. Does not replace CISPO.
- **Optional Actor-then-Critic IS (not this Pass@1 default)**: `method:pact` (`arXiv:2609.26355`) on `task:token-level-critic-rl`. Unique token credit then Actor-then-Critic with critic IS. Does not replace CISPO.
- **Optional entropy-guided exploration credit**: `method:eapo` (`arXiv:2609.33781`) asymmetric entropy×sign advantage redistribution; no auxiliary model. Code: wgcyeo/EAPO. Does not replace CISPO or Cliff.
- **Optional multi-model all-fail salvage**: `method:graft` (`arXiv:2609.37868`) replaces all-fail GRPO groups with mixed peer groups (source advantages + compatibility / token IS clip). Distinct from VeriGate. No public GitHub. Does not replace CISPO.
- **Optional length-scaling tax mix**: `method:lsd` (`arXiv:2609.38854`) routes solved prompt groups to EMA on-policy distillation and keeps RLVR on unsolved groups. LST 19.0%→−3.7% single-turn, 31.4%→13.7% agentic. No public GitHub. Does not replace CISPO or Miles.
- **Optional hindsight-divergence prefix reuse**: `method:hdl` (`arXiv:2609.36864`) branches GRPO groups at hindsight logp-change positions. Up to 2.5× fewer tokens / 1.8× faster rollouts vs GRPO; agent gains including ScienceWorld. Slime-based, no dedicated repo. Does not replace CISPO or GRAFT.
- **Not this task (multi-reward aggregation)**: `task:multi-reward-rlvr` / `method:corrgrpo` (`arXiv:2609.36820`) Pearson-normalizes summed GRPO covariances; `method:dara` (`arXiv:2610.00574`) inverse-sqrt density on GDPO-style advantages. Dual-active on that task. Not a CISPO replacement.
- **Optional cancellation-aware off-policy mask**: `method:carm` (`arXiv:2610.02039`) averages absolute token log-ratios before the sequence threshold. No public code. Does not replace CISPO, CIS-RL, or Miles.
- **Optional Sampling SFT (not this Pass@1 default)**: `method:sampling-sft` (`arXiv:2610.02140`) MCMC-projects off-policy expert traces toward the base model then runs ordinary SFT. Qwen2.5-3B MATH(3,4,5) 0.495 vs GRPO 0.457 vs vanilla SFT 0.243; MATH500 0.582 vs GRPO 0.313. Vanilla SFT still loses to GRPO. Sampling SFT then GRPO is best (0.545 / 0.652). Chemistry beats OPSD; medical is roughly tied and forgets less. Mention on `task:privileged-teacher-opsd`. Does not replace CISPO or VISTA.
- **Optional strategy-collapse regularizer (not this Pass@1 default)**: `method:mesh-learning` (`arXiv:2610.02835`) Coach Prompting + strategy-balancing heads. Qwen3-4B m=4 AIME26 56.7 vs GRPO 43.3. Code Ayanami-0123/Open-Mesh-Learning. Does not replace CISPO.
- **Optional rationale-guided scaffolding (not this Pass@1 default)**: `method:rgpo` (`arXiv:2610.07342`, NeurIPS 2026) adaptive GT rationale scaffolding. Theory sibling `paper:ga-grpo` (`arXiv:2610.06861`). Code VietHoang1512/rgpo. Beside MInTRL. Does not replace CISPO.
- **Optional on-policy-direction SFT (not this Pass@1 default)**: `method:opsft` (`arXiv:2609.36659`) on `task:instruct-sft-alignment`. Qwen3-4B DeepMath mean 40.11 vs GRPO 38.96 vs SFT 34.22. Does not replace CISPO.
- **Gotcha (stale-data RL harness)**: `paper:probe-the-harness` (`arXiv:2610.02911`) on CIS-RL / CARM / SAO. TIS vs SAN ranking reversals in verl. SAN is not a library method.
- **Not this task (MoE train–infer mismatch)**: `method:cis-rl` (`arXiv:2609.32444`) on `task:math-code-rl-moe`. Truncates log-odds displacement, not the CISPO Pass@1 default.
- **Not this task (structural tool/summary credit)**: `method:slca-grpo` on `task:tool-agent-segment-credit`. Does not replace CISPO.
- **Not this task (multi-stage agent continual learning)**: `method:aclarena` on `task:agent-continual-learning`. Sequential stage stacking, not a Pass@1 loss.
- **L2 in-language reasoning SFT (not this Pass@1 task)**: `method:tiny-aya-l2-thinker` on `task:multilingual-l2-reasoning-sft`.
- **Multimodal VL prompt scaffolding (not this Pass@1 task)**: `method:eps-prompt-scaffolding` on `task:mllm-rl-prompt-curriculum`. Online EPS from on-policy rewards plus teacher rewrites. DataFlex-RL remains the static-policy null under text GRPO; EPS is the online adaptive scaffolding path. Does not replace CISPO.
- **Optional easy-positive rollout drop**: `method:grpodropout` (`arXiv:2610.11854`) drops high-probability positive-advantage traces inside a GRPO-family group. Code hexuandeng/GRPODropout. Does not replace CISPO or EAPO.
- **Optional explorer/distill split**: `method:expdis` (`arXiv:2610.10536`) novelty-rewards explorer copies then distills into a student without novelty. Beats DAPO at matched wall-clock. Code SaifPunjwani/Exploration-Distillation. Does not replace CISPO or ExPPO.
- **Optional semifactual token credit**: `method:scapo` (`arXiv:2609.40360`) rescales GRPO token credit by prompt-stability. Qwen3-4B/1.7B AIME +5.63/+4.17 vs GRPO. Code DtYXs/SCAPO. HF Daily 2026-10-08. Does not replace CISPO or Cliff.
- **Optional off-policy sequence kernel**: `method:respo` (`arXiv:2609.35433`) two-branch alpha-divergence instead of IS clip. Code yhangchen/ReSPO-code. HF Daily 2026-10-09. Does not replace CISPO or CARM.
- **Optional silent-group hindsight distill**: `method:srd` (`arXiv:2610.08077`) hindsight-to-foresight when group advantages vanish. Up to +24.2pp; 2B all-fail 0.0% vs 60.6%. Code SalesforceAIResearch/SRD. HF Daily 2026-10-08. Does not replace CISPO, VeriGate, or VISTA.
- **Optional trajectory-state-distribution correction (not this Pass@1 default)**: `method:tapo` (`arXiv:2610.13020`) geometric-mean state-shift reweight plus remaining-length clip. Up to +48% math / +12% coding vs GRPO, not CISPO. No public code. Does not replace CISPO or ReSPO.
- **Optional f-divergence PPO geometry (not this Pass@1 default)**: `method:gppo` (`arXiv:2610.13015`) recovers PPO/DAPO/DPPO/RIPO as cells. Up to +50% math / +14% coding vs GRPO. Sibling of TAPO. No public code. Does not replace CISPO.
- **Optional unified demo+rollout regression (not this Pass@1 default)**: `method:cbpo` (`arXiv:2610.12830`) one reward-vs-reference regression across gold, negatives, live, and replay. Qwen3-1.7B +2.33 avg@32 / +4.44 pass@32 vs SFT then DAPO. No public code. Does not replace CISPO or CARM.
- **Optional recursive zero-advantage synthesis (not this Pass@1 default)**: `method:magicbeanstalk` (`arXiv:2610.12659`) grows calibrated children from always-fail seeds. gpt-oss-120b 61.2→69.8; DeepSeek v4Flash 72.4→77.9. Mention on `task:all-zero-verifier-groups`. No public code. Does not replace CISPO, VeriGate, or SRD.
- **Related rollout-speed plug-in (not this Pass@1 default)**: `method:s3r` (`arXiv:2610.13202`) on `task:frontier-rl-posttrain-stack`. Sparse-draft / dense-verify; 1.39×–1.35×. Does not replace CISPO.
- **Related generative-PRM recipe (not this Pass@1 default)**: `method:tips` (`arXiv:2609.36641`) on `task:all-zero-verifier-groups`. ProcessBench F1 85.2. Code RUCBM/TIPS. Does not replace CISPO or VeriGate.

- **Optional variance-driven prefix resampling (not this Pass@1 default)**: `method:vsr` (`arXiv:2610.15888`). Qwen2.5-7B 37.6 vs GRPO 36.1; GiGPO+VSR BabyAI 47.6 vs 30.4. Distinct from NGU / ThinkPrior. No public code. Does not replace CISPO.
- **Related target-ESS IS temper (not this Pass@1 default)**: `method:tetpo` (`arXiv:2610.14440`) on `task:agentic-async-rl`. Does not replace CISPO or SAO.
- **Gotcha (two clocks)**: `paper:two-clocks-rlvr` (`arXiv:2610.18853`). Sqrt-LR preserves drift per sample but not progress; LR-dependent critical rollout batch. Repo WinstonLiyt/two-clocks-rlvr 404. Does not retarget CISPO.
- **Gotcha (thinking leakage)**: `paper:thinking-leakage` (`arXiv:2610.14270`) on `task:reasoning-rl-alignment`. NO-THINK GRPO on Qwen3 largely reactivates THINK-mode. Does not retarget CISPO.
- **Optional G=1 hindsight JSD credit (not this Pass@1 default)**: `method:hp-rlvr` (`arXiv:2610.20497`). Qwen3-8B 1.21×/1.46×/2.30× vs G=8 GRPO; math 65.73 vs 63.07. Distinct from HDL. No public code. Does not replace CISPO.
- **Optional RLVR momentum-coefficient rule (not this Pass@1 default)**: `method:rlvr-momentum` (`arXiv:2610.20413`). Scale β with η; Qwen2.5-32B AdamW +~2pp. Distinct from adam-beta-cubic. No public code. Does not replace CISPO.
- **Optional short-window concurrent RLVR**: `method:ccr` (`arXiv:2610.22887`). Three problems in one capped completion; 8k vs GRPO 32k saves ~80% tokens/step on 4B/8B. Does not replace CISPO.

- **Optional embedding-space exploration**: `method:eden` (`arXiv:2610.16105`). Pass@256 avg +6.67 vs GRPO; 7B AIME25 +13.33. No public code. Does not replace CISPO.
- **Gotcha (score centering under regularized IS)**: `paper:score-centering-pg` (`arXiv:2610.22263`). Token-level IS plus group-mean baseline is biased without score centering when the ratio is clipped/masked. Does not retarget CISPO.
- **Optional RLVR diversity replay**: `method:tar-rlvr` (`arXiv:2610.24236`). Adaptive replay of undersampled correct modes. Code wenzhilics/tar. Does not replace CISPO or ExpDis.
- **Optional sparse-probe GRPO credit**: `method:probe-po` (`arXiv:2610.24515`). 16/18 wins; 76% less time vs VinePPO. Does not replace CISPO or BPCO.
- **Gotcha (what RL brings)**: `paper:what-rl-brings` (`arXiv:2610.24663`). ~4% greedy-token disagreements recover 90.5% of GRPO pass@1. Code CyrusZhang04/WhatRLBrings. Does not retarget CISPO.
- **Gotcha (what outcome RL buys)**: `paper:outcome-rl-buys` (`arXiv:2610.34894`). Finishing is 82% of the pass@1 change at 4k/8k; reach ≤2.1 pp. Code shanyang-me/outcome-rl-buys. Complements paper:what-rl-brings. Does not retarget CISPO.
- **Gotcha (GRPO vs RFT)**: `paper:grpo-vs-rft` (`arXiv:2610.25812`). GRPO beats 27-run-tuned RFT on a procedural counting task. Does not retarget CISPO.
- **Gotcha (off-policy PG anatomy)**: `paper:off-policy-pg-anatomy` (`arXiv:2610.25725`). Consistency needs trajectory IS or KL plus a baseline equal to the optimal soft value. Use with `paper:score-centering-pg`. Does not retarget CISPO.

- **Optional sequence-confidence advantage reshape**: `method:scarl` (`arXiv:2610.40407`). Never re-signs; code kezhh163/scarl. Does not replace CISPO.
- **Optional hierarchical hint RLVR**: `method:h2r` (`arXiv:2610.39934`). HiMath sub-question rewards. No public code. Does not replace CISPO.
- **Gotcha (no free lunch in RLVR)**: `paper:rlvr-no-free-lunch` (`arXiv:2610.39295`). Every pass@1 gain has a pass@k price. Code yliusci/no-free-lunch-rlvr. Does not retarget CISPO.
