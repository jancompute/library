---
id: recipe:nextron
type: recipe
title: NexTron
method: method:nextron
task: task:frontier-rl-posttrain-stack
target_hardware: 'Paper: Qwen3.8-27B GRPO on 16 GPUs; 2.8T Kimi-K3.1-Pro 1M ctx'
framework: PyTorch
repo_url: https://github.com/Physion-Labs/nextron-python
code_status: announced
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- nextron
---

# NexTron

## Hardware & Environment Setup
- SDK: `https://github.com/Physion-Labs/nextron-python` (cloud client, not the engine).
- `code_status: announced`.

## Quickstart Implementation

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass
class NexTronWorkingSet:
    hbm_bytes: int
    ram_bytes: int

    def fits(self, persistent: int, working: int) -> bool:
        return persistent <= self.ram_bytes and working <= self.hbm_bytes
```

Do not retarget locked SOTA from this recipe.
