---
id: recipe:refmem
type: recipe
title: RefMem
method: method:refmem
task: task:long-context-prompt-offload
target_hardware: 'Paper: Qwen3-4B-Thinking RLVR, 4×H200, prompts to 160k'
framework: PyTorch
repo_url: https://github.com/atom-llm/atom
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- refmem
---

# RefMem

## Hardware & Environment Setup
- Code: `https://github.com/atom-llm/atom`.
- `code_status: released`.

## Quickstart Implementation

```python
from __future__ import annotations


def cr_star(length: int, base: int = 2**15, cr32k: float = 4.0) -> float:
    return cr32k * (max(length, 1) / base) ** (1.0 / 3.0)
```

Do not retarget locked SOTA from this recipe.
