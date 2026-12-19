---
title: "How Much Do Coding Agents Over-Edit, and Why? An Empirical Study of Unneeded Edits in Repository-Level Agent Patches"
aliases: ["How Much Do Coding Agents Over-Edit"]
tags: ["sources","change-review"]
source_type: "paper"
kind: "change-review"
status: "verified"
year: 2026
publication_date: "2026-11-25"
publication_date_basis: "arxiv_v1_submission_date"
source_updated_date: "2026-11-25"
source_version: "arxiv_v1"
arxiv_id: "2611.34875"
authors: ["Aakash Goel","Benjamin Steenhoek","Yu Hu"]
venue: "arXiv"
url: "https://arxiv.org/abs/2611.34875"
pdf_url: "https://arxiv.org/pdf/2611.34875v1"
discovery_url: "https://academy.dair.ai/papers/week/2026-11-23-november-29"
evidence_class: "research-preprint"
metrics_status: "author-reported"
review_status: "primary-text-sections-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# How Much Do Coding Agents Over-Edit

Delta Residue Attribution links final patch blocks to the steps that wrote them, reverts each block in turn and runs tests. This separates patch size, provenance and measured necessity.

## Evidence

The main analysis covers 7,660 resolved Copilot CLI trajectories across 18 models. On SWE-bench Verified, 61% of additional edits were tests and 13% documentation. On DeepSWE most extras were code. The authors found no consistent disadvantage for agents on average code necessity relative to developers.

## Limits

A surviving test suite cannot rule out a lost requirement. Blocks can interact, provenance is incomplete for some replays and the sample excludes unresolved attempts. Use the counterfactual to focus review. Automatic deletion would need stronger evidence.

## Reading

[arXiv record](https://arxiv.org/abs/2611.34875) · [Full text v1](https://arxiv.org/html/2611.34875v1) · [DAIR issue](https://academy.dair.ai/papers/week/2026-11-23-november-29)

Delta Residue Attribution and §6.

## Connections

- [[benchmarks/coding agent benchmarks]]
- [[work by Matan Goldberg/Agentic Software Change Review]]
- [[maps/Code Factory Playbook]]
