---
title: "Evidence from scaling agents at Anthropic"
aliases: ["Anthropic Evidence from Scaling Agents"]
tags: ["sources","multi-agent-scaling"]
source_type: "article"
kind: "multi-agent-scaling"
status: "verified"
year: 2026
publication_date: "2026-12-15"
publication_date_basis: "visible_publication_date"
authors: ["The Anthropic Institute"]
venue: "Anthropic"
url: "https://www.anthropic.com/institute/scaling-agents"
evidence_class: "vendor-telemetry-and-controlled-experiments"
metrics_status: "publisher-reported"
review_status: "primary-article-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# Anthropic Evidence from Scaling Agents

Anthropic separates observations of its internal platform from experiments changing team size. Fourteen tasks used Claude Fable 5.2 teams of 10, 30 or 100 for 180, 60 or 18 hours respectively. Each arm had the same total agent-hours available.

## Evidence

Figure 11 normalizes progress to the 100-agent team’s final score. Compared with 10 agents, 100 reached halfway about four times faster using 2.5× the output tokens. At 95% the figures were about 10× faster and 1.14× the tokens. Figure 10 uses a different reference, the 10-agent team’s score after 18 hours.

## Limits

These are averaged curves. Output tokens omit input, tools and infrastructure. The comparison changes team size without an independent-search control. The platform’s concurrency figures and model-estimated human durations cannot establish productivity.

## Reading

[Original article](https://www.anthropic.com/institute/scaling-agents)

Figures 9–11 and the internal platform measures.

## Connections

- [[benchmarks/multi-agent benchmarks]]
- [[claims/Claim - Coordination is a cost the task must justify]]
- [[sources/METR November 2026 Capability Update]]
