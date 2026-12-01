---
id: recipe:muon-logo
type: recipe
title: Muon-LoGo
method: method:muon-logo
task: task:llm-pretraining-optimization
target_hardware: 'Paper: 0.4B dense/MoE, tensor-parallel shards'
framework: PyTorch
repo_url: https://github.com/shenjiarun/Megatron-LM/tree/adaptivemuon
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- muon-logo
---

# Muon-LoGo

## Hardware & Environment Setup
- Official: `https://github.com/shenjiarun/Megatron-LM/tree/adaptivemuon`.
- `code_status: released` as of 2026-12-01.

## Quickstart Implementation

```python
from __future__ import annotations

def full_ortho(cv_norm: float, threshold: float) -> bool:
    return cv_norm > threshold
```

Do not retarget locked SOTA from this recipe.
