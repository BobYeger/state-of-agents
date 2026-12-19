---
title: "AI R&D-relevant model capabilities are improving rapidly and are getting harder to measure"
aliases: ["METR November 2026 Capability Update"]
tags: ["sources","agent-evaluation"]
source_type: "article"
kind: "agent-evaluation"
status: "verified"
year: 2026
publication_date: "2026-11-20"
publication_date_basis: "visible_publication_date"
authors: ["Megan Kinniment","Manish Shetty","Brian Goodrich","Matt Putz","Spruce Bondera","Rowan Huang","Nikola Jurkovic","Jonathan Gabor","Oscar Sykes","Rif A. Saurous","Beth Barnes"]
venue: "METR"
url: "https://metr.org/blog/2026-11-20-q4-2026-capability-update/"
evidence_class: "independent-evaluation"
metrics_status: "author-reported"
review_status: "primary-article-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# METR November 2026 Capability Update

METR adds harder tasks and new baseline estimates to its time-horizon analysis. In a separate experiment agents share a forum while independent runs form a best-of-k comparison. This tests the value of communication at matched spend.

## Evidence

The combined TH1.1 and TH2 suite yields an estimated horizon doubling time of about 3.6 months. Adding harder tasks lowers the estimated horizon for a fixed model. In noisy swarm experiments, fast and verifiable feedback favored sharing. Results were mixed or negative where agents had to construct their own proxy.

## Limits

Suite composition, grading and estimates of human effort affect the fit. Avoid splicing horizon levels across versions. Best-of-k assumes a way to choose the strongest output. A production comparison should include the actual selector’s errors and cost.

## Reading

[Original article](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)

Section 3.C.1 and Appendices A, B and J.

## Connections

- [[benchmarks/long-horizon benchmarks]]
- [[benchmarks/multi-agent benchmarks]]
- [[sources/Anthropic Evidence from Scaling Agents]]
