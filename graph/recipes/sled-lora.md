---
id: recipe:sled-lora
type: recipe
title: SLED-LoRA
method: method:sled-lora
task: task:agent-continual-learning
target_hardware: 'Paper: Llama-3.2-3B / Qwen3-4B / Phi-4-mini / Qwen3 0.6B-8B'
framework: PyTorch
repo_url: https://github.com/ManFenn/SLED-LoRA
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- sled-lora
---

# SLED-LoRA

## Hardware & Environment Setup
- Official: `https://github.com/ManFenn/SLED-LoRA`.
- `code_status: released` as of 2026-12-04.

## Quickstart Implementation

```python
from __future__ import annotations


def pick_experts(n: int, k: int, rng) -> list[int]:
    order = list(range(n))
    rng.shuffle(order)
    return order[:k]
```

Do not retarget locked SOTA from this recipe.
