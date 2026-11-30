---
id: paper:privileged-opd-rag
type: paper
title: More Informed Teachers, Less Reliable Distillation
authors:
- Shaoping Huang
- Chenhui Hu
- Zhuoran Jin
- Jiachun Li
- Chenhao Yuan
- Tianyi Men
- Shizhu He
- Jun Zhao
year: 2026
month: 11
arxiv_id: '2611.36826'
url: https://arxiv.org/abs/2611.36826
methods:
- method:opd
- method:vista
cites:
- paper:opd
- paper:vista
tags:
- opd
- rag
- privileged
- gotcha
- active
---

# More Informed Teachers, Less Reliable Distillation

## Abstract Summary
Gold-evidence RAG teachers are worse OPD teachers than answer-only teachers. HotpotQA F1 −2.05, MuSiQue −2.72, 2Wiki +0.13. Matching scored sequence contracts 93.8–99.3% of the SFT–OPD gradient-coherence gap. Privileged context that helps the teacher answer can starve the student update. Complements privileged-context-drift. Does not retarget OPD or VISTA.

## Key Contributions
1. Gold evidence vs answer-only is a negative OPD transfer for RAG.
2. Gradient-coherence gap is mostly sequence matching, not extra facts.
3. No public GitHub as of 2026-11-30.

## Empirical Highlights
HotpotQA F1 −2.05, MuSiQue −2.72, 2Wiki +0.13 vs answer-only. Matching scored sequence closes 93.8–99.3% of the SFT–OPD coherence gap.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.36826`
- Code: `none found (`code_status: none`).`
