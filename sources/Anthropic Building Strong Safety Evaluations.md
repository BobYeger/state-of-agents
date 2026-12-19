---
title: "Building strong safety evaluations"
aliases: ["Anthropic Building Strong Safety Evaluations"]
tags: ["sources","safety-evaluation"]
source_type: "article"
kind: "safety-evaluation"
status: "verified"
year: 2026
publication_date: "2026-11-13"
publication_date_basis: "visible_publication_date"
authors: ["Anthropic Engineering"]
venue: "Anthropic"
url: "https://www.anthropic.com/research/building-strong-safety-evaluations"
evidence_class: "methods-guidance"
metrics_status: "no-comparative-estimate"
review_status: "primary-article-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# Anthropic Building Strong Safety Evaluations

The guide starts with a particular harm and asks which observable responses would raise or lower its probability or severity. It advocates involving both domain and evaluation experts before choosing a question format.

## Evidence

The authors discuss how an apparently strong result can depend on wording, ordering and the choice of single-turn or multi-turn scenarios. They recommend specifying the intended inference and testing whether it survives changes to the scenario.

## Limits

This is methods guidance. It supplies no universal release threshold. For an agent test, distinguish an attempted action, a prevented action, an actual side effect and a later recovery. Record ordinary tasks wrongly blocked as well.

## Reading

[Original article](https://www.anthropic.com/research/building-strong-safety-evaluations)

Design, execution and reporting sections.

## Connections

- [[benchmarks/agent evaluation]]
- [[safety/agent safety and security]]
- [[concepts/evaluator reliability]]
