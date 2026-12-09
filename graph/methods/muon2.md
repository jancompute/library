---
id: method:muon2
type: method
title: "Muon2 Optimizer"
category: "optimizer"
status: sota
sota_for:
  - task:pretrain-dense-7b
  - task:llm-pretraining-optimization
supersedes:
  - method:muon
  - method:muon-scalable
do_not_use_for:
  - when: 'contract mHC permutation bases toward the Birkhoff barycenter (cmHC; not SimpleHC / not mHC default)'
    reason: 'Muon2 remains the ~7B optimizer; cmHC is a residual-mixing geometry, not an optimizer'
    use_instead: method:cmhc
  - when: 'shared n-gram tables with layer-wise rescale (Chorus; not Muon2)'
    reason: 'Muon2 remains the ~7B optimizer; Chorus is shared n-gram tables plus layer-wise rescale'
    use_instead: method:chorus
  - when: 'Canon layers / local token mixing (not Muon2)'
    reason: 'Muon2 remains the ~7B optimizer; Canon is neighbor mixing inside each sublayer'
    use_instead: method:canon-layers
  - when: 'HiSA hidden-dimension RoPE QK sparsity (not Muon2)'
    reason: 'Muon2 remains the ~7B optimizer; HiSA is an attention pattern'
    use_instead: method:hisa-rope
  - when: 'pretraining optimizer gains do not transfer to short-horizon KL distill'
    reason: 'Gotcha: AdamW lowest val KL on short-horizon FKL distill; does not retarget Muon2'
    use_instead: paper:optimizer-kl-distill
  - when: 'residual looped pretrain / Loopback Transformer (not Muon2 / not ELR default)'
    reason: 'Muon2 remains the ~7B optimizer; Loopback is a residual looped architecture'
    use_instead: method:loopback-transformer
  - when: 'temporary Muon weight decay looks worse at removal (evaluate at the intended budget)'
    reason: 'Gotcha: temporary WD can look worse at removal and still finish better; does not retarget Muon2'
    use_instead: paper:muon-temporary-wd
  - when: 'Factored One-sided Adam-Moment SOAP (FOAM; not Muon2 / not KL-SOAP default)'
    reason: 'Muon2 remains the ~7B optimizer; FOAM is input-only SOAP plus factored Adam moment'
    use_instead: method:foam
  - when: 'Hyper-Connection simplification without residual mixing (SimpleHC; not mHC default)'
    reason: 'Muon2 remains the ~7B optimizer; SimpleHC is an architecture residual, not an optimizer'
    use_instead: method:simplehc
  - when: 'hierarchical cross-layer KV reconstruction as pretrain regularizer (DepthGraft; not Muon2)'
    reason: 'Muon2 remains the ~7B optimizer; DepthGraft is a KV-sharing architecture regularizer'
    use_instead: method:depthgraft
  - when: 'domain inductive biases still matter in foundation pretraining'
    reason: 'Gotcha: domain biases are not obsolete at foundation scale; does not retarget Muon2'
    use_instead: paper:domain-inductive-biases
  - when: 'Muon scaled-WD gain is mostly a tuning gap'
    reason: 'Gotcha: ~90% of Muon-SW is a shared-HP gap; does not retarget Muon2'
    use_instead: paper:muon-sw-tuning-gap
  - when: 'pretrain data scale reverses Muon vs AdamW after fine-tune'
    reason: 'Gotcha: large pretrain data can reverse Muon vs AdamW after FT; does not retarget Muon2'
    use_instead: paper:muon-adamw-ft-gap
  - when: 'hinted downstream accuracy scaling laws'
    reason: 'Hinted scaling is a forecast tool, not an optimizer'
    use_instead: paper:hinted-scaling-laws
  - when: 'EMA teacher-student displacement replaces Muon momentum (Muon-RT)'
    reason: 'Muon2 remains the ~7B optimizer; Muon-RT reuses an EMA teacher trajectory for self-distillation'
    use_instead: method:muon-rt
  - when: 'affine 1/sqrt(t) effective-LR schedule under weight-normalized training (AIR)'
    reason: 'Muon2 remains the ~7B optimizer; AIR is an ELR schedule'
    use_instead: method:air-elr
  - when: 'Muon raises first MoE layer routing-bias span'
    reason: 'Gotcha on first-layer expert overload under Muon; does not retarget Muon2'
    use_instead: paper:muon-first-moe-layer
  - when: 'leverage of a weight update; bf16 freeze without fp32 master'
    reason: 'Gotcha on stage-wise leverage / master weights; does not retarget Muon2'
    use_instead: paper:weight-update-leverage
  - when: 'AdamW moment histories; retain v and reconstruct m'
    reason: 'Gotcha on AdamW first/second-moment pairing; does not retarget Muon2'
    use_instead: paper:adamw-moment-histories
  - when: 'LM-head quantization time-bomb loss spikes'
    reason: 'Gotcha on LM-head quant error; does not retarget Muon2'
    use_instead: paper:quantization-loss-spikes
  - when: 'tensor-aware mix-then-polarize optimizer (TUON; not T-MUON)'
    reason: 'Muon2 remains the ~7B default; TUON mixes layers then polarizes T-SVD slices'
    use_instead: method:tuon
  - when: 'last-iterate finite Newton-Schulz Muon stationarity'
    reason: 'Gotcha on last-iterate finite-NS Muon; does not retarget Muon2'
    use_instead: paper:muon-last-iterate-ns
  - when: "nested sparsity for scalable pretraining and continual learning (NESTOR)"
    reason: "Muon2 remains the ~7B optimizer; NESTOR is nested conditional-computation sparsity, not an optimizer"
    use_instead: "method:nestor"
  - when: "Muon polar update on quadratics / Newton-Schulz pitfalls"
    reason: "Gotcha on when PolarGD helps; does not retarget Muon2"
    use_instead: "paper:muon-quadratic-polar"
  - when: "Muon preconditioning vs isotropic gradient noise"
    reason: "Gotcha: isotropic noise yields no Muon gain beyond LR rescale; does not retarget Muon2"
    use_instead: "paper:muon-structured-noise"
  - when: "why Muon orthogonalization fits the neural Hessian (gradient self outer-product at init)"
    reason: "Gotcha/explanation of Muon vs Hessian structure; does not retarget Muon2"
    use_instead: "paper:muon-hessian-ortho"
  - when: "joint data-mix and LR schedules for pretrain then mid-training"
    reason: "Gotcha: PT-to-MT cut optimality depends on the LR schedule; does not retarget Muon2"
    use_instead: "paper:data-lr-schedules"
  - when: "long-context continual pretrain token-budget scaling (don't stop LCCP too early)"
    reason: "Gotcha on LCCP token budgets; does not retarget Muon2"
    use_instead: "paper:lccp-scaling"
  - when: "hybrid momentum methods (HyMUON linear-plus-EMA then Newton-Schulz)"
    reason: "Muon2 remains the 7B default; HyMUON orthogonalizes hybrid momentum"
    use_instead: "method:hymuon"
  - when: "Muon constant step sizes on strongly convex quadratics (gain/length regimes)"
    reason: "Gotcha on constant-step Muon regimes; does not retarget Muon2"
    use_instead: "paper:muon-constant-step"
  - when: "fast Muon polar-factor polynomial circuits (Polar Switch)"
    reason: "Muon2 remains the 7B default; Polar Switch is a faster polar-factor polynomial"
    use_instead: "method:polar-switch"
  - when: "t-SVD tensorized Muon for pretraining (T-MUON)"
    reason: "Muon2 remains the 7B default; T-MUON groups related matrices into t-SVD tensors"
    use_instead: "method:t-muon"
  - when: "Muon spectral budget for structured MLP prune (BMuon)"
    reason: "Muon2 remains the 7B default; BMuon budgets spectral geometry for compressibility"
    use_instead: "method:bmuon"
  - when: "optimizer-stage mismatch cost when switching AdamW and Muon"
    reason: "Gotcha: 1.2B interpolations show little mismatch penalty; does not retarget Muon2"
    use_instead: "paper:optimizer-switch-cost"
  - when: "4-bit AdamW optimizer-state quantization in preconditioner space"
    reason: "Muon2 remains the 7B default; ZIP-SR is 4-bit AdamW moments"
    use_instead: "method:zip-sr"
  - when: "4-bit EMA optimizer-state dithering (BReD; not ZIP-SR / not SCALE)"
    reason: "Muon2 remains the 7B default; BReD dithers EMA optimizer state to 4-bit"
    use_instead: "method:bred"
  - when: "thresholded Muon orthogonalization of small vs large singular values"
    reason: "Muon2 remains the 7B default; Spectrally Targeted Muon interpolates via a tau threshold"
    use_instead: "method:spectrally-targeted-muon"
  - when: "NorMuon adaptivity is orthogonalization geometry; decoupled geometry-aligned scaling"
    reason: "Muon2 remains the 7B default; DGA-Muon is a NorMuon-geometry fix"
    use_instead: "method:dga-muon"
  - when: "per-expert Muon step-size multipliers from update–gradient alignment"
    reason: "Muon2 remains the 7B default; ExpertMuon-Compass is an MoE per-expert step multiplier"
    use_instead: "method:expertmuon-compass"
  - when: "temporary strong soft-orthogonality early in Muon-family pretrain, then remove"
    reason: "Muon2 remains the 7B default; ORCA is a cooled spectral regularizer on that trainer"
    use_instead: "method:orca"
  - when: "full-param FT optimizer-state memory (ternary column-wise one-sparse)"
    reason: "Muon2 remains the ~7B pretrain optimizer; TACO is an FT memory geometry"
    use_instead: "method:taco"
  - when: "Muon-style norm-aware update for embedding tables (1->2) and LM head (2->inf) instead of AdamW"
    reason: "Muon2 remains the hidden-layer / 7B default; MuonIO only replaces AdamW on embeddings and the LM head"
    use_instead: "method:muonio"
  - when: "two-band Marchenko-Pastur spectral reweighting for Muon (BulkBoost)"
    reason: "Muon2 remains the 7B default; BulkBoost is a two-band spectral reweight"
    use_instead: "method:bulkboost"
  - when: "history-adaptive spectral clipping of AdamW gradients (CAST-SSC)"
    reason: "Muon2 remains the 7B default; CAST-SSC is pre-AdamW SSC, not a Muon replacement"
    use_instead: "method:cast-ssc"
  - when: "finite Newton-Schulz plus epsilon loses spectral max-margin"
    reason: "Gotcha on practical Muon NS; does not retarget the 7B default"
    use_instead: "paper:muon-ns-bias"
