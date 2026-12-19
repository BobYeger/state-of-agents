---
title: "Safe Personal RSI: Evaluating and Repairing Personal-Agent Updates"
aliases: ["Safe Personal RSI"]
tags: ["sources","update-evaluation"]
source_type: "paper"
kind: "update-evaluation"
status: "verified"
year: 2026
publication_date: "2026-11-18"
publication_date_basis: "arxiv_v1_submission_date"
source_updated_date: "2026-11-20"
source_version: "arxiv_v2"
arxiv_id: "2611.23651"
authors: ["Jiapeng Pei","Yuhang Yao","Sitan Liu","Hanxin Chen","Hao Li","Guogeng Li","Jiapei Liu","Ruijie Chen","Hongshan Lin","Shangding Gu","Yang Mo","Tianyu Shi"]
venue: "arXiv"
url: "https://arxiv.org/abs/2611.23651"
pdf_url: "https://arxiv.org/pdf/2611.23651v2"
discovery_url: "https://academy.dair.ai/papers/week/2026-11-16-november-22"
evidence_class: "research-preprint"
metrics_status: "author-reported"
review_status: "primary-text-sections-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# Safe Personal RSI

An assistant tests proposed instructions against its current version. The evaluation repeats failures and uses temporary reversions to guide repairs. Adoption requires both acceptable risk and useful task completion. The prior version remains active if no candidate qualifies.

## Evidence

On 29 executable cases the procedure rejected 20 of 21 attempts, twelve on risk and eight on utility. These were repeated attempts across three models with two deliberately risky edits. A broad hand-written rule matched a reported repair in one confirmation comparison.

## Limits

This is a stress test with few proposed edits. The rejection fraction says little about ordinary update quality or the rate of needless rejections. Include safe edits, reviewer time and repeat-run cost when evaluating such a gate.

## Reading

[arXiv record](https://arxiv.org/abs/2611.23651) · [Full text v2](https://arxiv.org/html/2611.23651v2) · [DAIR issue](https://academy.dair.ai/papers/week/2026-11-16-november-22)

Update attempts and repair confirmation.

## Connections

- [[operations/permissions]]
- [[concepts/persistent personal agents]]
- [[sources/I Told You Not To]]
