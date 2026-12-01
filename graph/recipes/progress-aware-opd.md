---
id: recipe:progress-aware-opd
type: recipe
title: Delta-OPD
method: method:progress-aware-opd
task: task:student-distillation
target_hardware: 'Paper: Qwen3.5-4B / 2B OmniGAIA; supplementary code'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- progress-aware-opd
---

# Delta-OPD

## Hardware & Environment Setup
- Official: `none found`.
- `code_status: none` as of 2026-12-01.

## Quickstart Implementation

```python
from __future__ import annotations

def kl_mode(delta_readiness: float, threshold: float) -> str:
    return "rkl" if delta_readiness > threshold else "fkl"
```

Do not retarget locked SOTA from this recipe.
