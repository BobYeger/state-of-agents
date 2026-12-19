# State of AI Agents Knowledge Base

This vault tracks frontier AI agent research and practice, with emphasis on multi-agent systems, long-horizon tasks, protocol interoperability, production infrastructure, evaluation, and safety.

## Start Here

- **What changed?** [[reports/Research Update - 2026-12-19|December 19 research update]] covers team scaling, harness cost, retained learning, human oversight and execution. The [[reports/DAIR Paper Review - 2026-12-19|DAIR guide]] links the 19 selected papers. The [[reports/Research Update - 2026-11-09|November review]] preserves the earlier findings.
- **What should I build?** [[maps/Claims Map]] gives eight decisions and tests. [[maps/What Makes Agent Systems Better]] connects them to implementation choices.
- **What can I compare?** [[maps/Research Map]] covers the evidence, [[maps/Systems Map]] covers implementations and [[maps/Frontier Reading Queue]] lists open research questions.
- **Original work** — [[work by Matan Goldberg/Work by Matan Goldberg]] includes [[work by Matan Goldberg/Agentic Software Change Review]], a design for reviewing agent-authored changes from original intent through approval.

## Entry Points by Goal

- **Evaluating a change** — [[maps/Evaluation Map]] connects task selection, independent grading and deployment outcomes. For release decisions, use [[maps/Code Factory Playbook]] and [[operations/release engineering]].
- **Hosting agent execution on cloud, servers, or across homes** — [[maps/VM and Hosting Map]] connects VM/container boundaries, execution substrates (including [[systems/Agent Substrate]] and [[systems/Google AX]]), provider constraints, private networking, and recovery. Start with [[operations/agent compute hosting]] for deployment choices.
- **Choosing what to build versus reuse** — [[methods/agent runtime selection]] compares products, managed APIs, embedded harnesses, frameworks, and custom loops by control ownership and evaluation.
- **Understanding personal assistant agents** — [[systems/personal assistant agents]] compares Dots, Grok Bot, Instinct, and Muse; [[concepts/persistent personal agents]] connects their continuing responsibilities to earlier research.
- **Understanding core capabilities and their research roots** — start at [[maps/Agent Capability Research Lineage]] for papers, research blogs, current implementations, and open questions about loops, tools, advisors, background work, and learning.
- **Designing a harness for agent work** — start at [[maps/Harness Design Playbook]] for the decision path (architecture choice, the eighteen harness questions, verification and failure-mode design), and [[maps/Harness Tracker]] for the inventory of shipped harnesses to compare against.
- **Designing multi-agent teams and communication** — start at [[maps/MAS Orchestration and Architecture]] for topology and task-fit choices, [[maps/Agent Teams and Workforces Map]] for concrete team shapes, and [[reports/Multi Agent Report]] for the evidence synthesis, including cross-session channels and shared-state boundaries.
- **Designing memory and context** — start at [[maps/Context Management Map]] for the architecture, [[reports/Agent Memory Report]] for the full evidence synthesis, and [[reports/Agent Memory Technical Brief]] for the implementation-oriented schema and evaluation guidance.
- **Building systems that improve themselves** — start at [[maps/Self-Improving Systems Map]] for the synthesis notes and the canonical reading order over the evidence, and [[maps/Code Factory Playbook]] for the organization-level lifecycle with the maturity of evidence marked per stage.

Project metadata and private working artifacts are kept outside the public knowledge graph. This repository contains the public vault, the source notes, and the raw source archive needed to inspect the evidence trail.

## Operating Model

- Source notes are compact evidence cards with dates, citations, summaries, and links to synthesis notes.
- Archived source material lives under `raw/` and is excluded from the graph view. Cards also link to primary sources when there is no local copy.
- Maps are navigation pages, not source registries.
- Durable connections should live in concepts, systems, methods, protocols, benchmarks, safety, operations, and claims.
- Promotional or product-only pages are included only when they expose useful architecture, harness, protocol, evaluation, safety, or operational details.

## Core Areas

- [[concepts/agent loop]]
- [[concepts/dynamic tool discovery]]
- [[concepts/advisor agents]]
- [[concepts/background agents]]
- [[concepts/event-driven agents]]
- [[concepts/agentic systems]]
- [[concepts/multi-agent systems]]
- [[concepts/agent teams]]
- [[concepts/cross-session agent communication]]
- [[concepts/long-horizon agents]]
- [[concepts/tool use]]
- [[concepts/context engineering]]
- [[concepts/context compaction]]
- [[concepts/LLM-maintained knowledge bases]]
- [[protocols/agent protocols]]
- [[benchmarks/agent evaluation]]
- [[safety/agent safety and security]]
- [[operations/agent infrastructure]]
- [[maps/Agent Teams and Workforces Map]]
- [[maps/Context Management Map]]
