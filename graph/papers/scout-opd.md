---
id: paper:scout-opd
type: paper
title: 'Beyond Teacher Preference: Adapting On-Policy Distillation to Student Capability'
authors:
- Ling Dai
- Le Chen
- Tianyi Zhao
- Qingpeng Du
- Lei Sun
- Chao Feng
year: 2026
month: 12
arxiv_id: '2612.21617'
url: https://arxiv.org/abs/2612.21617
methods:
- method:scout-opd
cites:
- paper:opd
- paper:scout
- paper:opdvr
tags:
- distillation
- opd
- active
---

# Beyond Teacher Preference: Adapting On-Policy Distillation to Student Capability

## Abstract Summary
Teacher Top-1 is not always the right OPD target. At high-entropy, low-KL (Q2) prefixes, Top-1 vs Top-2 continuation success is 16.8% vs 16.6%. SCOUT-OPD scouts student continuations at those prefixes and tilts the teacher target under a risk cap. MUST NOT reuse slug `scout`.

## Key Contributions
1. Q2 prefix diagnosis of teacher preference vs student continuation outcomes.
2. Batch-global scout plus mass-preserving sparse reverse-KL difference.
3. Code at `ddll8/SCOUT-OPD`. Distinct from `method:scout` (2609.38360).

## Empirical Highlights
Qwen3-8B teacher, Qwen3-0.6B/1.7B/4B students, six math benches. Macro-6 Pass@8 34.27/45.54/55.15 vs vanilla OPD +2.95/+4.20/+4.66 pp. Avg@8 18.24/27.41/37.95 (+1.69/+1.74/+2.13). 1.7B 2.0–7.6× cheaper vs SPOT / OPDVR / GC-OPD. ~0.004% tokens corrected.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.21617`
- Code: `https://github.com/ddll8/SCOUT-OPD`
