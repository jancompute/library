---
id: task:llm-pretraining-optimization
type: task
title: "Large Language Model Pretraining Optimization"
domain: "pretraining"
summary: "Optimization of transformer and non-transformer language model weights from scratch using first- and second-order momentum and orthogonalized matrix updates."
current_sota:
  - method: method:muon2
    as_of: "2026-08-26"
    benchmark: "Moonlight 7B Pretraining / FineWeb"
    metric: "token efficiency"
    value: "~2x token efficiency vs AdamW"
    notes: "Muon2 (2604.09967) + KL-SOAP (2607.20548) if memory allows."
redirects:
  - when: "local ortho + on-demand global (Muon-LoGo; not Muon2 / not Polar Switch / not EnergyCal)"
    to: "method:muon-logo"
  - when: "when and why Muon wins vs SGD / operator-nuclear norms / spectral noise concentration"
    to: "paper:muon-wins"
  - when: "embedding table exempt from weight decay / table-gain mismatches"
    to: "paper:selective-weight-decay"
  - when: "grouped Hyper-Connection residual read/write (GHC; not cmHC / not SimpleHC / not TPHC)"
    to: "method:ghc"
  - when: "principal-random subspace Muon with linear rank reallocation (DRAM; not Muon2 / not SCALE subspace)"
    to: "method:dram"
  - when: "contract mHC permutation bases toward the Birkhoff barycenter (cmHC; not SimpleHC / not mHC default)"
    to: "method:cmhc"
  - when: "shared n-gram tables with layer-wise rescale (Chorus; not Muon2 / not the 7B optimizer)"
    to: "method:chorus"
  - when: "Canon layers / local token mixing (not Muon2 / not the 7B optimizer)"
    to: "method:canon-layers"
  - when: "TP-grouped Hyper-Connections vs mHC (TPHC; not SimpleHC / not mHC default)"
    to: "method:tphc"
  - when: "pretraining optimizer gains do not transfer to short-horizon KL distill"
    to: "paper:optimizer-kl-distill"
  - when: "residual looped pretrain / Loopback Transformer (not Muon2 / not ELR default)"
    to: "method:loopback-transformer"
  - when: "temporary Muon weight decay looks worse at removal (evaluate at the intended budget)"
    to: "paper:muon-temporary-wd"
  - when: "Factored One-sided Adam-Moment SOAP (FOAM; not Muon2 / not KL-SOAP default)"
    to: "method:foam"
  - when: "Hyper-Connection simplification without residual mixing (SimpleHC; not mHC default)"
    to: "method:simplehc"
  - when: "stochastic rounding on FP32→BF16 RLVR shadow (BF16+SR; not the 7B optimizer)"
    to: "method:bf16-sr"
  - when: "domain inductive biases still matter in foundation pretraining"
    to: "paper:domain-inductive-biases"
  - when: "Muon scaled-WD gain is mostly a tuning gap"
    to: "paper:muon-sw-tuning-gap"
  - when: "pretrain data scale reverses Muon vs AdamW after fine-tune"
    to: "paper:muon-adamw-ft-gap"
  - when: "hinted downstream accuracy scaling laws"
    to: "paper:hinted-scaling-laws"
  - when: "EMA teacher-student displacement replaces Muon momentum (Muon-RT)"
    to: "method:muon-rt"
  - when: "affine 1/sqrt(t) effective-LR schedule under weight-normalized training (AIR)"
    to: "method:air-elr"
  - when: "Muon raises first MoE layer routing-bias span"
    to: "paper:muon-first-moe-layer"
  - when: "leverage of a weight update across pretrain / SFT / RL / DPO; bf16 freeze without fp32 master"
    to: "paper:weight-update-leverage"
  - when: "AdamW moment-history retain-v reconstruct-m (not Muon2 default)"
    to: "paper:adamw-moment-histories"
  - when: "LM-head quantization time-bomb loss spikes; SGD-momentum on the head"
    to: "paper:quantization-loss-spikes"
  - when: "Gram-Schmidt radial projection for Muon without fixing weight norm (MuonGS)"
    to: "method:muongs"
  - when: "Muon MoE routed-expert loss-spike attenuation (EnergyCal)"
    to: "method:energycal"
  - when: "sharpness-aware Muon / momentum-guided SAM perturbation (MuSAM / MoMuSAM)"
    to: "method:musam"
  - when: "Edge of Stability / Edge of Convexity in LLM pretrain (quadratic LR pitfalls)"
    to: "paper:edge-of-stability-llm"
  - when: "tensor-aware mix-then-polarize optimizer (TUON; not T-MUON)"
    to: "method:tuon"
  - when: "last-iterate finite Newton-Schulz Muon stationarity"
    to: "paper:muon-last-iterate-ns"
  - when: "Muon polar update on quadratics / Newton-Schulz pitfalls"
    to: "paper:muon-quadratic-polar"
  - when: "Muon preconditioning vs isotropic gradient noise"
    to: "paper:muon-structured-noise"
  - when: "why Muon orthogonalization fits the neural Hessian (gradient self outer-product at init)"
    to: "paper:muon-hessian-ortho"
  - when: "joint data-mix and LR schedules for pretrain then mid-training"
    to: "paper:data-lr-schedules"
  - when: "long-context continual pretrain token-budget scaling (don't stop LCCP too early)"
    to: "paper:lccp-scaling"
  - when: "hybrid momentum methods (HyMUON linear-plus-EMA then Newton-Schulz)"
    to: "method:hymuon"
  - when: "Muon constant step sizes on strongly convex quadratics (gain/length regimes)"
    to: "paper:muon-constant-step"
  - when: "fast Muon polar-factor polynomial circuits (Polar Switch)"
    to: "method:polar-switch"
  - when: "t-SVD tensorized Muon for pretraining (T-MUON)"
    to: "method:t-muon"
  - when: "Muon spectral budget for structured MLP prune (BMuon)"
    to: "method:bmuon"
  - when: "optimizer-stage mismatch cost when switching AdamW and Muon"
    to: "paper:optimizer-switch-cost"
  - when: "mask-aware distributed attention kernel (FlashMask-3)"
    to: "method:flashmask-3"
  - when: "4-bit AdamW optimizer-state quantization in preconditioner space (ZIP-SR)"
    to: "method:zip-sr"
  - when: "4-bit EMA optimizer-state dithering (BReD; not Muon2 / not ZIP-SR)"
    to: "method:bred"
  - when: "thresholded Muon orthogonalization of small vs large singular values"
    to: "method:spectrally-targeted-muon"
  - when: "pilot-run cubic rule for Adam's shared beta (β1=β2=β)"
    to: "method:adam-beta-cubic"
  - when: "two-band Marchenko-Pastur spectral reweighting for Muon (BulkBoost)"
    to: "method:bulkboost"
  - when: "unique-token epoch / repetition geometry under a finite pretrain corpus"
    to: "task:data-constrained-pretrain"
  - when: "NorMuon adaptivity is orthogonalization geometry; decoupled geometry-aligned scaling (DGA-Muon)"
    to: "method:dga-muon"
  - when: "Nyström-sketched SOAP preconditioners / linear optimizer memory (Clean / Q-Clean)"
    to: "method:clean"
  - when: "per-expert Muon step-size multipliers from update–gradient alignment (ExpertMuon-Compass)"
    to: "method:expertmuon-compass"
  - when: "temporary strong soft-orthogonality early in Muon-family pretrain, then remove (ORCA)"
    to: "method:orca"
  - when: "lossless multi-token / diffusion-augmented AR serving rather than the pretrain optimizer"
    to: "task:diffusion-augmented-ar"
  - when: "latent-space / next-concept LM architecture rather than the optimizer"
    to: "task:latent-space-lm-pretrain"
  - when: "full-param FT optimizer-state memory (ternary column-wise one-sparse)"
    to: "method:taco"
  - when: "fully synthetic single-stage LLM pretraining from Wikipedia/Wikibooks seeds"
    to: "task:synthetic-single-stage-pretrain"
  - when: "zero-natural-data self-play pretraining (UTM programs, no natural text)"
    to: "task:zero-natural-data-self-play-pretrain"
  - when: "Muon-style norm-aware update for embedding tables (1->2) and LM head (2->inf) instead of AdamW"
    to: "method:muonio"
  - when: "multi-stream attention residuals vs vanilla / mHC / AttnRes (MSAR)"
    to: "method:msar"
  - when: "hierarchical cross-layer KV reconstruction as pretrain regularizer (DepthGraft; not Muon2 / not V4.1-Flash serving)"
    to: "method:depthgraft"
  - when: "weight decay causally controls massive-activation magnitude / attention sinks"
    to: "paper:massive-activation-lifecycle"
  - when: "randomized momentum transport rates for Muon / sign updates (theory)"
    to: "paper:randomized-momentum-transport"
  - when: "structure-aware Muon on Monarch-factored weights (not dense Muon2)"
    to: "method:monarch-muon"
  - when: "nested width-elastic supernet at ~widest-subnet cost with μP-style HP transfer"
    to: "method:shell-elastic"
  - when: "history-adaptive spectral clipping of AdamW gradients (CAST-SSC; not CAST OPD)"
    to: "method:cast-ssc"
  - when: "finite Newton-Schulz plus epsilon loses Muon spectral max-margin"
    to: "paper:muon-ns-bias"
