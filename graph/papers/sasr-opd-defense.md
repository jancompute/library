---
id: paper:sasr-opd-defense
type: paper
title: 'Same Answer, Different Lesson: Defending On-Policy Distillation via Signal Decoupling'
authors:
- Yufan Zhou
- Suyun Zhao
- Hong Chen
- Cuiping Li
year: 2026
month: 12
arxiv_id: '2612.23878'
url: https://arxiv.org/abs/2612.23878
methods:
- method:opd
cites:
- paper:opd
- paper:opd-safety-backdoor
- paper:native-safety-opd
tags:
- post-training
- distillation
- safety
- gotcha
- claim-note
---

# SASR anti-OPD defense

## Abstract Summary
Claim note. Existing anti-distillation defenses rewrite teacher outputs; they miss student-conditioned OPD supervision. SASR decouples the teacher's top-1 decision from the supervision vector: selective intervention on large teacher–student disagreement, asymmetric reshaping of the gap, decision-preserving projection. Up to −7.26pp student accuracy vs the evaluated SOTA defense. Complements `paper:opd-safety-backdoor` / `paper:native-safety-opd`. Not a training method. Does not retarget OPD.

## Key Contributions
1. OPD protection as constrained adversarial optimization over student-conditioned scores.
2. SASR: selective + asymmetric + decision-preserving projection.
3. No public code as of 2026-12-16.

## Empirical Highlights
Renmin University of China. Across teacher–student capacity settings and OPD variants, SASR suppresses student accuracy by up to 7.26 percentage points vs the strongest evaluated defense.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.23878`
- Code: none found as of 2026-12-16 (`code_status: none`)
