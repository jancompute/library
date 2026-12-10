---
id: paper:va-spo
type: paper
title: 'VA-SPO: Variance-Aware Sequence Policy Optimization'
authors:
- Fangxun Shu
- Yue Liao
- Lei Zhang
- Yongjie Ye
- Haiyang Guo
- Gengyuan Liu
- Liang Xiao
- Shuicheng Yan
- Julian McAuley
- Chao Feng
year: 2026
month: 12
arxiv_id: '2612.14253'
url: https://arxiv.org/abs/2612.14253
methods:
- method:va-spo
cites:
- paper:sapo
- paper:gspo
- paper:gapo
- paper:dapo
tags:
- rlvr
- gspo
- clip
- active
---

# VA-SPO

## Abstract Summary
Sequence-level GSPO clips every token of a rollout with one ratio. When reward variance is high, that clip still drops most of the mass that would have moved the policy. VA-SPO sets an asymmetric sequence clip from the group's reward standard deviation so hard, high-variance groups keep update headroom.

## Key Contributions
1. Variance-aware lower/upper sequence clip on a GSPO host (\(\sigma_r\), \(\alpha=\beta=5\), \(K=8\)).
2. Distinct from GAPO's count-based clip and from skipped VASPO (`arXiv:2610.20516`).
3. VeRL recipe released at `shufangxun/vaspo`.

## Empirical Highlights
Qwen3-VL-2B avg 39.26 vs DAPO 38.28 / GSPO 38.22; Qwen3-VL-8B 49.56 vs DAPO 47.81 / GSPO 47.75. Text: Qwen3-1.7B 45.5 vs DAPO 44.6 / GSPO 44.4; Qwen3-8B 60.7 vs DAPO 59.5 / GSPO 59.7. Sequence clip rates 30.51% / 34.99%. ByteDance / UCSD / NUS.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.14253`
- Code: `https://github.com/shufangxun/vaspo`
