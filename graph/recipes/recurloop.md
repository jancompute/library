---
id: recipe:recurloop
type: recipe
title: Recurloop
method: method:recurloop
task: task:elastic-depth-looped-lm
target_hardware: 'Paper: 113M-1.3B dense; H100 train speedups 1.64x-1.85x'
framework: PyTorch
repo_url: https://github.com/zgcagi/Recurloop
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- recurloop
---

# Recurloop

## Hardware & Environment Setup
- Official: `https://github.com/zgcagi/Recurloop`.
- Weights: `https://huggingface.co/collections/zgcagi/recurloop`.
- `code_status: released` as of 2026-12-03.

## Quickstart Implementation

```python
from __future__ import annotations


def rms_gate(h, residual, rms_norm, gate):
    return h + gate * rms_norm(residual)
```

Do not retarget locked SOTA from this recipe. Does not replace ELR.
