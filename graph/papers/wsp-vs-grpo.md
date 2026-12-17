---
id: paper:wsp-vs-grpo
type: paper
title: Can Weight-Space Programming Replace GRPO for LLM Post-Training?
authors:
- Kuiye Ding
- Zhen Huang
- Han Chen
- Ying Zhang
- Lu Qin
- Hanchen Wang
year: 2026
month: 12
arxiv_id: '2612.25872'
url: https://arxiv.org/abs/2612.25872
methods:
- method:cispo
cites:
- paper:grpo-vs-rft
tags:
- post-training
- gotcha
- claim-note
---

# WSP vs GRPO

## Abstract Summary
Claim note. Weight-space programming is format/termination repair, not a GRPO substitute. Format-Content Split (FCS): gains live on questions whose base answer is unparsed or truncated. On parsed-base questions WSP improves 1/20 settings vs GRPO 12. Constrained decoding matches WSP without weight edits. Edits concentrate on EOS / answer-tag embeddings and transfer poorly.

## Key Contributions
1. FCS splits format recovery from content improvement.
2. Constrained decoding is a no-train match for WSP.
3. Code: day333/wsp-vs-grpo. Site: https://day333.github.io/wsp-vs-grpo.

## Empirical Highlights
UTS. On parsed-base questions WSP improves 1/20 settings vs GRPO 12. WSP is not a training method.

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.25872`
- Code: `https://github.com/day333/wsp-vs-grpo`
- Site: `https://day333.github.io/wsp-vs-grpo`
