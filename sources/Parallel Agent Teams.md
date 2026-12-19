---
title: "Test-Time Compute Scales Better with Parallel Agent Teams"
aliases: ["Parallel Agent Teams"]
tags: ["sources","multi-agent-scaling"]
source_type: "paper"
kind: "multi-agent-scaling"
status: "verified"
year: 2026
publication_date: "2026-11-06"
publication_date_basis: "arxiv_v1_submission_date"
source_updated_date: "2026-11-06"
source_version: "arxiv_v1"
arxiv_id: "2611.09798"
authors: ["Junlin Wang","Haozhe Chen","Ang Li","Rahul Chalamala","Zhuang Liu"]
venue: "arXiv"
url: "https://arxiv.org/abs/2611.09798"
pdf_url: "https://arxiv.org/pdf/2611.09798v1"
discovery_url: "https://academy.dair.ai/papers/week/2026-11-30-december-6"
evidence_class: "research-preprint"
metrics_status: "author-reported"
review_status: "primary-text-sections-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# Parallel Agent Teams

The authors split a fixed pool into independent groups. Members cooperate inside each group and a verifier picks the highest-scoring submission across groups. Independent teams preserve variation even when members of each team converge.

## Evidence

With a 27B model and 100 agents available, ten groups of ten beat the best independent agent on 10 of 12 tasks. They also beat a single team of 100 on the four tasks with that comparison.

## Limits

A reliable score is available for each candidate. Selecting the best answer without such a score introduces a separate failure mode. Matching headcount also leaves room for differences in token spend. This November 6 paper appeared in a later DAIR issue.

## Reading

[arXiv record](https://arxiv.org/abs/2611.09798) · [Full text v1](https://arxiv.org/html/2611.09798v1) · [DAIR issue](https://academy.dair.ai/papers/week/2026-11-30-december-6)

Figure 1 and team-size comparisons.

## Connections

- [[benchmarks/multi-agent benchmarks]]
- [[claims/Claim - Agent systems improve when structure matches the task]]
- [[sources/On the Science of Autonomous Research and Discovery I]]
