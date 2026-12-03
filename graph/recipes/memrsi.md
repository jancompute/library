---
id: recipe:memrsi
type: recipe
title: MemRSI
method: method:memrsi
task: task:agent-memory
target_hardware: 'Paper: 4B/9B/27B memory-manager policy; Mem-Gallery then 7 unseen settings'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- memrsi
---

# MemRSI

## Hardware & Environment Setup
- Official: `none found`.
- `code_status: none` as of 2026-12-03.

## Quickstart Implementation

```python
from __future__ import annotations


def admit_revision(old_util: float, new_util: float) -> bool:
    return new_util > old_util
```

Do not retarget locked SOTA from this recipe.
