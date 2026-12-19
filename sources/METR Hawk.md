---
title: "Open-Source Agent Evaluation Platform"
aliases: ["METR Hawk"]
tags: ["sources","evaluation-infrastructure"]
source_type: "article"
kind: "evaluation-infrastructure"
status: "verified"
year: 2026
publication_date: "2026-12-17"
publication_date_basis: "visible_publication_date"
authors: ["Mischa Spiegelmock"]
venue: "METR"
url: "https://metr.org/blog/2026-12-17-hawk/"
evidence_class: "operator-architecture-report"
metrics_status: "publisher-reported"
review_status: "primary-article-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# METR Hawk

Hawk runs Inspect tasks and supports more open-ended task specifications. The gateway design puts model calls outside the task process. Platform observations and task-supplied telemetry can appear in one record with different trust levels.

## Evidence

METR describes multi-container tasks lasting days and reports 1.7 million sandbox-hours over a 16-week window. The operational requirement is to follow many active attempts, retain evidence and distinguish platform events from the agent’s own account.

## Limits

Sandbox-hours describe scale. They do not measure evaluation validity or provide a capacity guarantee. The article also discusses future plans. Verify which gateway paths a deployment actually mediates before trusting its logs.

## Reading

[Original article](https://metr.org/blog/2026-12-17-hawk/)

Platform overview and technical notes.

## Connections

- [[operations/agent evals]]
- [[operations/agent execution substrates]]
- [[sources/Inspect Framework]]
