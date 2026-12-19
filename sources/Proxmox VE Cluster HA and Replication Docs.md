---
title: "Proxmox VE Cluster, HA, and Storage Replication Documentation"
aliases: []
source_type: "docs"
kind: "vm-operations-docs"
status: "verified"
year: null
publication_date: null
publication_date_basis: "living_documentation_no_visible_publication_date"
source_updated_date: null
source_updated_date_basis: null
accessed_date: "2026-10-12"
verified_date: "2026-10-12"
arxiv_id: null
citation_count: null
citation_source: null
citation_snapshot_date: null
citation_lookup: null
authors:
  - "Proxmox Server Solutions GmbH"
venue: "Proxmox VE official documentation source repository"
url: "https://github.com/proxmox/pve-docs/blob/master/pvecm.adoc"
supporting_urls:
  - "https://github.com/proxmox/pve-docs/blob/master/ha-manager.adoc"
  - "https://github.com/proxmox/pve-docs/blob/master/pvesr.adoc"
pdf_url: ""
artifacts: []
created: 2026-10-12
updated: 2026-10-12
---

# Proxmox VE Cluster, HA, and Storage Replication Documentation

## Summary

**Cluster manager.** Proxmox clusters coordinate physical servers through Corosync and distribute configuration through pmxcfs. Stable operation requires reliable links below five milliseconds between every node; jitter and competing storage traffic matter even though bandwidth needs are modest. Lost quorum makes cluster configuration read-only. The documentation recommends three nodes for reliable HA quorum, with QDevice providing another vote for smaller two-node clusters. Online VM migration is supported between CPUs from the same vendor. A VPN connecting homes therefore does not establish that those homes meet cluster requirements. [Cluster Manager](https://github.com/proxmox/pve-docs/blob/master/pvecm.adoc).

**High availability.** HA manages VM and container failover onto eligible surviving nodes. The host, network, storage, and device dependencies must be available on those nodes, and remaining capacity must accommodate failed-host workloads. Before recovering a resource elsewhere, fencing must ensure the original host cannot keep running it or writing its disks. Proxmox uses watchdog-based self-fencing, with a software watchdog fallback when hardware watchdogs are unavailable. This is automatic recovery with prerequisites and an interruption; adding hosts alone does not create continuous application availability. [High Availability](https://github.com/proxmox/pve-docs/blob/master/ha-manager.adoc).

**Storage replication.** Proxmox replicates local guest volumes to other cluster nodes using snapshots and incremental transfers after the initial full copy. The documented stable storage backend is local ZFS, and the minimum interval is one minute. Migration to an already replicated target transfers only subsequent changes; migration to another target transfers the complete disks. Replication can accompany HA, but failure can lose changes after the latest successful synchronization. Replication errors suspend the normal interval and trigger periodic retries, so monitoring successful completion matters. [Storage Replication](https://github.com/proxmox/pve-docs/blob/master/pvesr.adoc).

## Connections

- [[operations/self-hosted VM hosts]]
- [[operations/VM security and networking]]
- [[operations/VM lifecycle and recovery]]
- [[operations/agent compute hosting]]

## Notes

- Primary documentation maintained in the vendor's repository; rendered pve.proxmox.com chapters returned HTTP 403 during this research.
- The URLs track a mutable branch. Deployment decisions should use the documentation matching the installed version.
- The final sentence of the cluster summary is an architectural inference from the documented latency requirement.
