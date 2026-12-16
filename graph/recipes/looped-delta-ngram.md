---
id: recipe:looped-delta-ngram
type: recipe
title: Looped Delta N-gram
method: method:looped-delta-ngram
task: task:agent-memory
target_hardware: 'Paper: frozen Qwen3-8B / Qwen3.8-Flash-Next native table'
framework: PyTorch
repo_url: https://github.com/af-74413592/looped-delta-ngram
code_status: announced
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- looped-delta-ngram
---

# Looped Delta N-gram

## Hardware & Environment Setup
- Code: `https://github.com/af-74413592/looped-delta-ngram`.
- `code_status: announced`.

## Quickstart Implementation

```python
from __future__ import annotations


def ngram_address(tokens: list[int], n: int = 3) -> tuple[int, ...]:
    if n < 1:
        raise ValueError("n must be >= 1")
    return tuple(tokens[-n:]) if len(tokens) >= n else tuple(tokens)
```

Do not retarget locked SOTA from this recipe.
