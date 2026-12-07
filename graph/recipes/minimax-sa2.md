---
id: recipe:minimax-sa2
type: recipe
title: MiniMax Sparse Attention 2
method: method:minimax-sa2
task: task:posttrain-attention-sparsification
target_hardware: 'Paper: MiniMax-M4 FP8 prefill/decode'
framework: PyTorch
repo_url: https://github.com/MiniMax-AI/MiniMax-M4
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- minimax-sa2
---

# MiniMax Sparse Attention 2

## Hardware & Environment Setup
- Code: `https://github.com/MiniMax-AI/MiniMax-M4`.
- `code_status: released`.

## Quickstart Implementation

```python
from __future__ import annotations

# MiniMax-M4 ships MSA2 in every attention layer. Use the official kernels;
# do not swap SAS gates onto this stack.
```

Do not retarget locked SOTA from this recipe.
