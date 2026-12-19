---
title: "VM Lifecycle and Recovery"
created: 2026-10-12
updated: 2026-10-12
tags:
  - infrastructure
  - recovery
---

# VM Lifecycle and Recovery

A restartable machine is only one part of a recoverable agent. Separate guest reconstruction, process supervision, durable application progress, and restoration after storage or site loss.

Execution-substrate snapshots add another mechanism. Fidelity and external-volume coverage depend on backend and caller policy; [[systems/Agent Substrate]] and [[systems/Google AX]] demonstrate different restoration semantics. Inspect those contracts before equating suspend/resume with uninterrupted application memory.

## Mechanisms and Their Limits

| Mechanism | What it contributes | What still needs a design |
|---|---|---|
| Packer image build | Repeatable OS/software images with platform-specific outputs | Runtime state, credentials, and architecture-specific artifacts. [[sources/Packer Reproducible Machine Images]] |
| Cloud-init | Guest initialization; wait for final-stage completion and handle cloned first-boot identity correctly | Ongoing supervision, task recovery, and secret retrieval. [[sources/Cloud-init VM Bootstrap and Image Hygiene]] |
| systemd supervisor | Configured restart after failures, subject to start-rate limits; watchdog requires application support | Useful progress, business completion, retry semantics. [[sources/Systemd Service Recovery Semantics]] |
| Durable task/session record | A resumption point and completed-step/effect accounting | Idempotent or explicitly reconciled external effects. [[operations/durable sessions]], [[operations/harness fault tolerance]] |
| Disk replication | Another recent storage copy | Earlier writes can be lost; corruption/deletion protection and offsite recovery need separate treatment. [[sources/Proxmox VE Cluster HA and Replication Docs]] |
| Offsite backup | A retained recovery copy in another failure domain | Restore procedure, destination capacity, usable keys, and restored application verification. [[sources/Proxmox Backup Remote Sync Docs]] |

## Backup Is a Policy

Proxmox Backup Server's remote sync offers scheduled transfers and bandwidth controls. `remove-vanished` can propagate source deletions; source protection flags do not transfer. Configure repository retention deliberately rather than assuming any second copy is protected history. [[sources/Proxmox Backup Remote Sync Docs]]

Railway's volume backups have same-project/environment restore constraints, and wiping a volume deletes its backups. This illustrates why platform backup scope and independent recovery scope must be checked separately. [[sources/Railway Persistent Service Storage Limits]]

## Relocation and Failover

Treat image, persistent files, agent/session records, tool credentials, and pending work as separate relocation items. Verify architecture and tool compatibility at the destination. Proxmox documents same-vendor CPU constraints for online migration; relocation between unrelated homes, Macs, and cloud providers should not be assumed to support live migration. [[sources/Proxmox VE Cluster HA and Replication Docs]], [[operations/VM isolation architecture]]

**Synthesis:** define recovery-point objective (acceptable lost progress) and recovery-time objective (acceptable interruption). Exercise process failure, guest replacement, backup restoration, and loss of a site separately. Before reactivating work elsewhere, revoke or fence the former worker's authority so only one owner performs irreversible effects. Verify a resumed task's outcome, not merely that its VM boots.

## Related

- [[operations/agent compute hosting]]
- [[operations/cloud VM hosting]]
- [[operations/self-hosted VM hosts]]
- [[operations/harness fault tolerance]]
- [[operations/incident response]]
