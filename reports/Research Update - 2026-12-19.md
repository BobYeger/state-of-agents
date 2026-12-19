---
title: "State of Agents Research Update — December 19, 2026"
aliases: ["December 2026 Research Update"]
tags: [research-update, multi-agent, harness, memory, evaluation, code-factories]
created: 2026-12-19
updated: 2026-12-19
---

# State of Agents Research Update — December 19, 2026

**What should we keep after a model upgrade?** Retest how agents divide work, which instructions they need and what they carry into later tasks. Preserve independent controls over permissions, evaluation and release. The strongest new evidence explains why a change can save hours, spend more money and leave final quality unchanged.

This review adds **19 papers and 12 institutional articles** to the [[reports/Research Update - 2026-11-09|November baseline]]. Use the [[maps/Claims Map|eight revised claims]] for design decisions and the [[reports/DAIR Paper Review - 2026-12-19|DAIR paper guide]] for the primary texts. The comparisons below are reported findings. The suggested tests are proposals for applying them.

## Agent teams

**When a deadline matters, measure time to a specified result.** In [[sources/Anthropic Evidence from Scaling Agents]], teams of 100 reached 95% of their own final score about ten times faster than teams of ten reached the same target. They used roughly 1.14 times the output tokens. At the halfway target, the time advantage was about fourfold and the output-token ratio was 2.5. These averages across 14 internal tests depend on the target. Input costs, tools and infrastructure remain outside that token comparison.

**When deciding whether workers should communicate, give them a credible independent alternative.** [[sources/METR November 2026 Capability Update]] found sharing most promising when feedback was fast and workers could build on checked results. When workers had to invent a proxy, a shared mistake could spread. [[sources/On the Science of Autonomous Research and Discovery I]] adds an important baseline. A single search that explores different approaches can be surprisingly competitive per unit of compute.

For a broad search, try independent small groups with a trusted selector, as in [[sources/Parallel Agent Teams]]. For a tightly coupled change, keep one owner and ask others to inspect specific risks. Record time, total cost and the quality of the selected answer in [[benchmarks/multi-agent benchmarks]]. Include integration failures.

## Harness design

[[sources/HarnessTax]] finds that repeated context can be expensive even at similar success rates. [[sources/Freehand]] reports that letting a stronger model choose its workflow can improve success, while lower-tier models benefited from first-party structure on one shared benchmark. [[sources/Anthropic Unhobbling Agent Harnesses]] shows how a seemingly prudent extra lookup can accumulate cost without a measured gain.

**Run a removal test.** Pin the model and workload. Remove one optional instruction, reviewer or mandatory delegation step. Keep authorization, isolation and the acceptance test unchanged. Include a failure that originally justified the step. Repeat on the smaller model if the system routes across tiers. [[sources/Claude Code Rethinking Best Practices]] and [[maps/Harness Design Playbook]] suggest what to check. [[maps/Harness Tracker]] separates documented defaults from benchmark configurations.

## Memory and self-improvement

Three observations resolve an apparent disagreement in the literature.

1. **Retaining experience can help.** In [[sources/Self-Improvement Memory]], nine of ten paired coding continuations benefited from the optimizer’s history. [[sources/WikiTrace]] found value in allowing a reader to verify lessons against original evidence. [[sources/SoMem]] shows how expensive building a linked memory can be.
2. **An accepted revision can still be noise.** In [[sources/Where Self-Evolving Memory Systems Lose Their Gains]], re-evaluating unchanged systems moved enough answers to put at least half of accepted single-step gains within the noise range. Recheck old answers after every revision.
3. **A better task solver may remain an ordinary editor.** [[sources/Waiting for Gödel]] compares editors on the same targets. Higher validation scores coexisted with inconsistent gains in editing ability. [[sources/CoEvoBench]] and [[sources/MemRSI]] show why changes to the model, harness and evaluation procedure need separate comparisons.

[[sources/Letting Models Manage Their Own Context]] tests a shorter timescale. A model may make better choices about which parts of an active session to compress even if nothing persists into a later task.