methods:
  - method:muon-logo
  - method:ghc
  - method:dram
  - method:cmhc
  - method:chorus
  - method:canon-layers
  - method:tphc
  - method:loopback-transformer
  - method:foam
  - method:simplehc
  - method:depthgraft
  - method:bf16-sr
  - method:muon-rt
  - method:air-elr
  - method:muongs
  - method:energycal
  - method:musam
  - method:tuon
  - method:hymuon
  - method:polar-switch
  - method:t-muon
  - method:bmuon
  - method:flashmask-3
  - method:cast-ssc
  - method:monarch-muon
  - method:shell-elastic
  - method:msar
  - method:zip-sr
  - method:bred
  - method:spectrally-targeted-muon
  - method:dga-muon
  - method:clean
  - method:expertmuon-compass
  - method:orca
  - method:muon2
  - method:soap-muon-scale
  - method:muon-scalable
  - method:muon
  - method:mona
  - method:htmuon
  - method:variance-adaptive-muon
  - method:sf-normuon
  - method:newton-muon
  - method:attnres
  - method:mhc
  - method:adamw-optimizer
  - method:puro-2b
  - method:layer-dropout
  - method:optimizer-memory-schedules
  - method:adana
  - method:musec
  - method:taco
  - method:synth
  - method:self-play-pretraining
  - method:muonio
  - method:adam-beta-cubic
  - method:bulkboost
