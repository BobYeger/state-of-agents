---
title: "AutoRefine: Auto-Calibrating Code Judges from Workflow Outcomes"
aliases: ["AutoRefine"]
tags: ["sources","judge-calibration"]
source_type: "paper"
kind: "judge-calibration"
status: "verified"
year: 2026
publication_date: "2026-11-06"
publication_date_basis: "arxiv_v1_submission_date"
source_updated_date: "2026-11-06"
source_version: "arxiv_v1"
arxiv_id: "2611.09291"
authors: ["Shervin Shahidi","James Poon","Hang Xie","Kenneth O. Xu","Robin Håkanson","Vikram Nair","Jens Pillgram-Larsen","Nachiappan Nagappan"]
venue: "arXiv"
url: "https://arxiv.org/abs/2611.09291"
pdf_url: "https://arxiv.org/pdf/2611.09291v1"
discovery_url: "https://academy.dair.ai/papers/week/2026-11-09-november-15"
evidence_class: "research-preprint"
metrics_status: "author-reported"
review_status: "primary-text-sections-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# AutoRefine

A teacher sees a proposed change and its workflow outcome. It can set aside examples whose outcome the deployed judge could not infer from the visible evidence. The optimization loop then revises the judge prompt to predict those decisions.

## Evidence

On 17 current-workflow diffs excluded from both fitting and selection, chance-corrected agreement (Scott’s π) rose from 0.16 to 0.51. The reported interval for the increase was 0.00 to 0.74. The earlier judge led on 16 legacy diffs. The larger 43-diff current sample includes 26 used for selection.

## Limits

A merge can reflect process or timing. It is an imperfect correctness label. Keep separate test periods and an independent execution check. This November 6 paper was already a lead in [[reports/DAIR Paper Review - 2026-11-09]].

## Reading

[arXiv record](https://arxiv.org/abs/2611.09291) · [Full text v1](https://arxiv.org/html/2611.09291v1) · [DAIR issue](https://academy.dair.ai/papers/week/2026-11-09-november-15)

Table II and independent test split.

## Connections

- [[concepts/evaluator reliability]]
- [[operations/agent evals]]
- [[maps/Code Factory Playbook]]
