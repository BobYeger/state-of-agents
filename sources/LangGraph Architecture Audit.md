---
title: "Are They Really Multi-Agent? Architectures, Claims, and Containers in LangGraph Systems"
aliases: ["LangGraph Architecture Audit"]
tags: ["sources","architecture-classification"]
source_type: "paper"
kind: "architecture-classification"
status: "verified"
year: 2026
publication_date: "2026-12-03"
publication_date_basis: "arxiv_v1_submission_date"
source_updated_date: "2026-12-03"
source_version: "arxiv_v1"
arxiv_id: "2612.05071"
authors: ["Meriem Mastouri","Emna Ksontini","Amine Barrak"]
venue: "arXiv"
url: "https://arxiv.org/abs/2612.05071"
pdf_url: "https://arxiv.org/pdf/2612.05071v1"
discovery_url: "https://academy.dair.ai/papers/week/2026-12-07-december-13"
evidence_class: "research-preprint"
metrics_status: "author-reported"
review_status: "primary-text-sections-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# LangGraph Architecture Audit

The authors inspected code and deployment files in 443 open-source LangGraph projects. They distinguish predetermined workflows, single decision makers, fixed rosters and agents created at runtime. They compare these findings with the projects’ descriptions and containers.

## Evidence

34.3% were fixed workflows and 33.0% were single-agent systems. Of systems making architecture claims, 40.7% overstated the number of agents. Some agent roles were nested below the outer graph, and only three systems assigned a role its own container.

## Limits

This is a sample of public repositories with deployment artifacts. Source structure cannot establish the mix of live traffic or actual production isolation. Count decision makers, concurrent workers and execution environments separately.

## Reading

[arXiv record](https://arxiv.org/abs/2612.05071) · [Full text v1](https://arxiv.org/html/2612.05071v1) · [DAIR issue](https://academy.dair.ai/papers/week/2026-12-07-december-13)

Architecture classification and Table 2.

## Connections

- [[concepts/multi-agent systems]]
- [[maps/Harness Tracker]]
- [[operations/agent execution substrates]]
