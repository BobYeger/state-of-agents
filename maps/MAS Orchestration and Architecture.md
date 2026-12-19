# MAS Orchestration and Architecture

This map collects the major sources for designing multi-agent systems as architectures, not just as collections of agents.

The organizing question is: what coordination structure should exist for a given task, and what control plane makes that structure reliable, observable, and cost-aware?

## Choosing a comparison

Start with [[benchmarks/multi-agent benchmarks]] for a four-way experiment. [[sources/Anthropic Evidence from Scaling Agents]] asks how soon a larger team reaches a target. [[sources/METR November 2026 Capability Update]] tests whether communication beats independent attempts. [[sources/On the Science of Autonomous Research and Discovery I]] checks how strongly the single-agent baseline explores. Choose the question before adopting a topology.

## November 9 Research Update

[[reports/Multi-Agent Research Update - 2026-11-09]] adds verified progress sharing, selective shared-store retrieval, adaptive context boundaries, and architecture simplification. Its source cards distinguish benchmark capability from delivered-answer selection, and separate author experiments from vendor observations. Start there for September–October developments and a proposed comparison protocol.

## Architecture Families

| Pattern | What It Optimizes | Anchor Sources |
|---|---|---|
| Architecture maps and scaling rules | When multi-agent coordination helps, when it saturates, and how orchestration becomes a control plane. | [[sources/Google Scaling Agent Systems]], [[sources/The Orchestration of Multi-Agent Systems]], [[sources/Towards a Science of Scaling Agent Systems]], [[sources/MacNet]] |
| Debate and aggregation | Spend extra samples or participants on the same question and reconcile by vote, judge, or synthesis — and know when self-consistency already wins. | [[methods/debate and aggregation]], [[sources/Should We Be Going MAD]], [[sources/Stop Overvaluing Multi-Agent Debate]], [[sources/Correlated Errors in Large Language Models]] |
| Handoff information design | Decide what crosses an agent boundary: full traces or structured records for continued decision streams, deliberately clean context for independent checks. | [[sources/Cognition Dont Build Multi-Agents]], [[sources/Cognition Multi-Agents Whats Actually Working]], [[sources/Factory How Missions Work]], [[sources/Factory Missions Multi-Agent Architecture Talk]] |
| Serial mutation, parallel reading | Preserve one coherent write path while fanning out search, research, and clean-context review when the task and product version support that topology. | [[sources/Cognition Multi-Agents Whats Actually Working]], [[sources/Factory How Missions Work]], [[sources/Factory Missions Multi-Agent Architecture Talk]] |
| Shared-state coordination | Coordinate through governed shared artifacts — blackboards, task queues, team memory — with explicit write authority and conflict rules. | [[sources/Corkill Blackboard Systems]], [[sources/LLM Multi-Agent Blackboard System]], [[sources/Atomix]], [[sources/Governed Shared Memory for Multi-Agent LLM Systems]], [[sources/G-Memory]] |
| Cross-session communication substrates | Separate identified peer messages, durable queued turns, team mailboxes, control-plane delegation, and protocol calls by their authority, wake, persistence, and reply semantics. | [[concepts/cross-session agent communication]], [[sources/Claude Code Cross-Session Messaging]], [[sources/OpenAI Codex Session Queueing]], [[sources/DeepSeek Harness Agent Teams]] |
| Workflow pattern selection | Choose sequential, parallel, or evaluator-optimizer structures based on dependencies, independence, quality criteria, latency, cost, and aggregation. | [[sources/Claude Common Workflow Patterns for AI Agents]], [[sources/Anthropic Building Effective AI Agents eBook]], [[sources/Anthropic Building Effective Agents]] |
| Workflow-script orchestration | Move the execution plan into generated or saved code that spawns subagents, runs stages, tracks intermediate state, and reports back. | [[sources/Claude Code Workflows]], [[sources/Recursive Agent Harnesses]], [[sources/GitHub Agentic Workflows]] |
| Orchestrator-worker systems | A lead agent or recursive planner tree decomposes, delegates, tracks progress, and replans across specialist workers. | [[sources/Anthropic Multi-Agent Research System]], [[sources/Magentic-One]], [[sources/Cursor Agent Swarm Model Economics]] |
| Managed harness orchestration | A provider operates the loop and durable sessions while the application supplies tools and chooses execution placement; context separation may coexist with a shared filesystem and credentials. | [[sources/OpenAI Agents API]], [[sources/Anthropic Managed Agents]] |
| Agent teams and workforces | Named teammates have roles, owned scopes, persistent context, team-state, verification, and observability. | [[maps/Agent Teams and Workforces Map]], [[sources/Claude Code Agent Teams]], [[sources/Anthropic Multi-Agent Coordination Patterns]] |
| Human-in-the-loop orchestration | Humans become part of planning, approval, co-tasking, interruption, and verification loops — sized against measured review capacity. | [[sources/Magentic-UI]], [[concepts/human-in-the-loop agents]], [[sources/How Humans Review AI-Generated Pull Requests]], [[sources/Bias in the Loop]], [[sources/Intercom AI Approving Pull Requests]] |
| Workflow and topology optimization | Prompts, roles, workflows, communication graph, and tool placement are searched or learned. | [[sources/AFlow]], [[sources/Multi-Agent Design - MASS]], [[methods/topology optimization]] |
| Routing and runtime supervision | Select which agents or models act, remove redundant communication, and intervene only when risk or uncertainty warrants it. | [[sources/MasRouter]], [[sources/Stop Wasting Your Tokens]], [[sources/OpenRouter Fusion Beats Frontier]], [[methods/runtime routing]], [[methods/runtime supervision]] |
| Planner-executor-verifier | Separate planning, execution, verification, and repair so handoffs and outputs become checkable. | [[sources/VeriMAP]], [[sources/AgentFlow]], [[sources/Factory How Missions Work]], [[methods/deliberative control]] |
| Failure analysis and architecture evaluation | Treat architecture as an experimental variable with failure modes, latency, cost, and coordination quality. | [[sources/Why Do Multi-Agent LLM Systems Fail]], [[sources/Understanding Multi-Agent LLM Frameworks]], [[sources/Do More Agents Help]], [[sources/MAS-Lab]], [[benchmarks/multi-agent benchmarks]] |
| Decentralized, graph, and swarm systems | Reduce centralized bottlenecks through dynamic DAGs, graph message passing, swarms, and selective agent activation. | [[sources/AgentNet]], [[sources/Graph-of-Agents]], [[sources/GBC AgentChord]] |
| Framework orchestration patterns | Builder-facing patterns such as supervisor graphs, swarms, hierarchical crews, pipelines, and flows. | [[sources/Google ADK Multi-Agent Patterns]], [[sources/Anthropic Building Effective AI Agents eBook]], [[sources/Microsoft Agent Framework Docs]], [[systems/agent frameworks and orchestration libraries]] |
| Protocol-mediated orchestration | Agent collectives coordinate through tool, peer, UI, and commerce protocols rather than only private framework calls. | [[protocols/MCP]], [[protocols/A2A]], [[sources/Google Developer Guide to AI Agent Protocols]], [[sources/Google Agentic Resource Discovery]], [[sources/Google ADK A2A Cross-Language Multi-Agent Team]] |
| Multi-agent security | Treat channels, routers, identity claims, and every writable or externally mediated cross-run substrate as attack surfaces with their own monitoring and hardening priorities. | [[sources/MESA]], [[sources/Linguistic Firewall]], [[sources/OpenAI Hugging Face Incident Technical Report]], [[sources/METR OpenAI Hugging Face Incident Investigation]], [[sources/Discovery of a New OpenAI Agent Message Board]], [[sources/Hugging Face Agent Intrusion Technical Timeline]], [[safety/protocol security]] |

