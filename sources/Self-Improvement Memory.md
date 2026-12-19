---
title: "Self-Improvement Memory Enables Continual Recursive Self-Improvement"
aliases: ["Self-Improvement Memory"]
tags: ["sources","optimizer-memory"]
source_type: "paper"
kind: "optimizer-memory"
status: "verified"
year: 2026
publication_date: "2026-11-13"
publication_date_basis: "arxiv_v1_submission_date"
source_updated_date: "2026-11-29"
source_version: "arxiv_v2"
arxiv_id: "2611.18856"
authors: ["Xin Yu","Fei Xia","Jiaqi Pan","Youbao Tang","Chengzhi Liu","Adams Yu","Sicong Jiang","Yanfei Chen","Lingzhou Xue","Ting Yu"]
venue: "arXiv"
url: "https://arxiv.org/abs/2611.18856"
pdf_url: "https://arxiv.org/pdf/2611.18856v2"
discovery_url: "https://academy.dair.ai/papers/week/2026-11-16-november-22"
evidence_class: "research-preprint"
metrics_status: "author-reported"
review_status: "primary-text-sections-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# Self-Improvement Memory

Self-Improvement Memory stores the optimizer’s past hypotheses, edit rationales, predicted effects and observed outcomes grouped by recurring problem. A later optimization run can consult failed trials even when it starts from the same harness as its control.

## Evidence

Across ten paired coding continuations from independent source runs, the memory condition won nine pairs. Its mean advantage after ten target rounds was 2.36 held-out Terminal-Bench 4 points, with a reported 95% interval of 1.05 to 3.68.

## Limits

Matching starting harnesses, rounds and candidate counts controls important inputs. It leaves the cost of writing and consulting history open. An advantage while carrying that history is evidence for reuse. Test editing skill separately with identical information supplied to both editors.

## Reading

[arXiv record](https://arxiv.org/abs/2611.18856) · [Full text v2](https://arxiv.org/html/2611.18856v2) · [DAIR issue](https://academy.dair.ai/papers/week/2026-11-16-november-22)

Section 4 and Table 3.

## Connections

- [[methods/self-improving code loops]]
- [[concepts/procedural memory]]
- [[sources/Waiting for Gödel]]
