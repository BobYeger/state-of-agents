---
title: "CoEvoBench: Can LLMs Drive Recursive Co-Evolution of Agentic Systems?"
aliases: ["CoEvoBench"]
tags: ["sources","harness-evolution"]
source_type: "paper"
kind: "harness-evolution"
status: "verified"
year: 2026
publication_date: "2026-11-20"
publication_date_basis: "arxiv_v1_submission_date"
source_updated_date: "2026-11-20"
source_version: "arxiv_v1"
arxiv_id: "2611.27116"
authors: ["Chuan Xiao","Baojie Wang","Haizhao Fan","Hongzhe Du","Xander Xu"]
venue: "arXiv"
url: "https://arxiv.org/abs/2611.27116"
pdf_url: "https://arxiv.org/pdf/2611.27116v1"
discovery_url: "https://academy.dair.ai/papers/week/2026-11-23-november-29"
evidence_class: "research-preprint"
metrics_status: "author-reported"
review_status: "primary-text-sections-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# CoEvoBench

An automated researcher gets a common starting model and harness, then a 24-hour budget to modify either. The submitted pair is evaluated on separate tasks. Swapping the resulting components helps identify whether an apparent gain depends on their interaction.

## Evidence

The five domains include two coding suites and three structured interaction suites. The authors observe more successful joint improvement on interaction tasks. In the reported decomposition, changing the harness alone accounts for much of the early coding gain.

## Limits

A researcher can spend the budget committing to training before establishing a harness baseline. Track time to first comparison, gains by round and held-out performance. A strong final pair alone cannot identify which component improved or whether the next iteration will help.

## Reading

[arXiv record](https://arxiv.org/abs/2611.27116) · [Full text v1](https://arxiv.org/html/2611.27116v1) · [DAIR issue](https://academy.dair.ai/papers/week/2026-11-23-november-29)

Task definitions, decomposition and cross-evaluation tables.

## Connections

- [[methods/self-improving code loops]]
- [[benchmarks/agent evaluation]]
- [[sources/Waiting for Gödel]]