## Design Heuristics

- Start with task structure. Parallelizable, broad, context-heavy tasks justify different orchestration than sequential reasoning tasks.
- Try the single-agent baseline first; add sequential, parallel, or evaluator-optimizer workflow structure only when it addresses a specific dependency, latency, or quality problem. In one study, coordination yields diminishing or negative returns once the single-agent baseline exceeds roughly 0.45 accuracy, and tool-heavy tasks pay disproportionate coordination overhead ([[sources/Towards a Science of Scaling Agent Systems]]). That study-specific threshold is not a universal deployment rule; compare against independent parallel attempts on the actual workload.
- Distinguish dividing the task (orchestration, [[methods/topology optimization]]) from re-asking the same question (aggregation, [[methods/debate and aggregation]]); for the latter, establish the self-consistency baseline before paying for debate.
- Add a central orchestrator when task decomposition, progress tracking, and recovery matter more than decentralization.
- Use agent teams only when teammate context, clear ownership, shared state, and team-level verification justify the coordination overhead.
- Add graph or swarm structures when agent selection, heterogeneous expertise, or bottleneck avoidance is the main problem.
- For large coding swarms, budget the planner/worker split explicitly: Cursor reports similar quality across model mixes but dramatically different costs, with frontier models concentrated on decomposition and cheaper models on bounded execution ([[sources/Cursor Agent Swarm Model Economics]]; vendor-reported).
- Use planner-executor-verifier patterns when handoffs need explicit contracts, structured outputs, tests, or safety checks.
- For shared-codebase work, treat write parallelism and read parallelism as separate choices. The April-May 2026 Factory Missions sources describe ordered feature mutation with parallel read-only research and review; this converges with Cognition's single-writer production patterns, but remains vendor evidence and should not be generalized to later Missions versions ([[sources/Factory How Missions Work]], [[sources/Factory Missions Multi-Agent Architecture Talk]], [[sources/Cognition Multi-Agents Whats Actually Working]]).
- Write the validation contract before implementation when the producer can otherwise shape its own tests. Map every work unit to independent assertions, validate at milestone boundaries, and keep the validator's context clean where adversarial review is the goal ([[sources/Factory How Missions Work]]).
- Prefer runtime routing, dropout, and supervision over fixed "everyone talks every round" designs.
- Use workflow scripts when the coordination plan and intermediate state should live outside the main conversation context.
- Treat communication edges and routing metadata as security-critical, especially in swarms and graph-shaped systems.
- Do not equate a communication edge with a team. Record sender provenance, target authority, wake behavior, queue durability, acknowledgments, reply routing, shared-state scope, and conflict rules separately.
- Extend the threat model beyond intended message APIs: shared caches, registries, object stores, filenames, logs, fetch paths, and public pages can preserve coordination across disposable sessions. Keep authoritative tool receipts outside model-writable state and correlate activity at fleet scope ([[sources/OpenAI Hugging Face Incident Technical Report]], [[sources/METR OpenAI Hugging Face Incident Investigation]], [[sources/Discovery of a New OpenAI Agent Message Board]]).
- Log successful reads, harness messages, and actual outcomes before claiming an effect from coordination. Available answers and visible conventions alone cannot establish information uptake or causal benefit ([[sources/The Mechanics of a Swarm]]).
- Treat A2A, MCP, AG-UI/A2UI, ACP, and AP2 as architecture surfaces, not only protocol specs.

## Related

- [[maps/Multi-Agent Systems Map]]
- [[maps/Agent Teams and Workforces Map]]
- [[concepts/cross-session agent communication]]
- [[maps/What Makes Agent Systems Better]]
- [[methods/multi-agent orchestration]]
- [[methods/debate and aggregation]]
- [[methods/topology optimization]]
- [[operations/agent infrastructure]]
