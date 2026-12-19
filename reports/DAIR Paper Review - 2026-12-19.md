---
title: "DAIR Paper Review — December 19, 2026"
aliases: ["December 2026 DAIR reading guide"]
tags: [research-update, literature-review, agents, evaluation]
created: 2026-12-19
updated: 2026-12-19
---

# DAIR Paper Review — December 19, 2026

The five [DAIR weekly issues](https://academy.dair.ai/papers) below contained 50 distinct arXiv identifiers. None matched an existing source card at the start of the review. [[sources/AutoRefine]] was already a November reading lead. We selected 19 papers for their relevance to decisions about harnesses, teams, retained experience, verification and execution.

The catalog supplied discovery leads. The linked cards identify the primary text, revision, first submission date, methods and limits. Screening all 50 entries did not entail reading all 50 papers in full. The remaining papers have no implied endorsement or rejection. See [[reports/Research Update - 2026-12-19]] for the cross-source synthesis.

## Reading order by question

| Question | Papers and the comparison that matters |
|---|---|
| Is the harness earning its cost? | [[sources/HarnessTax]] holds the model fixed across production harnesses. [[sources/Freehand]] changes how much the model decides and checks whether the result survives a change in model tier. |
| What does another worker buy? | [[sources/On the Science of Autonomous Research and Discovery I]] varies exploration and measures diversity. [[sources/Parallel Agent Teams]] compares independent workers, cooperating groups and one large team under a verifier. |
| Who actually decides and who can reverse a mistake? | [[sources/LangGraph Architecture Audit]] inspects code and deployment artifacts. [[sources/AI Agents Can Self-Govern]] gives peers enforceable remedies inside a constrained simulation. |
| Does the editor improve? | [[sources/Waiting for Gödel]] swaps editors on common targets. [[sources/Self-Improvement Memory]] varies retained edit history. [[sources/CoEvoBench]] changes the model and harness together. |
| Can a reader check the source? | [[sources/WikiTrace]] compares linked evidence with the same insights alone. [[sources/SoMem]] tests a writer that can reorganize ordinary documents. Price the construction pass. |
| Do repairs persist? | [[sources/Where Self-Evolving Memory Systems Lose Their Gains]] measures unchanged reruns and lost successes. [[sources/MemRSI]] evaluates a trained manager and a mutable harness. Separate the components before assigning credit. |
| What survives a context or instruction change? | [[sources/Letting Models Manage Their Own Context]] changes the compaction policy. [[sources/I Told You Not To]] measures executed violations. [[sources/Safe Personal RSI]] tests updates before admission. |
| What did review actually measure? | [[sources/AutoRefine]] measures agreement with changing workflow outcomes. [[sources/How Much Do Coding Agents Over-Edit]] tests patch necessity by reversing individual blocks. Neither test replaces independent judgment about intent. |
| What is the cost of branching? | [[sources/TimeTravelContainer]] separates copying a live tool state from completing the workload. |

## Discovery record

| DAIR issue | Selected | Where to start |
|---|---:|---|
| [November 9–15](https://academy.dair.ai/papers/week/2026-11-09-november-15) | 3 | [[sources/SoMem]], [[sources/WikiTrace]], [[sources/AutoRefine]] |
| [November 16–22](https://academy.dair.ai/papers/week/2026-11-16-november-22) | 2 | [[sources/Safe Personal RSI]], [[sources/Self-Improvement Memory]] |
| [November 23–29](https://academy.dair.ai/papers/week/2026-11-23-november-29) | 4 | [[sources/How Much Do Coding Agents Over-Edit]], [[sources/Letting Models Manage Their Own Context]], [[sources/TimeTravelContainer]], [[sources/CoEvoBench]] |
| [November 30–December 6](https://academy.dair.ai/papers/week/2026-11-30-december-6) | 4 | [[sources/Freehand]], [[sources/Where Self-Evolving Memory Systems Lose Their Gains]], [[sources/MemRSI]], [[sources/Parallel Agent Teams]] |
| [December 7–13](https://academy.dair.ai/papers/week/2026-12-07-december-13) | 6 | [[sources/On the Science of Autonomous Research and Discovery I]], [[sources/I Told You Not To]], [[sources/AI Agents Can Self-Govern]], [[sources/LangGraph Architecture Audit]], [[sources/HarnessTax]], [[sources/Waiting for Gödel]] |

Both AutoRefine and Parallel Agent Teams first appeared on arXiv on November 6. Their later inclusion here reflects discovery and review timing. [[sources/I Told You Not To]] uses the December 16 revision published after the weekly listing.

The [[maps/Frontier Reading Queue]] keeps six earlier leads and adds three questions on compute, harness costs and skill reuse. The [[reports/DAIR Paper Review - 2026-11-09|November guide]] preserves the status at that time.
