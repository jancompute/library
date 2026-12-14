---
id: paper:bdrl
type: paper
title: Budget-Distribution Reinforcement Learning (BDRL)
authors:
- Xiaomin Li
- Aakash Goel
- Shengjie Ma
- Gaurav Mittal
- Yu Hu
year: 2026
month: 12
arxiv_id: '2612.18022'
url: https://arxiv.org/abs/2612.18022
methods:
- method:bdrl
cites:
- paper:grpo
- paper:es-reasoning
- paper:rlvr-no-free-lunch
tags:
- rlvr
- passk
- coverage
- active
---

# Budget-Distribution Reinforcement Learning

## Abstract Summary
RLVR usually optimizes pass@1. Deployed systems draw a varying number of samples. BDRL optimizes expected pass@K under a distribution over budgets and reweights prompts by success probability.

## Key Contributions
1. Unified view of expected-reward RL, fixed-budget pass@k, and truncated MaxRL.
2. Plug-in advantage estimator for existing RLVR pipelines.
3. Documents GRPO's large-K coverage loss on nine math pairs.

## Empirical Highlights
GRPO improves pass@1 in all nine mathematics pairs but solves fewer problems than the start at the largest evaluated budget. In seven pairs at least one fixed-budget BDRL policy improves pass@1 without that loss. Qwen3-4B BeyondAIME: GRPO 4.0%→9.4% pass@1 but 65.0%→55.0% pass@4096; BDRL-K8 9.6% / 83.0%. LiveCodeBench Qwen3.5-9B: mixture 1/2/5 pass@1 46.0%; mixture 8/16/32 trades 4.8 pass@1 for 5.3 pass@128. Microsoft / MatrAIx. No public code.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.18022`
- Code: none found (`emnlp2026anonymous/BDRL` is unrelated)
