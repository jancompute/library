---
id: recipe:sc-dllm
type: recipe
title: SC-dLLM
method: method:sc-dllm
task: task:continuous-diffusion-lm-pretrain
target_hardware: 'Paper: Qwen2.5-1.5B / 7B conversion; eval on one H200'
framework: PyTorch
repo_url: https://github.com/xyangzhou/SC-dLLM
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- sc-dllm
---

# SC-dLLM

## Hardware & Environment Setup
- Code: `https://github.com/xyangzhou/SC-dLLM`. Checkpoints: `https://huggingface.co/xyangzhou/SC-dLLM`.
- `code_status: released`.

## Quickstart Implementation

```python
from __future__ import annotations

import torch


def sc_dllm_commit_mask(confidence: torch.Tensor, tau: float = 0.9) -> torch.Tensor:
    return confidence >= tau
```

Do not retarget locked SOTA from this recipe.
