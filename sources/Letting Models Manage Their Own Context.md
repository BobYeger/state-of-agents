---
title: "Letting Models Manage Their Own Context: Where We Stand"
aliases: ["Letting Models Manage Their Own Context"]
tags: ["sources","context-management"]
source_type: "paper"
kind: "context-management"
status: "verified"
year: 2026
publication_date: "2026-11-25"
publication_date_basis: "arxiv_v1_submission_date"
source_updated_date: "2026-11-25"
source_version: "arxiv_v1"
arxiv_id: "2611.34147"
authors: ["Alessio Devoto","Avinash Vem","Tara Safavi","Sanjay Kariyappa","Yu-Hsuan Tseng","Paul Furgale","Ricardo Silveira Cabral"]
venue: "arXiv"
url: "https://arxiv.org/abs/2611.34147"
pdf_url: "https://arxiv.org/pdf/2611.34147v1"
discovery_url: "https://academy.dair.ai/papers/week/2026-11-23-november-29"
evidence_class: "research-preprint"
metrics_status: "author-reported"
review_status: "primary-text-sections-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# Letting Models Manage Their Own Context

NVIDIA’s NOOA gives the model an API to decide when and what to compact. The comparison runs model-directed and harness-triggered compaction at fixed window sizes on document research and machine-learning engineering tasks.

## Evidence

On OfficeQA Pro v2 at 32K tokens GPT-6.1 Sol rose from 21% to 56%. Behavior varied with the model and timing instructions. At larger budgets some prompt variants for Kimi and DeepSeek fell below the harness baseline.

## Limits

OfficeQA Pro v2 has 90 questions and MLE-bench Lite has 22 competitions. The separate cache experiment measures prefill work on one open model and engine. It cannot establish a proportional end-to-end speedup.

## Reading

[arXiv record](https://arxiv.org/abs/2611.34147) · [Full text v1](https://arxiv.org/html/2611.34147v1) · [DAIR issue](https://academy.dair.ai/papers/week/2026-11-23-november-29)

Figures 3 and 13 and §8.

## Connections

- [[concepts/context compaction]]
- [[claims/Claim - Context management is an agent architecture choice]]
- [[maps/Context Management Map]]
