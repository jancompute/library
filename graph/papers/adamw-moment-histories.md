---
id: paper:adamw-moment-histories
type: paper
title: 'Newer Is Not Always Better: The Joint Role of AdamW Moment Histories'
authors:
- Mingyu Gao
- Changhong Cai
- Yijun Liu
- Qingfu Zhu
- Wanxiang Che
year: 2026
month: 12
arxiv_id: '2612.11735'
url: https://arxiv.org/abs/2612.11735
methods:
- method:adamw-optimizer
- method:muon2
cites:
- paper:weight-update-leverage
- paper:muon2
tags:
- optimizer
- adamw
- gotcha
---

# Newer Is Not Always Better: The Joint Role of AdamW Moment Histories

## Abstract Summary
Controlled AdamW moment transplants from 34M to 7B show a recurring asymmetry: pairing a newer first moment with an older second moment is far more disruptive than restoring an older, coherently paired state. History coverage of v over the gradients in m predicts the ratio via a weighted Cauchy–Schwarz bound. Practical recovery: retain v and reconstruct m. Complements `paper:weight-update-leverage`. Muon2 remains the ~7B optimizer default.

## Key Contributions
1. Coherent-moment envelope: mismatch-induced directions move validation loss more than covered or random directions of equal radius.
2. Recovery policy retain-v / reconstruct-m at four native OLMo recovery states.
3. One-third checkpoint payload cut that composes with BF16 storage.

## Empirical Highlights
Checkpoint 17.819→11.879 GB at near-FULL late validation quality. Reconstructing v from m beats zeroing v but trails keeping the actual second-moment history at the same payload. Trajectory displacement outlasts inherited moment differences. Does not retarget Muon2.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.11735`
- Code: none found
