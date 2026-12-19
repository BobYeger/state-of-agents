---
title: "VM and Hosting Map"
created: 2026-10-12
updated: 2026-12-19
tags:
  - infrastructure
  - virtualization
---

# VM and Hosting Map

The machine layer beneath an agent: where execution lives, what isolates it, how it is reached, and how it survives replacement. This research covers public cloud, rented dedicated servers, home servers, local Macs, and hosts in different homes.

## Reading Path

1. [[operations/agent compute hosting]] — choose a hosting pattern around workload and ownership.
2. [[operations/VM isolation architecture]] — distinguish full VMs, microVMs, containers, and sandboxed runtimes.
3. [[operations/agent execution substrates]] — place [[systems/Agent Substrate]] and [[systems/Google AX]] between hosting, sandbox lifecycle, and agent work.
4. [[operations/cloud VM hosting]] — compare AWS, Google Cloud, Azure, and a VPS baseline using documented constraints.
5. [[operations/self-hosted VM hosts]] — Proxmox, Incus, physical servers, and a practical multiple-home topology.
6. [[operations/VM security and networking]] — administration, workload access, credentials, and private connectivity.
7. [[operations/VM lifecycle and recovery]] — images, bootstrap, restart, durable work, backup, and relocation.

## Evidence Standard

Reviewed on **2026-10-12**. Source cards linked from the operation notes use official technical documentation, upstream maintainer documentation, and NIST publication records. Provider feature statements are vendor documentation, not independent comparative performance results. Architecture recommendations are marked as synthesis. Living documentation has access dates; absent publication dates remain unknown.

This is a decision guide, not a price ranking. Exact configurations still require regional availability, current quotes, tool compatibility, and workload measurements. GPU/model-serving economics, confidential-computing guarantees, and production measurements across these hosts remain follow-up research areas.

## Related evaluation research

[[operations/agent execution substrates]] compares a fresh workspace, provider snapshots and live session forks. [[sources/TimeTravelContainer]] measures branching cost in two design tools. [[sources/METR Hawk]] describes instrumentation outside the task. These December additions concern execution and measurement. Provider-specific documentation above retains its October review date.

## Connections

- [[maps/Production Infrastructure Map]]
- [[operations/agent infrastructure]]
- [[operations/sandboxes]]
- [[operations/durable sessions]]
- [[operations/cost control]]
