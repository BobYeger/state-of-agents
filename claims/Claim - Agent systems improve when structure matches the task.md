---
tags: [claims]
updated: 2026-12-19
---

# Match the architecture to the task

Choose the simplest arrangement that can both produce and **select** a good answer. Branching is promising when work can proceed independently and a reliable test can compare candidates. Keep strongly coupled decisions together when splitting the work would require workers to continually reconstruct each other’s state.

## How to choose

- **One changing artifact.** Keep a single writer or define an explicit integration step. [[sources/Passes Alone Fails Together]] shows why a patch can pass alone and fail in combination. The large difference between mined and constructed cases matters when estimating frequency.
- **Many checkable alternatives.** Try independent attempts and then several cooperating groups. [[sources/Parallel Agent Teams]] finds value in preserving diversity across groups when a verifier can choose the result. Count selection failures on tasks where that verifier is absent.
- **One tightly coupled reasoning path.** [[sources/Anthropic Folding Subagents into the Main Loop]] offers a production design example of folding specialist behavior into one loop and loading skills when needed. Measure the resulting context pressure and cost of handoffs.

Inspect actual decision points before assigning a label. [[sources/LangGraph Architecture Audit]] found that about two thirds of sampled projects were workflows or single-agent applications. Graph nodes and containers are poor substitutes for counting autonomous decision makers.

## The Design Rule

Task-contingent orchestration: choose the smallest structure that creates useful parallelism, independent context, specialization, or verification without adding unnecessary coordination cost. The cost side of the same decision is [[claims/Claim - Coordination is a cost the task must justify]].

## Supporting Sources

- [[sources/Towards a Science of Scaling Agent Systems]] is the quantitative anchor: across 260 configurations, relative performance against a single-agent baseline spans +80.8% (decomposable financial reasoning under centralized coordination) to -70.0% (sequential planning under independent agents), and a predictor built from coordination metrics selects the best architecture for 87% of held-out configurations — structure-task fit is measurable, not taste.
- [[sources/Do More Agents Help]] shows the fit has to be found, not assumed: fixed multi-agent workflows often trail matched single-agent setups under a normalized protocol, while runtime-generated workflows can help on harder tasks.
- [[sources/Anthropic Multi-Agent Research System]] is the clearest production case for broad research tasks where subagents get separate context windows and tool-heavy search paths.
- [[sources/Anthropic Building Effective AI Agents eBook]] gives enterprise decision guidance for choosing single-agent, workflow, hierarchical multi-agent, or collaborative multi-agent architectures based on task breadth, dependencies, risk, budget, and auditability.
- [[sources/Claude Common Workflow Patterns for AI Agents]] gives the production heuristic for matching workflow structure to task shape: sequential for dependencies, parallel for independent subtasks, evaluator-optimizer for measurable quality improvement.
- [[sources/Google Scaling Agent Systems]] frames scaling as a scientific question about when coordination helps versus when it adds overhead.
- [[sources/Multi-Agent Collaboration Mechanisms - A Survey of LLMs]] gives the taxonomy: actors, structures, strategies, cooperation/competition, and coordination protocols.
- [[sources/Multi-Agent Design - MASS]] shows prompts and topologies jointly determine MAS quality.
- [[sources/MultiAgentBench]] treats coordination protocol and topology as measured variables.
- [[sources/Understanding Multi-Agent LLM Frameworks]] shows framework architecture can strongly affect latency, planning accuracy, and coordination success.
- [[sources/The Orchestration of Multi-Agent Systems]] frames orchestration as the control plane that makes agent collectives coherent, auditable, and policy-compliant.
- [[sources/Magentic-One]] is a concrete orchestrator-worker architecture where the lead agent plans, tracks progress, delegates, and replans.
- [[sources/Google ADK Multi-Agent Patterns]] is practical evidence for pipelines, routing, delegation, and human-in-loop patterns.
- [[sources/OpenRouter Fusion Beats Frontier]] is product evidence for task-fit model panels: deep-research synthesis benefits from parallel model diversity and a judge/synthesizer, while simpler coding remains better served by selective use.
- [[sources/Plan-Then-Execute]] and [[sources/VeriMAP]] show that explicit planner-executor or planner-executor-verifier structure helps when tasks benefit from plan review, structured subtask I/O, or verification.
- [[sources/Cursor Agent Swarm Model Economics]] reports that recursive planner/worker context separation and role-specific model routing improved a large coding swarm's reported outcomes, while also showing that the result depends on a substantial coordination substrate.

## Design Implications

- Start from task structure, not team size.
- Prefer single-agent or workflow patterns when decomposition is weak.
- Use multi-agent structures when agents can own distinct context, tools, subtasks, or review roles.
- Make the communication pattern explicit enough to evaluate.

## Related

- [[claims/Claim - Coordination is a cost the task must justify]]
- [[maps/What Makes Agent Systems Better]]
- [[maps/MAS Orchestration and Architecture]]
- [[methods/multi-agent orchestration]]
- [[methods/deliberative control]]
- [[methods/topology optimization]]
- [[concepts/multi-agent systems]]
