---
id: paper:selective-weight-decay
type: paper
title: Selective Weight Decay Opens Two Mismatches Between a Language Model and Its Embedding Table
authors:
- Issa Nakatsuka
- Masayoshi Kubo
year: 2026
month: 11
arxiv_id: '2611.40743'
url: https://arxiv.org/abs/2611.40743
methods:
- method:muon2
cites:
- paper:muon2
- paper:olmo-3
- paper:massive-activation-lifecycle
tags:
- optimizer
- weight-decay
- embeddings
- gotcha
- active
---

# Selective Weight Decay Opens Two Mismatches

## Abstract Summary
OLMo-2-style exempt embedding tables plus decayed sublayer gains create two relearning mismatches as the table grows: a shrinking relative step, and layers that read raw rows. Decaying the table removes the first and limits the second at 0.04–0.06 nats on small nets. Released checkpoints can instead scale embedding LR with the table and resample old-row statistics. Complements `paper:massive-activation-lifecycle`. Does not retarget Muon2 or OLMo-3.

## Key Contributions
1. Two mismatches from table-exempt WD.
2. 2×2 intervention on table vs gains decay.
3. Probe lag as the sum of the two mismatches minus an age advantage.

## Empirical Highlights
Decaying the table costs 0.04–0.06 nats of pretrain loss in the paper's small networks. A second public larger-model run shows the same three terms. No public GitHub as of 2026-12-01.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.40743`
- Code: `none found (`code_status: none`).`
