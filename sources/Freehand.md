---
title: "Freehand: The Bitter Lesson Comes to Agent Harnesses"
aliases: ["Freehand"]
tags: ["sources","harness-design"]
source_type: "paper"
kind: "harness-design"
status: "verified"
year: 2026
publication_date: "2026-12-01"
publication_date_basis: "arxiv_v1_submission_date"
source_updated_date: "2026-12-09"
source_version: "arxiv_v2"
arxiv_id: "2612.02442"
authors: ["Zezi Zeng","Yuke Zhao","Muzhao Tian","Yifan Yang","Qi Dai","Bei Liu","Kai Qiu","Zhaoxin Luo","Ji Li","Rao Fu","Carlos Castro","Shengyu Fu","Bohan Zhuang","Jihua Zhu","Chong Luo"]
venue: "arXiv"
url: "https://arxiv.org/abs/2612.02442"
pdf_url: "https://arxiv.org/pdf/2612.02442v2"
discovery_url: "https://academy.dair.ai/papers/week/2026-11-30-december-6"
evidence_class: "research-preprint"
metrics_status: "author-reported"
review_status: "primary-text-sections-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# Freehand

Freehand gives the model a shell, writable memory and a budget display. It delegates decisions about workflow, timeouts and managing history to the model. A shell-only baseline that still prescribes workflow helps separate tool count from who makes decisions.

## Evidence

The paper reports higher scores than the corresponding first-party harness in 11 frontier settings, averaging 5.1 points higher at 45% lower cost. On Terminal-Bench 4 the direction reverses for all three lower-tier models, by 5.1–6.7 points over five rounds.

## Limits

The lower-tier comparison covers one benchmark and uncertainty differs across pairs. The average across settings is a poor forecast for a particular model. The study concerns workflow choices. It does not test removing authorization or isolation controls.

## Reading

[arXiv record](https://arxiv.org/abs/2612.02442) · [Full text v2](https://arxiv.org/html/2612.02442v2) · [DAIR issue](https://academy.dair.ai/papers/week/2026-11-30-december-6)

Table 2, Figure 5 and Appendices E and G.

## Connections

- [[operations/agent harnesses]]
- [[maps/Harness Tracker]]
- [[sources/HarnessTax]]
