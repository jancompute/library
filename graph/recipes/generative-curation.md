---
id: recipe:generative-curation
type: recipe
title: Generative Curation
method: method:generative-curation
task: task:open-data-recipe
target_hardware: 'Paper: Common Crawl WARC pass; GC-Cascade ~94M params'
framework: PyTorch
repo_url: https://github.com/marin-community/generative-curation
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- generative-curation
---

# Generative Curation

## Hardware & Environment Setup
- Official: `https://github.com/marin-community/generative-curation`.
- Data: `https://huggingface.co/datasets/commoncrawl/atlantic-cc-v1.0`.
- `code_status: released` as of 2026-12-02.

## Quickstart Implementation

```python
from __future__ import annotations


def keep_document(cascade_keep: bool) -> bool:
    return cascade_keep
```

Do not retarget locked SOTA from this recipe.
