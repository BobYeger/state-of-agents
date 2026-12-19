---
title: "Can LLM Agents Organize Their Own Memory?"
aliases: ["SoMem"]
tags: ["sources","document-memory"]
source_type: "paper"
kind: "document-memory"
status: "verified"
year: 2026
publication_date: "2026-11-09"
publication_date_basis: "arxiv_v1_submission_date"
source_updated_date: "2026-11-09"
source_version: "arxiv_v1"
arxiv_id: "2611.11929"
authors: ["Zichuan Fu","Junjia Qi","Wenlin Zhang","Yimin Deng","Shirong Wang","Jinyang Li","Xian Wu","Xiangyu Zhao"]
venue: "arXiv"
url: "https://arxiv.org/abs/2611.11929"
pdf_url: "https://arxiv.org/pdf/2611.11929v1"
discovery_url: "https://academy.dair.ai/papers/week/2026-11-09-november-15"
evidence_class: "research-preprint"
metrics_status: "author-reported"
review_status: "primary-text-sections-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# SoMem

The agent organizes linked documents, chooses topic boundaries and revises summaries. A runtime checks the updates and builds time, relationship and recency views. A reader can follow each summary back to the underlying interaction.

## Evidence

On the full LoCoMo cost comparison, SoMem scored 88.96% by model judgment versus 80.32% for Mem0. At the paper’s reference prices the respective totals were $229.73 and $6.75. SoMem construction alone cost $118.85. Discounting cache hits changed its estimate to $96.33.

## Limits

Costs depend on the reader, price assumptions, history length and query volume. Separate the one-time build, later revisions and per-query retrieval before deciding whether a linked collection pays for itself.

## Reading

[arXiv record](https://arxiv.org/abs/2611.11929) · [Full text v1](https://arxiv.org/html/2611.11929v1) · [DAIR issue](https://academy.dair.ai/papers/week/2026-11-09-november-15)

Section 3.4 and Figure 6.

## Connections

- [[concepts/LLM-maintained knowledge bases]]
- [[concepts/dreaming and memory consolidation]]
- [[sources/WikiTrace]]
