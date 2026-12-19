---
title: "Waiting for Gödel: Do Self-Improving Agents Improve at Improving?"
aliases: ["Waiting for Gödel"]
tags: ["sources","recursive-self-improvement"]
source_type: "paper"
kind: "recursive-self-improvement"
status: "verified"
year: 2026
publication_date: "2026-12-03"
publication_date_basis: "arxiv_v1_submission_date"
source_updated_date: "2026-12-03"
source_version: "arxiv_v1"
arxiv_id: "2612.06167"
authors: ["Anja Surina","Thomas Foster","Louis Kirsch","Edward Hughes"]
venue: "arXiv"
url: "https://arxiv.org/abs/2612.06167"
pdf_url: "https://arxiv.org/pdf/2612.06167v1"
discovery_url: "https://academy.dair.ai/papers/week/2026-12-07-december-13"
evidence_class: "research-preprint"
metrics_status: "author-reported"
review_status: "primary-text-sections-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# Waiting for Gödel

The method separates the editor that proposes a change from the target that receives it. The initial and evolved editors each make three attempts on each of three shared targets from the same archive. Post-edit reward on the same targets tests a different ability from solving validation tasks.

## Evidence

Across five models and three benchmarks, validation scores improved. Editor advantages varied, often with estimates compatible with zero. Evolved editors frequently used fewer generated tokens per edit. Either editor could damage an already strong target.

## Limits

Completion tokens include reasoning but exclude prompt tokens and the cost of evolving the editor. Shared targets control for target difficulty within a run. Subsequent transfer to unrelated tasks calls for another test.

## Reading

[arXiv record](https://arxiv.org/abs/2612.06167) · [Full text v1](https://arxiv.org/html/2612.06167v1) · [DAIR issue](https://academy.dair.ai/papers/week/2026-12-07-december-13)

Sections 3.4 and 4.3, Figures 4–5.

## Connections

- [[methods/self-improving code loops]]
- [[maps/Self-Improving Systems Map]]
- [[sources/Self-Improvement Memory]]
