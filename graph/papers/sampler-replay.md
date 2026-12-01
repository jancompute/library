---
id: paper:sampler-replay
type: paper
title: 'Sampler Replay: Train The Sampler Not The Trainer in Reinforcement Learning with Verifiable Rewards'
authors:
- Milad Aghajohari
- Kamran Chitsaz
- Sarath Chandar
- Alessandro Sordoni
- Michael Noukhovitch
- Aaron Courville
year: 2026
month: 11
arxiv_id: '2611.41862'
url: https://arxiv.org/abs/2611.41862
methods:
- method:sampler-replay
cites:
- paper:trace
- paper:triage
- paper:gumbel-substitution
- paper:score-centering-pg
- paper:dlc
- paper:rsc
tags:
- rlvr
- tim
- active
---

# Sampler Replay

## Abstract Summary
RLVR TIM is usually framed as training a trainer on off-policy sampler tokens. Sampler Replay instead trains the sampler: the trainer replays sampler hidden states, logits, and routing to approximate the sampler gradient. Score centering is the logits-only special case. Distinct from TRACE, TRIAGE, Gumbel Substitution, DLC, and RSC.

## Key Contributions
1. Reframe TIM as sampler training.
2. Replay of hidden states / logits / routing.
3. Score centering as a special case.

## Empirical Highlights
Stabilizes RLVR under quantization (weights, activations, KV), weight perturbation, and staleness vs strong TIM baselines. No public GitHub as of 2026-12-01 (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2611.41862`
- Code: `none found (`code_status: none`).`