For a reusable skill or wiki, measure verified fixes, lost successes, construction cost and the number of later uses. For an optimizer, also compare editor versions on common targets. See [[benchmarks/agent memory benchmarks]] and [[methods/self-improving code loops]].

## Software delivery and review

[[sources/Claude Code Review Outcomes]] fills a gap in the [[sources/Claude Code Review at Agent Volume|October report]]. Across the covered repositories, merged reverts fell from 4.9 to 1.6 per thousand changes between June and October. The series omits fixes made by later commits. Several engineering practices changed at once.

An approval also leaves a question open. Could the reviewer identify the material design choice? In [[sources/OpenAI Human Oversight of AI Research]], researchers answered 51% of attempted questions correctly about decisions they had rated most important. The survey tested recall after the session. It could not establish what they understood at the time.

Use [[work by Matan Goldberg/Agentic Software Change Review]] to follow one change from the original request through the decision and its downstream consequences.

- **Before merge**, pin reviewer rules outside the candidate change ([[sources/Claude Code Verification Practice]]). Inspect the necessity of risky edits ([[sources/How Much Do Coding Agents Over-Edit]]) and retest judge behavior on both old and current work ([[sources/AutoRefine]]).
- **During rollout**, measure parity with representative traffic. In [[sources/Anthropic Messages API Rust Migration]], an early build passed roughly 98% of tests while matching only about a quarter of production inputs.
- **After release**, count incidents, corrective work and the user outcome. [[sources/Coding Agents and Social Science Productivity]] provides an instructive field comparison. Researchers offered access started 14% more empirical projects without a detectable increase in submitted or posted papers over six months.

The [[maps/Code Factory Playbook]] connects these checks to the review, release and monitoring stages.

## Authority and governance

[[sources/I Told You Not To]] observed policy violations even with the instruction in the model’s input. The tasks deliberately created conflicts. Use this result to test a boundary. Ordinary incident rates remain unknown. Separate authorized actions from useful advice and enforce scope at execution. [[sources/Safe Personal RSI]] tests both utility and risk after an instruction update.

[[sources/Anthropic Multi-Agent Governance]] describes shared quotas, rule growth and copied mistakes. [[sources/AI Agents Can Self-Govern]] shows how narrowly delegated peer authority can reverse bad contributions in a checkable proof library. Specify who owns each resource and who can reopen a decision. See [[concepts/agent teams]], [[operations/permissions]] and [[sources/Anthropic Building Strong Safety Evaluations]].

## Execution and measurement

A new worker may inherit a conversation, a filesystem, a live process or none of them. [[sources/LangGraph Architecture Audit]] explains why a count of graph nodes or containers does not tell us who makes decisions. [[sources/TimeTravelContainer]] measures how branching a live tool can avoid repeated initialization. [[sources/METR Hawk]] describes evaluation infrastructure that can observe model calls outside the task.

Consult [[maps/VM and Hosting Map]] for the execution boundaries and [[operations/agent evals]] for evidence collection. The hosting notes preserve their October documentation dates.

## Next experiments

| Decision | Minimum comparison | Evidence that would change the decision |
|---|---|---|
| Add collaboration | Single, independent parallel and communicating runs on the same work | The selected result improves at fixed spend or reaches the required target sooner at an acceptable cost. |
| Retain a harness step | Matched replay with and without the step on two model tiers | It prevents a specific regression or earns back its added cost. |
| Promote a memory edit | Unchanged rerun, candidate and later holdout with question-level history | Improvements exceed rerun noise and survive later edits without unacceptable losses. |
| Increase automated review | Compare like risk tiers with an independent audit and follow-up window | Reviewer understanding holds up and downstream failure rates stay within the owner’s stated limits. |

## Scope

The [[reports/DAIR Paper Review - 2026-12-19]] records the five weekly issues and the selected papers. The institutional review covers nine Anthropic articles, two METR articles and one OpenAI study through December 18. Documentation checks are dated separately on the relevant cards. This was a targeted primary-source review. Experiments were not independently reproduced. See [[maps/Frontier Reading Queue]] for pending work.
