---
id: paper:cair
type: paper
title: Context-Aware Intrinsic Reward for LLM Exploration
authors:
- Ruiqi Shi
- Sinno Jialin Pan
year: 2026
month: 12
arxiv_id: '2612.16560'
url: https://arxiv.org/abs/2612.16560
venue: AAAI 2027
methods:
- method:cair
cites:
- paper:dapo
- paper:grpo
- paper:expdis
- paper:roam-grpo
- paper:minimax-m1
tags:
- rlvr
- exploration
- diversity
- active
---

# Context-Aware Intrinsic Reward for LLM Exploration

## Abstract Summary
CaIR adds an auxiliary-LLM correlation cluster count to an outcome GRPO/DAPO host: \(r_{\mathrm{in}}=(N-|C_p|)/(N-1)\), \(r=r_{\mathrm{ex}}(1+\beta r_{\mathrm{in}})\). \(\beta=1.0\). Qwen3-0.6B-AUX distilled from Qwen3-32B.

## Key Contributions
1. Intra-prompt cluster bonus that only scales verified-correct rollouts.
2. Pass@K lift without a Pass@1 kernel change.
3. Code at `shi-rq/CaIR`.

## Empirical Highlights
AIME2025 Qwen3-8B Pass@1 42.2 vs GRPO 36.5 / DAPO 41.3; Pass@256 81.6 vs 67.8 / 77.4. Codeforces Qwen2.5-Coder-7B-Instruct Pass@1 24.1 vs 17.0 / 22.3; Pass@16 40.5 vs 25.5 / 34.0. SuperGPQA Llama-3-8B-Instruct Pass@16 54.2 vs 52.0 / 49.3. CUHK. AAAI 2027.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.16560`
- Code: `https://github.com/shi-rq/CaIR`
- Models: `https://huggingface.co/collections/shi-rq/cair`
