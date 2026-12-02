---
id: paper:suffice
type: paper
title: 'SuffiCE: Densifying Supervision for Context Compaction in Agentic Reinforcement Learning with Suffix-Compatibility Estimation'
authors:
- Xiangyuan Xue
- Yifan Zhou
- Shengji Tang
- Zidong Wang
- Zeyu Lu
- Zhenfei Yin
- Wanli Ouyang
year: 2026
month: 11
arxiv_id: '2611.41420'
url: https://arxiv.org/abs/2611.41420
methods:
- method:suffice
cites:
- paper:recap
- paper:foldgrpo
tags:
- agentic
- compaction
- rl-alignment
- active
---

# SuffiCE: Densifying Supervision for Context Compaction in Agentic Reinforcement Learning with Suffix-Compatibility Estimation

## Abstract Summary
SuffiCE adds a local summary reward to compaction-integrated agentic RL. Deferred summarization collects reference actions under the original context; suffix-compatibility scores those actions under the compacted context. Distinct from RECAP (behavior-distortion KL), FoldGRPO, MEMENTO, TACM, and Mosaic.

## Key Contributions
1. Deferred summarization so the summary is not applied until a reference suffix exists.
2. Suffix-compatibility local reward without extra labels.
3. Cold-start fix for learning summaries from sparse outcome RL.

## Empirical Highlights
Qwen3-4B / Qwen2.5-7B-Instruct ALFWorld 87.6% / 97.1%, WebShop 84.4% / 89.0%, SciWorld 79.6% / 85.1%, vs GRPO+compaction +2.6 to +7.3 pp. +5.7% per-step training time. Code xxyQwQ/SuffiCE (`code_status: released`). HF Daily leftover 2026-12-01.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.41420`
- Code: `https://github.com/xxyQwQ/SuffiCE` (`code_status: released`).
