---
id: paper:dr-anything
type: paper
title: 'DR Tulu 2: Scaling Simulated Environments for Deep Research Agents'
authors:
- Zijian Chen
- Gonçalo Faria
- Jingming Zhuo
- Rulin Shao
- Shashank Gupta
- Dongfu Jiang
- Luke Zettlemoyer
- Pang Wei Koh
- Noah A. Smith
- Faeze Brahman
- Pradeep Dasigi
- Akari Asai
year: 2026
month: 12
arxiv_id: '2612.02821'
url: https://arxiv.org/abs/2612.02821
methods:
- method:dr-anything
cites:
- paper:iris
tags:
- web-search
- simulated-env
- deep-research
- rl
- active
---

# DR-Anything

## Abstract Summary
DR-Anything builds simulated search environments from document collections so a Qwen3.5-4B policy can be RL-trained without SFT and without a sim-to-real gap. Search wait drops 233-fold. The trained DR-Tulu2-4B sits on 9 of 10 open Deep Research benches and is on par with general models nearly 100 times its size. Distinct from Iris live-web SFT-RL climbing. Does not replace Iris.

## Key Contributions
1. Simulated search env co-design from document collections (DR-Anything).
2. RL-only post-train of Qwen3.5-4B with no SFT stage.
3. 233-fold search-wait cut with no measured sim-to-real gap on the reported benches.

## Empirical Highlights
DR-Tulu2-4B: 9 of 10 open Deep Research SOTA. Ten-bench avg 49.3 vs 39.6. BrowseComp 44.6% / FinSearchComp 57.8% / FrontierScience-Research 39.0%. Code allenai/dr-tulu2 (`code_status: released`). Iris-pro BrowseComp 88.6 is a different size/protocol.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.02821`
- Code: `https://github.com/allenai/dr-tulu2` (`code_status: released`)
