---
id: paper:reactopsd
type: paper
title: 'When Teachers Follow Student Errors: ReActOPSD'
authors:
- Lei Ye
- Hao Chen
- Yichen Zhang
- Yonggang Qi
year: 2026
month: 12
arxiv_id: '2612.07712'
url: https://arxiv.org/abs/2612.07712
methods:
- method:reactopsd
cites:
- paper:vista
- paper:actionopd
- paper:canopy
- paper:pivotopd
tags:
- opsd
- agentic
- distillation
- active
---

# ReActOPSD

## Abstract Summary
ReActOPSD treats reasoning-induced action lock-in: once a student commits a wrong action, later tokens stay on that path. The teacher is given a reconsideration marker plus the student's action continuation, then Stage-1 SFT and Stage-2 GRPO+OPSD with local teacher hints. Distinct from VISTA / ActionOPD / PivotOPD.

## Key Contributions
1. Diagnoses action lock-in under an erroneous prefix.
2. Reconsideration marker plus action-continuation teacher traces.
3. Stage-1 SFT then Stage-2 GRPO+OPSD with local teacher hints.

## Empirical Highlights
Qwen2.5-1.5B ALFWorld 90.71% (+20.71 vs GRPO+OPSD); 3B 84.29% (+12.14). WebShop 71.43% / 70.71%. Search-QA 35.89% / 40.44%. EmbodiedBench Nav 83.33%. GenEvolve KScore 46.43→49.23. Action correctness under an erroneous prefix 53% vs GRPO+OPSD 27%. Unseen ALFWorld 83.58 vs 70.90. Code: announced (leiye302.github.io/ReActOPSD-Project-Page/).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.07712`
- Project: `https://leiye302.github.io/ReActOPSD-Project-Page/`
