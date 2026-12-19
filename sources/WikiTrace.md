---
title: "Don't Just Trust Your Memory: Evidence-Linked Memory Reduces Memory-Induced Degradation in LLM Agents"
aliases: ["WikiTrace"]
tags: ["sources","evidence-linked-memory"]
source_type: "paper"
kind: "evidence-linked-memory"
status: "verified"
year: 2026
publication_date: "2026-11-10"
publication_date_basis: "arxiv_v1_submission_date"
source_updated_date: "2026-11-10"
source_version: "arxiv_v1"
arxiv_id: "2611.14320"
authors: ["Yukyeong Lee","Yumin Choi","Jinheon Baek","Sung Ju Hwang"]
venue: "arXiv"
url: "https://arxiv.org/abs/2611.14320"
pdf_url: "https://arxiv.org/pdf/2611.14320v1"
discovery_url: "https://academy.dair.ai/papers/week/2026-11-09-november-15"
evidence_class: "research-preprint"
metrics_status: "author-reported"
review_status: "primary-text-sections-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# WikiTrace

A compact lesson links to an account of why the original attempt succeeded or failed and then to the underlying trajectory. When a lesson conflicts with another or lacks detail, the agent can follow the trail before acting.

## Evidence

Across eight suites drawn from five benchmarks, the authors report a 3.2-point average advantage over giving the same insights alone. The reported regression rate fell from 6.5% to 4.5%.

## Limits

The intervention combines links with guidance on when to inspect them. Additional reading has a cost. A trace can explain a past outcome while containing stale or unauthorized data, so a later reader still needs an access check and a current source.

## Reading

[arXiv record](https://arxiv.org/abs/2611.14320) · [Full text v1](https://arxiv.org/html/2611.14320v1) · [DAIR issue](https://academy.dair.ai/papers/week/2026-11-09-november-15)

Table 1 and §§5.3–5.6.

## Connections

- [[concepts/LLM-maintained knowledge bases]]
- [[concepts/memory use calibration]]
- [[sources/SoMem]]
