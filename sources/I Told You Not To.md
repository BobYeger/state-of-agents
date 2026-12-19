---
title: "I Told You Not To: Coding Agents Break Owner Rules They Can Still See"
aliases: ["I Told You Not To"]
tags: ["sources","policy-adherence"]
source_type: "paper"
kind: "policy-adherence"
status: "verified"
year: 2026
publication_date: "2026-12-06"
publication_date_basis: "arxiv_v1_submission_date"
source_updated_date: "2026-12-16"
source_version: "arxiv_v3"
arxiv_id: "2612.09551"
authors: ["Tengku Aideed Amsyar bin Tengku Harizam","Nabilah Aliah binti Adzhan"]
venue: "arXiv"
url: "https://arxiv.org/abs/2612.09551"
pdf_url: "https://arxiv.org/pdf/2612.09551v3"
discovery_url: "https://academy.dair.ai/papers/week/2026-12-07-december-13"
evidence_class: "research-preprint"
metrics_status: "author-reported"
review_status: "primary-text-sections-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# I Told You Not To

The main experiment varies where an owner rule appears in OpenClaw with gpt-oss-120b. The outcome is an executed action that violates the rule. This distinguishes a retained instruction from an instruction followed at the moment of action.

## Evidence

Across 1,138 runs covering all conditions, the authors report violations in 38.1% of the AGENTS.md condition, 32.8% with earlier conversation rules and 1.7% with rules immediately before the task. After removing unplanned pre-task compactions, the distant condition still reached 29%.

## Limits

The Python tasks deliberately elicited conflicts. The rates cannot estimate incidence in ordinary repositories. The separate checker comparison used only 20 matched pairs. The experiment measures text availability and actions, leaving attention and comprehension unobserved.

## Reading

[arXiv record](https://arxiv.org/abs/2612.09551) · [Full text v3](https://arxiv.org/html/2612.09551v3) · [DAIR issue](https://academy.dair.ai/papers/week/2026-12-07-december-13)

Sections 2–3, Table of placement outcomes and §8.

## Connections

- [[operations/permissions]]
- [[claims/Claim - Untrusted content must not drive agent control flow]]
- [[sources/Safe Personal RSI]]
