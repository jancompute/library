---
id: paper:teacher-reversal-alignment
type: paper
title: 'Privileged Teachers Were Never About Teaching Knowledge: They Were Thinking Switches All Along'
authors:
- Qiangqiang He
- Jin Li
- Mingxuan Du
- Benfeng Xu
year: 2026
month: 11
arxiv_id: '2611.38946'
url: https://arxiv.org/abs/2611.38946
methods:
- method:teacher-reversal-alignment
cites:
- paper:vista
- paper:nsd
- paper:steer-teacher
- paper:opsd-incorrect-pi
tags:
- opsd
- privileged
- thinking
- active
---

# Teacher Reversal Alignment

## Abstract Summary
Same-size gold-solution teachers suppress reasoning rather than transfer knowledge. TRA reverses alignment with that teacher. Gains persist with irrelevant solutions. Complements `paper:opsd-incorrect-pi`. Distinct from VISTA, NSD, and Steer-Teacher.

## Key Contributions
1. Privileged teachers as thinking switches, not knowledge sources.
2. Reversed target (r \propto p(p/q)^n).
3. Irrelevant-solution and answer-consistency controls.

## Empirical Highlights
Qwen3-1.7B/4B/8B mean Avg@16 53.3 / 74.7 / 76.4 vs OPSD 36.7 / 51.7 / 62.2. AIME24 41.0 / 67.1 / 73.8. 21/21 wins. Qwen3-4B-Instruct-2507 teaching 1.7B: privilege 53.6%→51.2%. Code `https://github.com/qiangqiang-he/thinking-switches` (`code_status: released`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.38946`
- Code: `https://github.com/qiangqiang-he/thinking-switches`
