---
id: paper:anchoropt
type: paper
title: 'AnchorOpt: Structured Runtime Optimization in Agent Harnesses'
authors:
- Wei Sun
- Tenzin Gyaltsen
- Ruofeng Liu
- Linh Tran
year: 2026
month: 12
arxiv_id: '2612.25069'
url: https://arxiv.org/abs/2612.25069
methods:
- method:anchoropt
cites:
- paper:activesaddler
- paper:paretosaddler
- paper:harness-rsi
tags:
- agent-harness
- runtime
- active
---

# AnchorOpt: Structured Runtime Optimization in Agent Harnesses

## Abstract Summary
Harness runtime decisions (tool invoke, persistent-state write, recovery) are coupled. AnchorOpt decomposes them into local controllers at runtime boundaries: backward localization of residual failures, alternating signal/policy search, sequential install against a moving incumbent. Distinct from CLIP-era AnchorOPT (`arXiv:2511.21188`).

## Key Contributions
1. Boundary-conditioned local controllers with explicit activation semantics.
2. Sequential portfolio construction; residual re-mining after each accepted controller.
3. Frozen composition with GEPA prompts. No public GitHub as of 2026-12-16.

## Empirical Highlights
IBM Research / MIT. BFCL Agent Memory Gemma 4 12B TEST 19.0→30.0 (+11.0); MiniMax M2.5 TEST 42.7→46.7 (+4.0); Granite 4.2-8B TRAIN+DEV 38.9→49.8. AppWorld MiniMax TEST +5.4pp; Granite 4.1-30B AppWorld TEST 26.7→30.0. GEPA composition Granite 4.2-30B 36/84 vs GEPA 30/84 vs AnchorOpt 29/84. τ-bench airline Granite 4.1-30B pass¹ +16.2 / pass⁴ +35.0.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.25069`
- Code: none found as of 2026-12-16 (`code_status: none`)
