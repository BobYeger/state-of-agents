# Runtime Routing

Runtime selection of models, agents, tools, collaboration modes, and execution paths based on task state, budget, and risk.

Routing matters because fixed agent teams are often wasteful or brittle. A runtime router can choose whether to use a single agent or a team, which model should handle each role, which tools should be exposed, and when to drop or add agents as evidence accumulates.

For long-horizon and multi-agent systems, cost is part of correctness. A design that only succeeds by spawning too many agents, repeating searches, or running unbounded retries may be operationally unusable even if it occasionally reaches the right answer.

## Routing Targets

- Model choice by role, task difficulty, latency, and cost.
- Agent participation: add, remove, or silence agents at runtime.
- Topology choice: star, chain, tree, graph, blackboard, or supervisor-mediated.
- Risk path: route sensitive actions through stricter confirmation or sandboxing.

## Research Lineage and Decision Boundaries

[[sources/FrugalGPT]] (2023) learns escalation after inspecting an answer; [[sources/RouteLLM]] (2024) learns model selection before generation. These establish conditional allocation as a research problem before later advisor APIs. They are conceptual antecedents, not evidence of a product's development history.

Routing, escalation, [[concepts/advisor agents|advice]], and delegation change different things. A router selects the answerer, a cascade replaces an insufficient answer, an advisor informs an executor that continues, and a worker completes an assigned subtask. An independently activated [[concepts/background agents|observer]] can flag a need for intervention even when the actor never requests help. Measure each contract against its own alternative rather than counting every additional model call as collaboration.

Query-level benchmark gains do not establish the best route inside an agent trajectory. Test the state used for routing, available evidence, consultation timing, and the downstream result; an initially cheap route can become expensive after repeated recovery. Include missed escalations and unnecessary consultations in the quality–cost comparison.

[[sources/AgentBaton]] adds learned handoff timing within a task. Evaluate the complete handoff cost: its reported API savings assign zero cost to local inference.

## Improvement Claim

Routing improves agent systems by making participation conditional. Instead of every agent speaking every round, the runtime chooses who acts, which model is worth using, when to escalate, and when to stop.

Role-aware routing is stronger than a flat difficulty router. [[sources/Think Big Search Small]] finds that hierarchical search benefits much more from scaling the delegator than the executor, [[sources/Claude Advisor Tool]] exposes the corresponding production pattern, and [[sources/Cursor Agent Swarm Model Economics]] reports similar quality with large spend differences across planner/worker mixes. A cheaper executor can call a stronger advisor or receive a frontier-produced task contract at planning, risk, or completion checkpoints. The important control is call timing — forcing a consult before the executor has gathered relevant context can erase the benefit.

## Compare a routing decision with a fixed model

[[sources/LangChain Harness Model Routing]] reports lower median cost per thread in a 973-thread experiment. Its merge-rate comparison was inconclusive. The router chose once at the start of a thread. Compare it with a mid-run handoff such as [[sources/AgentBaton]] only after including duplicated context, the cost of routing and the risk of a failed transfer. Define a tolerable loss in quality before claiming that a cheaper option is equivalent.

## Budget Controls

- Route easy tasks to cheaper models or single-agent paths.
- Cap subagents, tool calls, retry loops, and environment runtime.
- Use agent dropout or runtime supervision to stop redundant work.
- Make cost visible in traces next to accuracy, latency, and safety events.
- Match budget to task value instead of using one fixed agent team for everything.

## Related Sources

- [[sources/FrugalGPT]]
- [[sources/RouteLLM]]
- [[sources/AgentDropout|AgentDropout: Dynamic Agent Elimination for Token-Efficient and High-Performance LLM-Based Multi-Agent Collaboration]]
- [[sources/BAMAS|BAMAS: Structuring Budget-Aware Multi-Agent Systems]]
- [[sources/Graph-of-Agents|Graph-of-Agents: A Graph-based Framework for Multi-Agent LLM Collaboration]]
- [[sources/MasRouter|MasRouter: Learning to Route LLMs for Multi-Agent Systems]]
- [[sources/OpenRouter Fusion Beats Frontier]]
- [[sources/Stop Wasting Your Tokens|Stop Wasting Your Tokens: Towards Efficient Runtime Multi-Agent Systems]]
- [[sources/X-MAS|X-MAS: Towards Building Multi-Agent Systems with Heterogeneous LLMs]]
- [[sources/Think Big Search Small|Think Big, Search Small: Where Capacity Matters in Hierarchical Search Agents?]]
- [[sources/Claude Advisor Tool|Advisor tool]]
- [[sources/Cursor Agent Swarm Model Economics]]
