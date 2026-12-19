---
title: "TimeTravelContainer: A Live Forking Sandbox for Stateful Agent Exploration"
aliases: ["TimeTravelContainer"]
tags: ["sources","stateful-execution"]
source_type: "paper"
kind: "stateful-execution"
status: "verified"
year: 2026
publication_date: "2026-11-24"
publication_date_basis: "arxiv_v1_submission_date"
source_updated_date: "2026-11-24"
source_version: "arxiv_v1"
arxiv_id: "2611.32255"
authors: ["Zizheng Guo","Yanqing Zhang","Nathaniel Pinckney","Cunxi Yu","Brucek Khailany"]
venue: "arXiv"
url: "https://arxiv.org/abs/2611.32255"
pdf_url: "https://arxiv.org/pdf/2611.32255v1"
discovery_url: "https://academy.dair.ai/papers/week/2026-11-23-november-29"
evidence_class: "research-preprint"
metrics_status: "author-reported"
review_status: "primary-text-sections-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# TimeTravelContainer

A running tool session can branch from a prepared state. Shared memory pages are copied as branches diverge. This avoids repeatedly reloading an expensive tool state when many short alternatives need evaluation.

## Evidence

On one MAGE design the authors report a drop from 86.5 seconds to 1.03 seconds for cloning. Routing can still dominate total runtime. In a separate EvoDRC example with ten calls, JPEG went from 23.7 hours to 2.5 hours including initialization.

## Limits

These are two electronic-design workflows. Compare cloning, peak memory and completed exploration separately. A local fork alone provides no evidence of remote side-effect rollback, durable failover or isolation between mutually untrusted users.

## Reading

[arXiv record](https://arxiv.org/abs/2611.32255) · [Full text v1](https://arxiv.org/html/2611.32255v1) · [DAIR issue](https://academy.dair.ai/papers/week/2026-11-23-november-29)

Table III and the MAGE and EvoDRC evaluations.

## Connections

- [[operations/agent execution substrates]]
- [[operations/sandboxes]]
- [[maps/VM and Hosting Map]]
