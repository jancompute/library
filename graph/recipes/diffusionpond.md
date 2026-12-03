---
id: recipe:diffusionpond
type: recipe
title: DiffusionPOND
method: method:diffusionpond
task: task:posttrain-diffusion
target_hardware: 'Paper: SD3.5-M-Turbo NFE=4; Wan2.1 1.3B/14B; MiniMax-H3 33B NFE=6'
framework: PyTorch
repo_url: https://github.com/Tencent-TEXCH/DiffusionPOND
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- diffusionpond
---

# DiffusionPOND

## Hardware & Environment Setup
- Official: `https://github.com/Tencent-TEXCH/DiffusionPOND`.
- Models: `https://huggingface.co/Tencent-TEXCH/DiffusionPOND`.
- `code_status: released` as of 2026-12-03.

## Quickstart Implementation

```python
from __future__ import annotations


def pond_match(pos_logp: float, neg_logp: float) -> float:
    return pos_logp - neg_logp
```

Do not retarget locked SOTA from this recipe.
