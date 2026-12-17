---
id: paper:skipstop
type: paper
title: 'SkipStop: Self-Distilling Whether and How Long to Think without a Verifier'
authors:
- Lang Lin
- Xinyang Liu
- Chengzhong Wang
- Tianyu Chen
- Shengwei An
- Mingyuan Zhou
year: 2026
month: 12
arxiv_id: '2612.25461'
url: https://arxiv.org/abs/2612.25461
methods:
- method:skipstop
cites:
- paper:when2think
tags:
- post-training
- length-control
- self-distillation
- active
---

# SkipStop

## Abstract Summary
Verifier-free hybrid think/stop. A frozen copy of the model is the teacher: thinking that leaves the answer distribution unchanged cannot change expected accuracy. Cross-entropy fits the skip probability; a survival loss places the think-end at the settled point; on-policy KL distills teacher answers into no-think responses.

## Key Contributions
1. Think length as a stopping time learned by self-distillation, no domain verifier.
2. Joint math / code / science / function-calling recipe on Qwen3-8B LoRA.
3. No public GitHub as of 2026-12-17 (`code_status: none`). github.com/SkipStop is an org landing page, not this paper.

## Empirical Highlights
UT Austin / Virginia Tech. 40% fewer tokens than thinking mode at −0.52 acc (others within 1pt save ≤27%). Easy: skip 40%, −55% tokens; hard: skip 12%, −36%. Multi-turn 23–35% thinking-token save, ≤2.9pt loss.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.25461`
- Code: none found as of 2026-12-17 (`code_status: none`)
