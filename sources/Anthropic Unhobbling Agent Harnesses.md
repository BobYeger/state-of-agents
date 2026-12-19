---
title: "Unhobbling agent harnesses"
aliases: ["Anthropic Unhobbling Agent Harnesses"]
tags: ["sources","harness-design"]
source_type: "article"
kind: "harness-design"
status: "verified"
year: 2026
publication_date: "2026-12-08"
publication_date_basis: "visible_publication_date"
authors: ["Lance Martin"]
venue: "claude.dev"
url: "https://claude.dev/blog/unhobbling-agent-harnesses/"
evidence_class: "vendor-demonstration"
metrics_status: "publisher-reported"
review_status: "primary-article-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# Anthropic Unhobbling Agent Harnesses

A step introduced for an earlier model can remain expensive long after the underlying failure changes. The article separates repeated verification instructions, extra review calls and rigid process rules.

## Evidence

In a 44-ticket support simulation with Opus 5.5, an extra lookup after refunds or escalation raised mean ticket cost about 23%. In a separate comparison a reviewer checking every tool call raised it about 89%. Neither intervention improved the measured outcome.

## Limits

The comparisons use different baselines. The percentages cannot be added. A small simulation may miss rare costly failures. Evaluate optional checks against known incidents and keep required access controls outside the experiment.

## Reading

[Original article](https://claude.dev/blog/unhobbling-agent-harnesses/)

Figures 2–3 and the discussion of fixed procedures.

## Connections

- [[operations/agent harnesses]]
- [[maps/Harness Design Playbook]]
- [[sources/HarnessTax]]
