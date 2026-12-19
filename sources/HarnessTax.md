---
title: "HarnessTax: How Much Does the Harness Matter for Coding Agents?"
aliases: ["HarnessTax"]
tags: ["sources","harness-economics"]
source_type: "paper"
kind: "harness-economics"
status: "verified"
year: 2026
publication_date: "2026-12-03"
publication_date_basis: "arxiv_v1_submission_date"
source_updated_date: "2026-12-03"
source_version: "arxiv_v1"
arxiv_id: "2612.05657"
authors: ["Melissa Z. Pan","Shuo Yang","Negar Arabzadeh","Wei-Lin Chiang","Ion Stoica","Matei Zaharia"]
venue: "arXiv"
url: "https://arxiv.org/abs/2612.05657"
pdf_url: "https://arxiv.org/pdf/2612.05657v1"
discovery_url: "https://academy.dair.ai/papers/week/2026-12-07-december-13"
evidence_class: "research-preprint"
metrics_status: "author-reported"
review_status: "primary-text-sections-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# HarnessTax

The authors compare Claude Code, Codex and Pi with eight models across four public coding and terminal benchmarks. Holding the model fixed, they usually detect larger shifts in estimated cost than in success. Repeated prompt content and unused tool schemas can make each call expensive even when turn counts are similar.

## Evidence

On Terminal-Bench 4.0 with Fable 5, Claude Code cost 2.1× as much as Pi without a statistically detectable success difference. In a separate Terminal-Bench 2.0 ablation, enabling Codex subagents tripled cost without raising success.

## Limits

A nonsignificant gap leaves uncertainty about equivalence. Some cross-provider translations lost image or reasoning content. Interactive use, safety and the value of operator controls were outside these benchmarks.

## Reading

[arXiv record](https://arxiv.org/abs/2612.05657) · [Full text v1](https://arxiv.org/html/2612.05657v1) · [DAIR issue](https://academy.dair.ai/papers/week/2026-12-07-december-13)

Figures 2 and 5, component ablations and §9.3.

## Connections

- [[benchmarks/coding agent benchmarks]]
- [[maps/Harness Tracker]]
- [[sources/Freehand]]
