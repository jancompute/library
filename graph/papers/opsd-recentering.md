---
id: paper:opsd-recentering
type: paper
title: 'Shifted in Training, Recovered at Inference: Recentering Thinking Models in Privileged On-Policy Self-Distillation'
authors:
- Ruijie Wang
- Bowen Fan
- Tarcisio Mendes de Farias
- Ana-Claudia Sima
- Michael Krauthammer
year: 2026
month: 12
arxiv_id: '2612.04920'
url: https://arxiv.org/abs/2612.04920
methods:
- method:opsd-recentering
cites:
- paper:vista
- paper:nsd
- paper:steer-teacher
- paper:teacher-reversal-alignment
tags:
- opsd
- thinking-models
- residual-stream
- inference
- active
---

# OPSD Recentering

## Abstract Summary
Privileged OPSD shifts residual-stream activations on thinking models. Subtracting a training-free offset at inference recovers full-budget accuracy, retains 58–95% of the short-budget OPSD gain, and cuts hallucination 56–75%. Distinct from VISTA / NSD / Steer-Teacher / TRA.

## Key Contributions
1. Diagnoses a residual-stream offset from privileged OPSD on thinking models.
2. Training-free recentering at inference.
3. Recovers full-budget accuracy while keeping most short-budget gain.

## Empirical Highlights
Qwen3 1.7B/4B/8B and OLMo 3 7B. Recovered full-budget accuracy; retained 58–95% of OPSD short-budget gain; hallucination −56–75%. No public GitHub (`code_status: none`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.04920`
- Code: none found
