# Long-Horizon Benchmarks

Long-horizon benchmarks measure tasks requiring many steps, tool calls, state transitions, or sustained work over time. The measurement problem is distinct from single-shot evaluation: at long horizons the binding constraints are persistence, error recovery, and memory rather than per-step competence, and individual task suites saturate quickly enough that the durable object of measurement is the trend line, not any one leaderboard.

## The METR Time-Horizon Methodology

The reference approach fits a curve instead of reporting a score: the 50%-task-completion time horizon is the human task duration at which a model succeeds half the time, fit across human-baselined task suites.

- [[sources/METR Measuring Long Task Completion]] introduced the metric and estimated roughly seven months per doubling over the original period beginning in 2019.
- [[sources/METR Time Horizon 1.1]] expanded the suite to 228 tasks and migrated to [[sources/Inspect Framework]]. Doubling estimates were roughly 131 days from 2023 and 89 days from 2024. Claude Opus 4.5 had a 320-minute estimate with a 170–729 minute interval. Only five of 31 long tasks had measured human durations.
- [[sources/METR November 2026 Capability Update]] estimates a doubling time near 3.6 months on TH1.1 and TH2 combined. Adding harder tasks changes the fitted horizon even for the same model. Compare levels on a common suite and record any changes in thresholds and human baselines.

Keep transcript inspection separate from the fitted trend. [[sources/METR Frontier Risk Report 2026]] found evidence of cheating on review in at least 16% of successful runs on tasks longer than eight hours in its setting. See [[concepts/evaluator reliability]].

## Task Suites

| Suite | Horizon shape | What it isolates |
|---|---|---|
| [[sources/TheAgentCompany]] | Multi-checkpoint professional workflows across websites, code, and coworker communication | The gap between simple-task competence and full workflow completion |
| [[sources/Terminal-Bench]] | Hard multi-step terminal tasks graded by final container state | Sustained environment manipulation; its 2.1 release showed long-horizon task suites decay and need continuous validation |
| The SWE-bench line (see [[benchmarks/coding agent benchmarks]]) | Repository issues through to passing held-out tests; [[sources/SWE-bench Pro]] extends to deliberately long-horizon tasks with frontier launch scores below 25% | Long-horizon coding specifically, with the contamination and grading caveats documented in that note |
| [[sources/LoopsBench]] | 112 coding tasks represented as dependency DAGs over more than 5,300 separately testable units | Sustained development flow: prerequisite-aware planning, ready-frontier progress, outer continuation, and regression across already completed units |
| [[sources/LongMemEval]] | Question answering over long multi-session chat histories | The memory axis: overall accuracy drops ~30% when memorizing information across sustained interactions, tested along information extraction, multi-session reasoning, temporal reasoning, knowledge updates, and abstention |
| [[sources/PaperBench]], [[sources/MLR-Bench]] | Research replication and open-ended ML research | Multi-day expert work graded by rubric |
| [[sources/BrowseComp]], [[sources/OpenAI Deep Research System Card]] | Extended browsing and research sessions | Long-horizon information seeking |

## Reading Long-Horizon Scores

- Average success rates overstate deployability at long horizons; the pass^k reliability bound from [[sources/Tau-Bench]] falls much faster with task length than pass@1 suggests ([[operations/agent evals]] covers the reporting discipline).
- Run-to-run variance grows with trajectory length — [[sources/On Randomness in Agentic Evals]] shows trajectories diverge within the first few percent of tokens and cascade into different solution strategies, so long-horizon comparisons need more runs, not fewer.
- What the agent system does between steps matters as much as the model: the harness patterns for surviving long horizons live in [[concepts/long-horizon agents]] and [[operations/durable sessions]].

## Related

- [[concepts/long-horizon agents]]
- [[operations/durable sessions]]
- [[benchmarks/agent evaluation]]
- [[benchmarks/coding agent benchmarks]]
- [[concepts/evaluator reliability]]
- [[operations/agent evals]]
- [[maps/Evaluation Map]]

## Related Sources

- [[sources/Google AI Co-Scientist Article|Accelerating scientific breakthroughs with an AI co-scientist]]
- [[sources/BrowseComp|BrowseComp: A Simple Yet Challenging Benchmark for Browsing Agents]]
- [[sources/BrowseSafe|BrowseSafe: Understanding and Preventing Prompt Injection Within AI Browser Agents]]
- [[sources/OpenAI Deep Research System Card|Deep research System Card]]
- [[sources/Evaluation and Benchmarking of LLM Agents - A Survey|Evaluation and Benchmarking of LLM Agents: A Survey]]
- [[sources/LongMemEval]]
- [[sources/LoopsBench]]
- [[sources/METR Frontier Risk Report 2026]]
- [[sources/METR Measuring Long Task Completion]]
- [[sources/METR Time Horizon 1.1]]
- [[sources/MLR-Bench|MLR-Bench: Evaluating AI Agents on Open-Ended Machine Learning Research]]
- [[sources/OWL|OWL: Optimized Workforce Learning for General Multi-Agent Assistance in Real-World Task Automation]]
- [[sources/PaperBench|PaperBench: Evaluating AI's Ability to Replicate AI Research]]
- [[sources/Cursor Multi-Agent Kernels|Speeding up GPU kernels by 38% with a multi-agent system]]
- [[sources/Terminal-Bench]]
- [[sources/TheAgentCompany|TheAgentCompany: Benchmarking LLM Agents on Consequential Real World Tasks]]
