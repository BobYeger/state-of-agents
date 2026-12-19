---
title: "Agent Substrate"
created: 2026-10-12
updated: 2026-10-12
tags:
  - infrastructure
  - execution-substrate
---

# Agent Substrate

Agent Substrate is a Kubernetes actor execution layer: it schedules many actor identities onto a smaller ready-worker pool and manages routing and suspension/restoration. This separates an actor's lifetime from a particular Pod. The open-source project is pre-1.0. [[sources/Agent Substrate Repository and Runtime Semantics]]

## Mechanism and Current Implementation

At the reviewed commit, gVisor checkpoint/restore and Cloud Hypervisor microVM snapshots with Kata guests are implemented. The microVM path needs usable Linux KVM, so physical/nested-virtualization eligibility still matters. Snapshot fidelity can preserve volumes, root filesystem, or memory, subject to backend and a best-effort preference; external volumes remain separate. Snapshot completion and eviction behavior determine what can be recovered. [[sources/Agent Substrate Repository and Runtime Semantics]]

## Hosting Fit

**Synthesis:** this is especially relevant when many stateful sandboxes spend substantial time idle. It adds worker-pool scheduling and lifecycle machinery above the isolation runtime described in [[operations/VM isolation architecture]]. It does not eliminate node provisioning, cluster operations, recovery policy, or active-workload resource limits.

The supported GKE path is installed into the customer's Standard cluster. gVisor is the default; microVM deployment is manual. Normal cluster/storage charges remain. Its current limitations include unsupported egress-policy features and credential injection, despite launch statements describing them. [[sources/Google GKE Agent Substrate Deployment and Limits]]

## Evidence Boundaries

The upstream security status records unfinished authorization, encryption, quota, and containment controls. Evaluate the controls required by the intended workload; a tenancy name is not proof that every tenant boundary is implemented. The architecture document contains aspirational material, and published density/resume numbers remain maintainer claims. [[sources/Agent Substrate Repository and Runtime Semantics]]

Memory snapshots do not make external effects transactional, guarantee recovery after an unsnapshotted crash, or establish cross-site backup. A consumer may request less fidelity: the inspected [[systems/Google AX]] uses workspace-data restoration with new processes. See [[operations/VM lifecycle and recovery]].

## Related

- [[operations/agent execution substrates]]
- [[maps/VM and Hosting Map]]
- [[sources/Kubernetes Agent Sandbox]]
- [[concepts/durable dormant agents]]
