---
id: recipe:transport-kl
type: recipe
title: Transport KL
method: method:transport-kl
task: task:fp4-rl-train-rollout-alignment
target_hardware: 'Paper: Qwen3-4B TACO/DeepCoder → LiveCodeBench'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- transport-kl
---

# Transport KL

## Hardware & Environment Setup
- No public GitHub as of 2026-12-08.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations


def transport_kl(sampler_logp: float, trainer_logp: float) -> float:
    return sampler_logp - trainer_logp
```

Do not retarget locked SOTA from this recipe.