last_reviewed: '2026-12-09'
papers:
  - paper:muon-wins
  - paper:selective-weight-decay
  - paper:cmhc
  - paper:optimizer-kl-distill
  - paper:muon-temporary-wd
  - paper:foam
  - paper:simplehc
  - paper:domain-inductive-biases
  - paper:muon-sw-tuning-gap
  - paper:muon-adamw-ft-gap
  - paper:hinted-scaling-laws
  - paper:muon-first-moe-layer
  - paper:weight-update-leverage
  - paper:adamw-moment-histories
  - paper:quantization-loss-spikes
  - paper:muon-last-iterate-ns
  - paper:muon-quadratic-polar
  - paper:muon-structured-noise
  - paper:muon-hessian-ortho
  - paper:data-lr-schedules
  - paper:lccp-scaling
  - paper:muon-constant-step
  - paper:muon-ns-bias
  - paper:cast-ssc
  - paper:massive-activation-lifecycle
  - paper:randomized-momentum-transport
  - paper:bulkboost
  - paper:orca
  - paper:muon2
  - paper:optimizer-switch-cost
  - paper:bmuon
recipes:
  - recipe:muon2-pretraining
claims:
  - benchmark: "Dense 7B Pretraining / FineWeb"
    metric: "token efficiency & step stability"
    value: "~2x token efficiency vs AdamW with improved stability"
    baseline: "Muon / AdamW"
    date: "2026-08-26"
    verified: true
    notes: "Second-generation matrix orthogonalization optimizer with refined Newton-Schulz iterations."
