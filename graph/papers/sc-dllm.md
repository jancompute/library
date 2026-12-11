---
id: paper:sc-dllm
type: paper
title: 'Into the Continuum: Efficient Semi-Continuous Diffusion LLMs'
authors:
- Xinyang Zhou
- Zigeng Chen
- Qi Li
- Xinchao Wang
year: 2026
month: 12
arxiv_id: '2612.16310'
url: https://arxiv.org/abs/2612.16310
methods:
- method:sc-dllm
cites:
- paper:a2d
- paper:justopd
- paper:lafa
- paper:semicat
- paper:byod
tags:
- diffusion
- dllm
- conversion
- active
---

# Into the Continuum: Efficient Semi-Continuous Diffusion LLMs

## Abstract Summary
SC-dLLM converts a pretrained AR LLM into a blockwise semi-continuous diffusion generator: each block starts from discrete masks, unresolved positions refine through stochastic continuous states, and confident predictions commit to discrete tokens. Joint endpoint reconstruction and interior denoising train one predictor on MASK inputs, continuous states, and clean-token context. The 7B conversion uses about 1.1B extra tokens.

## Key Contributions
1. Low-data AR→blockwise continuous-state conversion (not discrete Fast-dLLM v2, not from-scratch SemiCat, not Lafa flow).
2. Early-commitment sampler at \(\tau=0.9\) that keeps continuous refinement on unresolved positions.
3. Code and checkpoints at `xyangzhou/SC-dLLM`.

## Empirical Highlights
Qwen2.5 1.5B / 7B overall 46.8 / 63.89 vs Fast-dLLM v2 45.0 / 60.3. At \(\tau=0.9\), 7B HumanEval Plus / MBPP Plus +1.83 / +8.47 vs Fast-dLLM v2 at 1.27× / 1.14× throughput. Table 1 \(\tau=1.0\) 7B HumanEval Plus 64.8 vs 58.5. NUS.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.16310`
- Code: `https://github.com/xyangzhou/SC-dLLM`
- Models: `https://huggingface.co/xyangzhou/SC-dLLM`