last_reviewed: '2026-12-09'
tags:
  - pretraining
  - optimizer
  - language-models
---

# Large Language Model Pretraining Optimization

## Problem Definition
Pretraining modern neural network models involves minimizing cross-entropy loss over hundreds of billions or trillions of tokens with maximal parameter update efficiency.

## SOTA Landscape (as of 2026-09-08)

- **Optional on-demand full Muon ortho (not this optimizer default)**: `method:muon-logo` (`arXiv:2611.39929`, EACL 2027 Findings). Blockwise vs full orthogonalization from shard spectral-norm CV. 0.4B MoE val loss within 0.5% of Full Muon; 65.0% less full-ortho comm. Code shenjiarun/Megatron-LM/tree/adaptivemuon. Mention on `task:pretrain-moe-frontier`. Distinct from Polar Switch / EnergyCal. Does not replace Muon2.
- **Gotcha (when and why Muon wins vs SGD)**: `paper:muon-wins` (`arXiv:2611.41906`). Operator-norm smoothness / nuclear-norm stationarity: Muon \(\Theta(m)\)–\(\Theta(m^2)\) vs SGD when noise is spectrally concentrated; CNN isotropic gap vanishes. Complements `paper:muon-structured-noise`. Does not retarget Muon2.
- **Gotcha (selective embedding weight decay)**: `paper:selective-weight-decay` (`arXiv:2611.40743`). Table-exempt WD plus decayed gains: relative-step and raw-row mismatches. Decaying the table costs 0.04–0.06 nats on small nets. Complements `paper:massive-activation-lifecycle`. Does not retarget Muon2 or OLMo-3.
- **Optional grouped Hyper-Connections (not this optimizer default)**: `method:ghc` (`arXiv:2611.31350`). Grouped residual read/write. 430M dense val loss 2.0161 vs IHC 2.0351 / Pre-Norm 2.0713; +35% train efficiency vs Pre-Norm. 13BA0.6B MoE 1.6775 / 43.96 vs IHC 1.6901 / 42.59. No public code. Mention on `task:pretrain-moe-frontier`. Distinct from mHC / SimpleHC / TPHC / cmHC. Does not replace Muon2 or DeepSeek-V4.
- **Related principal-random subspace Muon (not this optimizer default)**: `method:dram` (`arXiv:2611.28595`) on `task:full-param-memory-efficient-pretrain`. Rank reallocation \((k-1,1)\to(0,k)\). 17.9–20.7% peak mem vs Full-Muon. No public code. Does not replace Muon2 or SCALE.
- **Optional contracted Hyper-Connections (not this optimizer default)**: `method:cmhc` (`arXiv:2611.27193`). \(\tilde{P}=\lambda P+(1-\lambda)11^{\top}/n\), \(\lambda=0.97\), \(K=2\). OpenWebText vs mHC-lite −0.0073/−0.0024/−0.0045 S/M/L. 6B-MoE −0.002 vs mHC at 71.5k. Code Newiz430/cmHC. Mention on `task:pretrain-moe-frontier`. Does not replace Muon2, mHC, SimpleHC, or TPHC.
- **Related shared n-gram tables (not this optimizer default)**: `method:chorus` (`arXiv:2611.23386`) on `task:pretrain-dense-7b`. 1.2B tables 0.9229 BPB beat 9.6B Engram/FactorEngram. Ember −99.2% table-optimizer mem. Code dualverse-ai/chorous. Does not replace Muon2.
- **Related Canon layers (not this optimizer default)**: `method:canon-layers` (`arXiv:2611.24963`) on `task:pretrain-dense-7b`. Local token mixing; 8B ~30% token save. Code facebookresearch/PhysicsLM4. Does not replace Muon2.
- **Optional TP-grouped Hyper-Connections (not this optimizer default)**: `method:tphc` (`arXiv:2611.23026`). Groups residual streams for tensor-parallel updates. 1.1B / 100B SlimPajama TPHC4 2.0838 / 48.9 vs mHC4 2.0985 / 48.6; TPHC8 2.0706 / 49.3 vs mHC8 2.0924 / 48.8 and vs mHC16 2.0885 / 49.0; 8B TP-sharded TPHC4 +9% train time vs mHC4. Code wuyou2002/TPHC. Mention on `task:pretrain-moe-frontier`. Does not replace mHC, SimpleHC, or DeepSeek-V4.
- **Gotcha (pretrain optimizer on KL distill)**: `paper:optimizer-kl-distill` (`arXiv:2611.19419`). AdamW generally lowest val KL on short-horizon forward-KL distill; SOAP/Shampoo/Muon do not transfer. Complements `paper:muon-adamw-ft-gap`. Mention on `task:student-distillation`. Does not retarget Muon2.
- **Optional residual looped pretrain (not this optimizer default)**: `method:loopback-transformer` (`arXiv:2611.07226`). Stores residual updates and reads them with geometric decay plus attention. ClimbMix 191M 2.6187 vs Standard 2.6234; 374M 2.4008 vs 2.4395; 778M 2.2404 vs 2.2644; 3B WikiText 16.74 vs 17.28. Code yancyou/Loopback. Mention on `task:elastic-depth-looped-lm`. Does not replace Muon2 or ELR.
- **Gotcha (temporary Muon WD)**: `paper:muon-temporary-wd` (`arXiv:2611.17876`). λ=0.15 for the first 44% of 1.4B FineWeb-100B looks 0.26 nats worse at removal, overtakes at 73%, finishes 0.0275–0.028 nats better. Late window from 60% hurts. Complements `paper:muon-sw-tuning-gap`. Does not retarget Muon2.
- **Optional input-only SOAP (not this optimizer default)**: `method:foam` (`arXiv:2611.16905`). Matches Muon/SOAP val loss 124M–760M at ~50% SOAP optimizer state; $t_A$ within 7% of AdamW; 51% of SOAP wall-clock to SOAP quality; peak mem +7.4% vs AdamW (SOAP +12.9%). GitHub naver-ai/foam README-only. Distinct from Clean. Mention on `task:full-param-memory-efficient-pretrain`. Does not replace Muon2 or KL-SOAP.
- **Optional Hyper-Connection simplification (not this optimizer default)**: `method:simplehc` (`arXiv:2611.05984`). Matches mHC 15B/30B MoE (loss 1.561, avg 63.1 vs mHC 62.9); extra train time 2.4% vs vanilla at C=6144 (mHC ~7.0%); backward storage −31%. GitHub aHapBean/SimpleHC announced. Mention on `task:pretrain-moe-frontier`. Does not replace mHC or DeepSeek-V4.
- **Optional hierarchical KV reconstruction (not this optimizer default)**: `method:depthgraft` (`arXiv:2611.03142`). Deep KV reconstructed from stride-aligned shallow–middle pairs. 16B MoE MMLU-Pro $+7.0\%$ / CMMLU $+6.6\%$ / C3 $+6.4\%$; KV $\sim -1/3$. Sibling of MSAR. Code jianke0604/DepthGraft. Mentions on `task:pretrain-dense-7b` / `task:input-heavy-agentic-moe-serving`. Does not replace Muon2, MSAR, or V4.1-Flash.
- **Related BF16 stochastic rounding (not this 7B optimizer)**: `method:bf16-sr` (`arXiv:2611.13545`) on `task:fp4-rl-train-rollout-alignment`. Pretrain BF16 already matches FP32; the gap is RLVR at low LR. Distinct from `paper:weight-update-leverage`. Does not replace Muon2.
- **Gotcha (domain inductive biases)**: `paper:domain-inductive-biases` (`arXiv:2611.03756`, NeurIPS 2026 position). Domain biases are not obsolete at foundation scale. Does not retarget Muon2.
- **Gotcha (Muon-SW tuning gap)**: `paper:muon-sw-tuning-gap` (`arXiv:2611.02529`). ~90% of Muon-SW gain is a shared-HP gap (0.035→0.0026 BPB). Code ethxin0011/weight_decay_ladder. Does not retarget Muon2.
- **Gotcha (Muon-AdamW FT reversal)**: `paper:muon-adamw-ft-gap` (`arXiv:2611.03633`). At large pretrain data, AdamW beats Muon after FT. Does not retarget Muon2.
- **Optional hinted scaling laws**: `paper:hinted-scaling-laws` (`arXiv:2611.02270`). Median GSM8K/AIME/HLE error 21pp→4.3. Does not retarget Muon2.
- **Default Optimizer**: **Muon2** (`method:muon2`, 2604.09967). Unchanged.
- **Large-Batch / High-Memory**: **KL-SOAP** (`method:soap-muon-scale`, 2607.20548).
- **Consumer ~2B MuonH wrapper**: Documented on `method:muon2`; used by `method:puro-2b`. Does not change this 7B default.
- **Optional layer sparsity**: `method:layer-dropout` (`arXiv:2609.05275`, ICML 2026) reintroduces structured layer dropout with $r_{\mathrm{train}}=1/\rho$. Same-FLOPs lower loss; same-steps up to ~25% FLOP save. Does not replace Muon2.
- **OT-horizon HP guidance**: `method:optimizer-memory-schedules` (`arXiv:2609.04577`) — preferred LR schedule can reverse across overtraining; WD $\sim\sqrt{\mathrm{OT}}$; longer OT favors longer fixed memory. ADANA (`method:adana`, 2602.05298) is a named baseline in that study, not a 7B default. Does not replace Muon2.
- **Optional Muon stability plug-in**: `method:musec` (`arXiv:2609.11655`) clips momentum singular values instead of flattening them. Does not replace Muon2 or MuonClip.
- **Not this task (full-param FT memory geometry)**: `method:taco` (`arXiv:2610.02199`) on `task:full-param-memory-efficient-pretrain`. Ternary column-wise one-sparse FT. Does not replace Muon2.
- **Optional Adam shared-β cubic rule (not this hidden-layer default)**: `method:adam-beta-cubic` (`arXiv:2610.08624`). 200-update pilot; 40.7% lower mean relative val gap vs β=0.95. Code AlbertoFdezHdez/Adam_beta_rule_cubic. Does not replace Muon2 or AdamW.
- **Optional two-band Muon spectral reweight**: `method:bulkboost` (`arXiv:2610.07497`). Fine-grained spectral maps unnecessary in the paper. Does not replace Muon2.
- **Optional I/O-layer Muon (not this hidden-layer default)**: `method:muonio` (`arXiv:2610.02705`). \(1\to 2\) embeddings / \(2\to\infty\) LM head instead of AdamW. C4 val PPL 60M/130M/1B 28.366/23.617/14.374 vs Muon Tuned 28.502/24.238/14.527. Does not replace Muon2.
- **Not this task (seed-grounded synthetic single-stage pretrain)**: `method:synth` (`arXiv:2609.37891`) on `task:synthetic-single-stage-pretrain`. AdamW NTP on SYNTH; not a Muon2 retarget.
- **Not this task (zero-natural-data UTM self-play)**: `method:self-play-pretraining` (`arXiv:2609.30063`) on `task:zero-natural-data-self-play-pretrain`. Experimental <25M.
- **Optional 4-bit AdamW-state quantization**: `method:zip-sr` (`arXiv:2610.12444`) stochastic rounding in preconditioner space. Up to 70% TorchAO gap cut vs 32-bit AdamW. No public code. Does not replace Muon2, SCALE, or TACO.
- **Optional 4-bit EMA optimizer-state dithering (not this 7B default)**: `method:bred` (`arXiv:2611.33951`) on `task:full-param-memory-efficient-pretrain`. PPL ≤0.5 pretrain / ≤0.2 FT. Code ZhanHeshen/BReD. Does not replace Muon2, SCALE, or ZIP-SR.
- **Optional thresholded Muon orthogonalization**: `method:spectrally-targeted-muon` (`arXiv:2610.10965`) small singular values carry the Muon gain. CIFAR-10 / NanoGPT speedruns, not a 7B bake-off. No public code. Does not replace Muon2, BulkBoost, or Musec.
- **Optional residual topology (not this optimizer default)**: `method:msar` (`arXiv:2610.13630`) Multi-Stream Attention Residuals. Beats vanilla/mHC/AttnRes on 12 benches at 18B and 28B MoE; iso-loss 1.58× vs 1.35× AttnRes, 1.30× mHC. Single-paper baselines; no supersedes. Code jianke0604/MSAR. Composes with Muon2.
- **Gotcha (massive-activation life cycle)**: `paper:massive-activation-lifecycle` (`arXiv:2610.00423`). Weight decay causally controls massive-activation magnitude (peak ~ λ^{-1/2}; timing log-linear in λ). Attention sinks / low-bit training. Code apd-smcclendon/massive_activations_2. Does not retarget Muon2.
- **Gotcha (Randomized Momentum Transport)**: `paper:randomized-momentum-transport` (`arXiv:2610.13789`). Theory: O(T^{-1/3}) for Muon/sign updates; MNIST1D / CIFAR-10 only. Does not retarget Muon2.
- **Optional Monarch-factored Muon (not this 7B default)**: `method:monarch-muon` (`arXiv:2610.17429`). 3.06 vs Monarch-AdamW 3.09 at 257M; dense Muon 2.99 is better. 6.89B H100 peak 68.87→52.94 GB. No public code. Does not replace Muon2.
- **Optional nested-width supernet (not this optimizer default)**: `method:shell-elastic` (`arXiv:2610.15124`). Mean val loss 0.028/0.005/0.018 nats below best baseline at 119M–1.69B. Code jincan333/ShellElastic. HF Daily 2026-10-14. Does not replace Muon2, ELR, or Puro-2B.
- **Optional history-adaptive spectral clipping (not this 7B default)**: `method:cast-ssc` (`arXiv:2610.19761`). Distinct from `method:cast` (cross-tokenizer OPD). 19.08B MoE mean val 1.26e-2 below SSC-constant. No public code. Does not replace Muon2 or Musec.
- **Gotcha (finite Newton-Schulz)**: `paper:muon-ns-bias` (`arXiv:2610.20112`). Practical Muon with finite NS + epsilon selects Frobenius max-margin; log-growing NS recovers spectral. Does not retarget Muon2.
- **Optional Gram-Schmidt radial Muon (not this 7B default)**: `method:muongs` (`arXiv:2610.37647`). vs MuonH at 160M/400M and 1B-total MoE; dense token-equivalent speedup up to ~15%. No public code. Does not replace Muon2.
- **Optional MoE Muon spike damper (not this 7B default)**: `method:energycal` (`arXiv:2610.37062`). 4B MoE spike burden -99.51% / PPL -4.06% vs lower-LR MuonH. No public code. Does not replace Muon2.
- **Optional sharpness-aware Muon (not this 7B default)**: `method:musam` (`arXiv:2610.37225`). MuSAM extra gradient; MoMuSAM uses momentum. No public code. Does not replace Muon2.
- **Gotcha (Edge of Stability / Convexity)**: `paper:edge-of-stability-llm` (`arXiv:2610.36778`). Quadratic LR rules fail; persistent negative curvature (EoC) plus EoS. Does not retarget Muon2.