tags:
  - optimizer
  - pretraining
  - muon2
  - sota
---

# Muon2 Optimizer

## Method Overview
Muon2 is a second-generation matrix orthogonalization momentum optimizer designed for deep transformer layers. It applies accelerated Newton-Schulz polynomial iterations to orthogonalize gradient momentum matrices, enforcing optimal spectral norm properties during parameter updates.

## When to Use
- Default SOTA optimizer for pretraining dense 7B language models from scratch.
- Hidden matrix layers in multi-layer perceptrons and attention projections. Default I/O layers stay AdamW; use `method:muonio` when embeddings / `lm_head` should get Muon-style \(1\to 2\) / \(2\to\infty\) updates instead.
- Qwen3.8-Next's Muon+AdamW split (`method:qwen38-next`) is a production architecture recipe, not a replacement of this 7B optimizer default.
- Optional structured layer dropout (`method:layer-dropout`) is a residual-path regularizer, not a replacement of this optimizer.
- Overtraining-axis HP guidance (`method:optimizer-memory-schedules`) does not change this method's `sota_for`. ADANA (`method:adana`) is a named baseline in that 51M–253M study, not a 7B default.
- Optional spectral-clip Muon update (`method:musec`) is a stability plug-in. It does not change this method's `sota_for`.
- Full-param FT sparse geometry (`method:taco`) is not a replacement of this 7B optimizer default.

## Gotchas & Failure Modes
- Embedding tables, 1D vectors, and normalization scale factors should be optimized with standard AdamW rather than matrix orthogonalization, unless `method:muonio` is in scope for embeddings / `lm_head`.
- **MuonH** (Muon + hyperball; used in `method:puro-2b`) wraps scale-invariant 2D attn/MLP matrices, projects each back to $R=\|W_0\|_F$ after the step, and runs Hyperball LR at $10\times$ the AdamW base. It is a documented Muon/Muon2-family variant for consumer-GPU ~2B pretrain. It does **not** change this method's `sota_for`: dense ~7B still uses Muon2 (+ KL-SOAP if memory allows).
