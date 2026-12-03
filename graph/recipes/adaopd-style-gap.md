---
id: recipe:adaopd-style-gap
type: recipe
title: AdaOPD-Style
method: method:adaopd-style-gap
task: task:student-distillation
target_hardware: 'Paper: UniRG-CXR-8B teacher, Qwen3-VL-2B-Instruct student, 4xA40, 2.1h'
framework: PyTorch
repo_url: https://github.com/JornyWan/AdaOPD
code_status: announced
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- adaopd-style-gap
---

# AdaOPD-Style

## Hardware & Environment Setup
- Official: `https://github.com/JornyWan/AdaOPD`.
- Project: `https://jornywan.github.io/AdaOPD/`.
- `code_status: announced` as of 2026-12-03.

## Quickstart Implementation

```python
from __future__ import annotations


def style_mix(opd_kl: float, sft_nll: float, tau: float = 1.0) -> float:
    w = tau / (1.0 + tau)
    return w * opd_kl + (1.0 - w) * sft_nll
```

Do not retarget locked SOTA from this recipe. Do not reuse slug `adaopd`.