- **Optional mask-aware attention kernel**: `method:flashmask-3` (`arXiv:2610.17901`, NeurIPS 2026). +45–141% TFLOPs vs FlashMask; 118B-A14B e2e +7.3–11.0%. Code PaddlePaddle/FlashMask. Does not replace Muon2.

- **Optional structured-prune Muon geometry**: `method:bmuon` (`arXiv:2610.23571`). Inter-block channel budget; 1B FineWeb MLP prune beats Muon. No public code. Does not replace Muon2.
- **Gotcha (optimizer switch cost)**: `paper:optimizer-switch-cost` (`arXiv:2610.22650`). 1.2B Llama-3 AdamW↔Muon interpolations; little mismatch penalty. Does not retarget Muon2.
- **Optional Polar Switch orthogonalizer**: `method:polar-switch` (`arXiv:2610.26742`). 15.5-18.7% lower runtime vs Polar Express. Code zhehangdu/polar-switch. Does not replace Muon2.
- **Optional t-SVD Muon**: `method:t-muon` (`arXiv:2610.24938`). Head-wise identity t-Muon on 51M-1.3B FineWeb. No public code. Does not replace Muon2.

- **Optional AIR ELR schedule (not this 7B default)**: `method:air-elr` (`arXiv:2610.40362`). Affine 1/sqrt(t) ELR; ~0.01 loss vs cosine on 128B-token MoE. No public code. Does not replace Muon2.
- **Gotcha (Muon first MoE layer)**: `paper:muon-first-moe-layer` (`arXiv:2610.37914`). Muon roughly doubles first-layer routing-bias span. Code marcoshernanz/muon-moe-routing. Does not retarget Muon2.
- **Gotcha (weight-update leverage)**: `paper:weight-update-leverage` (`arXiv:2610.37719`). bf16 without fp32 master freezes 36-99% of coords. Does not retarget Muon2.
- **Gotcha (AdamW moment histories)**: `paper:adamw-moment-histories` (`arXiv:2612.11735`). Retain v and reconstruct m; checkpoint 17.819→11.879 GB. Complements `paper:weight-update-leverage`. Does not retarget Muon2.
- **Gotcha (quantization loss spikes)**: `paper:quantization-loss-spikes` (`arXiv:2610.38277`). LM-head quant time-bombs; SGD+momentum on the head. Does not retarget Muon2.
