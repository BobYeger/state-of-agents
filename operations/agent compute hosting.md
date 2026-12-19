---
title: "Agent Compute Hosting"
aliases:
  - "Agent hosting environments"
created: 2026-10-12
updated: 2026-10-12
tags:
  - infrastructure
  - virtualization
---

# Agent Compute Hosting

An agent needs an execution home for its process, tools, browser, files, and network access. That machine can be different from the service running model inference. Using a remote model API does not require a GPU in the execution host; serving a local model is a separate capacity decision.

## Five Decisions

Keep these independently reviewable:

| Layer | Question | Design note |
|---|---|---|
| Placement | Cloud VM, dedicated server, home machine, or local computer? | [[operations/cloud VM hosting]], [[operations/self-hosted VM hosts]] |
| Isolation | Which workloads may share a kernel, VM, files, and credentials? | [[operations/VM isolation architecture]] |
| Execution lifecycle | Who schedules and restores addressable sandbox environments? | [[operations/agent execution substrates]] |
| Connectivity | Who can administer it, and what may the agent contact? | [[operations/VM security and networking]] |
| Continuity | What survives process failure, host loss, or relocation? | [[operations/VM lifecycle and recovery]] |

## Hosting Patterns

The following are **research synthesis**, not measured provider rankings.

| Pattern | Useful fit | Main responsibility |
|---|---|---|
| One persistent cloud VM | Always-on personal agent or small trusted service | Guest updates, application recovery, credentials, backup |
| Disposable cloud workers plus durable state | Bursty coding or evaluation jobs | Scheduling, checkpoints, retry-safe effects, cleanup |
| Dedicated server with several VMs | Sustained concurrency needing control of the host | Hypervisor, physical-host failure, networking, capacity |
| Home server with several VMs | Local integrations, storage, experimentation | Power, internet, remote recovery, hardware replacement |
| Independent hosts across homes and cloud | Local execution with remote access and offsite recovery | Site boundaries, replication/backup policy, restart location |
| Managed application service | Workload fits the platform's process and storage interface | Platform limits, releases, and export/recovery paths |

Railway's documented volume behavior illustrates the last tradeoff: attaching persistence restricts replicas and changes redeployment behavior. Verify an application's platform fit before assuming it needs a full VM. [[sources/Railway Persistent Service Storage Limits]]

## Selection Method

Start with one workload and measure its peak memory, CPU duty cycle, disk growth, browser/process count, and network behavior. Distinguish execution demand from any local model's demand. Increase worker concurrency only after observing contention and recovery behavior. There is no sourced universal RAM-per-agent number in this research.

Compare complete operating cost: compute, disks, snapshots/backups, network and administration services, plus hardware amortization, electricity, connectivity, and operator time for self-hosting. Keep model/API spending visible alongside infrastructure spending. A low VM headline price does not establish low total cost; provider-specific idle billing is in [[operations/cloud VM hosting]].

Choose a reproducible deployment over a particular irreplaceable machine. Define the workload's acceptable data-loss interval and restore time before adding automatic failover. Establish the smallest workable design, then add capacity or availability mechanisms to meet a measured requirement.

## Related

- [[maps/VM and Hosting Map]]
- [[operations/agent infrastructure]]
- [[operations/agent harnesses]]
- [[operations/cost control]]
- [[operations/worktree isolation]]
