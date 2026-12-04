---
id: paper:sled-lora
type: paper
title: 'SLED-LoRA: Streaming LoRA Expert Discovery for Metadata-Free Continual Adaptation of Large Language Models'
authors:
- Shuquan Man
- Kai Tong
- Xiang Tan
- Kaixuan Chen
- Huiping Zhuang
year: 2026
month: 12
arxiv_id: '2612.05200'
url: https://arxiv.org/abs/2612.05200
methods:
- method:sled-lora
cites:
- paper:aclarena
- paper:read-lora
tags:
- lora
- continual-learning
- expert-discovery
- peft
- active
---

# SLED-LoRA

## Abstract Summary
SLED-LoRA discovers LoRA experts from a metadata-free stream with Residual-MDL Expert Discovery and Block-Transition Dirichlet Without-Replacement sampling. Distinct from ACLArena / READ. AnySSR is not a library node. AAAI 2027 accepted.

## Key Contributions
1. Residual-MDL Expert Discovery without stream metadata.
2. Block-Transition Dirichlet Without-Replacement adapter updates.
3. Rank-first among metadata-free methods on three backbones under B3T2.

## Empirical Highlights
+1.40 pp average vs AnySSR under B3T2 across Llama-3.2-3B / Qwen3-4B / Phi-4-mini. Qwen3-4B 62.98% vs AnySSR 61.66% (matched exposure 61.81%). Qwen3 0.6B–8B +0.82–1.32 pp vs the strongest metadata-free baseline. Code ManFenn/SLED-LoRA (`code_status: released`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.05200`
- Code: `https://github.com/ManFenn/SLED-LoRA`
