# Multi-Agent Benchmarks

Benchmarks for collaboration, competition, negotiation, social simulation, and coordination among multiple agents.

Multi-agent benchmarks should measure more than task success. The frontier questions are whether agents coordinate efficiently, avoid redundant work, recover from bad messages, terminate correctly, resist adversarial participants, and handle topology or role changes.

## Compare time, spend and selection

A team can reach a target faster without producing a better final answer. Pick a target that matters to the user before the run. Record its first verified completion time, the fraction that never reach it and the result actually delivered at the deadline.

| Arm | Keep comparable | Question |
|---|---|---|
| Tuned single agent with restart options | Model, tools, task distribution and scorer | Is the baseline exploring alternatives? [[sources/On the Science of Autonomous Research and Discovery I]] |
| Independent attempts with a real selector | Total budget including selection | What can parallel search buy without communication? [[sources/METR November 2026 Capability Update]] |
| Communicating team | Same budget, shared-state rules recorded | Does sharing validated partial work beat independent attempts? [[sources/Scaling Discovery through Test-Time Communication]] |
| Independent small teams | Same overall budget, different group sizes | Can several groups retain useful diversity? [[sources/Parallel Agent Teams]] |

Run a second comparison with a common deadline. Plot time against **total spend to reach the same quality**, including setup, retries, tool cost and selection. [[sources/Anthropic Evidence from Scaling Agents]] shows why early and late targets can lead to different decisions. An oracle’s best candidate gives an upper bound. Also report the gap between that candidate and the chosen submission.

For code, run the merged artifact. [[sources/AsynCodeBench]] scores when dependencies are satisfied at logical checkpoints. [[sources/Passes Alone Fails Together]] isolates failures introduced by combining otherwise passing patches. Neither measure substitutes for elapsed time.

## November 2026 Evaluation Additions

[[reports/Multi-Agent Research Update - 2026-11-09]] documents the earlier comparison protocol. Record the scorer's unit explicitly: an individually correct candidate, best-of-team availability, selected final answer, merged artifact, or complete user task. These are different estimands.

| Evaluation concern | New source to inspect |
|---|---|
| Communication versus independent search | [[sources/Scaling Discovery through Test-Time Communication]] |
| Shared versus private memory; final-selection gap | [[sources/ScaleMAS]] |
| Graph, role placement, and input allocation | [[sources/OpenDGO]] |
| Context partitioning and recursion | [[sources/SAIGE]] |
| Runtime selection versus extra control layers | [[sources/Runtime Agent Coordination for AI Scientists]] |

Include actual spending, latency, errors, and a task distribution held out from architecture selection. Keep false positives visible when evaluating coverage or discovery.

## Evaluation Dimensions

- Collaboration quality and division of labor.
- Competition, negotiation, and strategic behavior.
- Topology sensitivity: star, chain, tree, graph, blackboard, or supervisor.
- Failure modes: specification errors, inter-agent misalignment, verification failures, and termination failures.
- Security and robustness under compromised, contradictory, or colluding agents.

[[sources/Buzz Repository]] provides a benchmark-design artifact without a benchmark result. Harbor Buzz Orchestra records the roster, endpoint/model labels, prompt hashes, generation controls, prices, and timeout; isolates trials; and preserves event and agent logs. Persona prompts specify scoped work and cross-worker verification, while the runtime gates only liveness and orchestrator-authored completion. As of the audited 2026-08-02 snapshot it publishes no score, single-agent baseline, pass rate, or cost result; ATIF and token/cost result plumbing remain incomplete. Treat it as methodology awaiting results.

## Related

- [[concepts/multi-agent systems]]
- [[methods/deliberative control]]
- [[methods/multi-agent orchestration]]

## Related Sources

- [[sources/A2ASecBench|A2ASecBench: A Protocol-Aware Security Benchmark for Agent-to-Agent Multi-Agent Systems]]
- [[sources/MultiAgentBench|MultiAgentBench: Evaluating the Collaboration and Competition of LLM agents]]
- [[sources/Magentic-One|Magentic-One: A Generalist Multi-Agent System for Solving Complex Tasks]]
- [[sources/PEAR|PEAR: Planner-Executor Agent Robustness Benchmark]]
- [[sources/TAMAS|TAMAS: Benchmarking Adversarial Risks in Multi-Agent LLM Systems]]
- [[sources/Understanding Multi-Agent LLM Frameworks|Understanding Multi-Agent LLM Frameworks: A Unified Benchmark and Experimental Analysis]]
- [[sources/Why Do Multi-Agent LLM Systems Fail|Why Do Multi-Agent LLM Systems Fail?]]
- [[sources/Buzz Repository]]
