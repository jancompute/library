---
id: paper:progress-aware-opd
type: paper
title: Progress-Aware On-Policy Distillation for Multimodal Agents
authors:
- Meng Yang
- Rongxue Li
- Shurui Li
- Hao Zhou
- Yongliang Tao
- Lulu Hu
- Bin Yang
- Zhao Xu
- Weihua Luo
- Bowen Xu
year: 2026
month: 11
arxiv_id: '2611.40952'
url: https://arxiv.org/abs/2611.40952
methods:
- method:progress-aware-opd
cites:
- paper:opd
- paper:pivotopd
- paper:care-opd
- paper:state-opd
tags:
- opd
- multimodal
- agent
- active
---

# Progress-Aware On-Policy Distillation for Multimodal Agents

## Abstract Summary
Uniform OPD can leave compact multimodal agents in low-progress continuation. Δ-OPD measures answer-readiness change, keeps reverse KL on progressing steps, and applies forward KL on low-progress steps. Distinct from PivotOPD, CARE-OPD, State-OPD, and LookAheadOPD.

## Key Contributions
1. Answer-readiness progress as the FKL/RKL switch.
2. Mask low-progress continuation on verified-success traces.
3. No extra rollouts and no inference overhead.

## Empirical Highlights
Qwen3.5-4B OmniGAIA 40.8%→45.4% vs standard OPD; budget exhaustion 15.3%→9.8% (rel −35.9%). Also VideoDR / VisualSimpleQA and Qwen3.5-2B. Code in supplementary (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.40952`
- Code: `supplementary only (`code_status: none`).`
