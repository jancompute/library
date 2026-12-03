---
id: paper:memrsi
type: paper
title: 'MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution'
authors:
- Litong Liu
- Tianxin Wei
- Yuanchen Bei
- Sikai Cheng
- Xuying Ning
- Zihao Li
- Zhining Liu
- Jiaru Zou
- Haonan Wang
- Zhenrui Yue
- Dongqi Fu
- Jianhui Sun
- Haixu Ma
- Yao Zhang
- Qifei Wang
- Ruiyi Li
- Serena Li
- Xiangjun Fan
- Bo Peng
- Weiwei Li
- Lizhu Zhang
year: 2026
month: 11
arxiv_id: '2611.36706'
url: https://arxiv.org/abs/2611.36706
methods:
- method:memrsi
cites:
- paper:ace
- paper:acerl
- paper:rrsi
- paper:aide2
- paper:meta2
tags:
- agent-memory
- harness-rsi
- sc-grpo
- active
---

# MemRSI

## Abstract Summary
MemRSI co-evolves a memory-manager policy with its harness. Memory Policy Learning is SFT then SC-GRPO. A revision is kept only when further learning raises memory utility. A policy trained only on Mem-Gallery transfers to seven unseen settings. Distinct from ACE write-time playbook / ACE-RL / RRSI / AIDE2 / Meta2. HF Daily leftover below the 2612 listing watermark.

## Key Contributions
1. Recursive policy-harness evolution of a memory manager (not a write-time playbook).
2. Memory Policy Learning: SFT then SC-GRPO, keep a revision only when utility rises.
3. Transfer from Mem-Gallery to seven unseen settings.

## Empirical Highlights
+8.6 judge over the strongest baseline. Transfer up to +11.3 on 7 unseen settings. 4B/9B/27B. No public GitHub (`code_status: none`). HF Daily leftover ingested 2026-12-03.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.36706`
- Code: `none found (`code_status: none`).`
