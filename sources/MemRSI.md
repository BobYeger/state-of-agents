---
title: "MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution"
aliases: ["MemRSI"]
tags: ["sources","memory-policy-learning"]
source_type: "paper"
kind: "memory-policy-learning"
status: "verified"
year: 2026
publication_date: "2026-11-26"
publication_date_basis: "arxiv_v1_submission_date"
source_updated_date: "2026-12-07"
source_version: "arxiv_v2"
arxiv_id: "2611.36706"
authors: ["Litong Liu","Tianxin Wei","Yuanchen Bei","Sikai Cheng","Xuying Ning","Zihao Li","Zhining Liu","Jiaru Zou","Haonan Wang","Zhenrui Yue","Dongqi Fu","Jianhui Sun","Haixu Ma","Yao Zhang","Qifei Wang","Ruiyi Li","Serena Li","Xiangjun Fan","Bo Peng","Weiwei Li","Lizhu Zhang"]
venue: "arXiv"
url: "https://arxiv.org/abs/2611.36706"
pdf_url: "https://arxiv.org/pdf/2611.36706v2"
discovery_url: "https://academy.dair.ai/papers/week/2026-11-30-december-6"
evidence_class: "research-preprint"
metrics_status: "author-reported"
review_status: "primary-text-sections-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# MemRSI

A trained manager writes to a structured memory bank with validated operations and evidence links. After diagnosing failures it can revise the interaction harness. Further learning and validation determine whether the new manager and harness are retained together.

## Evidence

Across the three main multimodal conversation benchmarks, the complete system averaged 77.5 judge points, 8.6 above UniversalRAG. The environment alone supplied much of the LoCoMo advantage. Training mattered more on Mem-Gallery.

## Limits

The headline comparison combines representation, training and harness evolution. It cannot assign all 8.6 points to recursive edits. The scores depend on a judge and exclude a deployment-specific accounting of training, maintenance and inference cost.

## Reading

[arXiv record](https://arxiv.org/abs/2611.36706) · [Full text v2](https://arxiv.org/html/2611.36706v2) · [DAIR issue](https://academy.dair.ai/papers/week/2026-11-30-december-6)

Figure 1 and Table 1.

## Connections

- [[benchmarks/agent memory benchmarks]]
- [[methods/self-improving code loops]]
- [[sources/Where Self-Evolving Memory Systems Lose Their Gains]]
