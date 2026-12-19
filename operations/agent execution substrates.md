---
title: "Agent Execution Substrates"
created: 2026-10-12
updated: 2026-12-19
tags:
  - infrastructure
  - execution-substrate
---

# Agent Execution Substrates

Execution substrates turn available machines and isolation runtimes into addressable environments that can be scheduled, activated, suspended, and replaced. The generic category and the specific [[systems/Agent Substrate]] project should remain distinct.

## Layer Ownership

This decomposition is **architecture synthesis**:

| Layer | Owns | Examples in this vault |
|---|---|---|
| Physical/cloud host | CPU, memory, disks, node reachability | [[operations/cloud VM hosting]], [[operations/self-hosted VM hosts]] |
| Isolation runtime | Guest/kernel boundary and exposed interfaces | [[operations/VM isolation architecture]] |
| Execution substrate | Sandbox identity, placement, lifecycle, routing | [[systems/Agent Substrate]], [[sources/Kubernetes Agent Sandbox]] |
| Task orchestrator | Work admission, environment definitions, task records | [[systems/Google AX]] |
| Agent harness/application | Model/tool loop, useful completion, effect handling | [[operations/agent harnesses]], [[operations/harness fault tolerance]] |

A product can own several layers, but the responsibilities still need explicit coverage. Kubernetes runs worker infrastructure; a substrate can manage actor lifetimes over it; an orchestrator can assign agent work to those actors. None of those transitions automatically supplies business-outcome verification.

## What to Compare

For a candidate substrate, record its actual runtime/backend, workload compatibility, worker-sharing boundary, snapshot fidelity, external-storage exclusions, eviction behavior, routing/access controls, observability, and tested upgrade pairing. Distinguish a dormant actor's retained identity from its active CPU/RAM allocation.

The current Agent Substrate implementation illustrates why source depth matters: implemented backend code, security-status tables, and deployment limits qualify broader architecture/launch descriptions. AX illustrates a separate consumer choice: a substrate may support memory snapshots while a task layer requests workspace-data restoration. See the linked system notes for version-pinned evidence.

## What state does a branch inherit?

| Mechanism | What the second attempt receives | What to measure |
|---|---|---|
| Fresh workspace or worktree | Files at a known revision | Startup time, isolation of writes and reset fidelity |
| Provider snapshot or fork | The subset of machine state the provider preserves | Recovery after failure, storage and provider-specific limits. [[sources/Factory OpenCompute]] separates optional capabilities from core lifecycle operations. |
| Live session fork | An initialized tool state shared until a branch writes | Peak memory as branches diverge and total time across the actual workload. [[sources/TimeTravelContainer]] measures this on two design tools. |

A logical agent, a process and an isolated environment can have different lifetimes and counts, as [[sources/LangGraph Architecture Audit]] illustrates. Record ownership of external services and side effects separately. [[sources/METR Hawk]] gives an example of instrumentation that lives outside the task.

## Hosting Consequences

**Synthesis:** evaluate the machine and runtime first, then the substrate's dependencies. A microVM-based worker still needs KVM/nesting; a Kubernetes-native platform still needs a cluster, storage, identities, networking, and an operations plan. Suspended actors can reduce occupied resources without eliminating the cost of an allocated worker fleet.

For multiple homes, independent sites with private connectivity and offsite recovery remain a different design from one shared scheduling/control-plane failure domain. A single-node prototype may teach the APIs but does not demonstrate distributed availability. Measure workload density and restoration behavior before adopting published fleet-scale claims.

## Related

- [[maps/VM and Hosting Map]]
- [[operations/agent infrastructure]]
- [[operations/VM lifecycle and recovery]]
- [[operations/VM security and networking]]
