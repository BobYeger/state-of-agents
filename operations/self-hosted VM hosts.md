---
title: "Self-hosted VM Hosts"
created: 2026-10-12
updated: 2026-10-12
tags:
  - infrastructure
  - self-hosting
---

# Self-hosted VM Hosts

A physical host can sit in a home, office, or rented datacenter rack. The location changes power, connectivity, repair, and recovery responsibilities; it does not choose the guest boundary for you.

## Host and Guest Selection

Proxmox combines KVM VMs and LXC management. Its x86 KVM host needs CPU/motherboard virtualization support; passthrough adds IOMMU requirements. Reserve capacity for the host and storage services as well as guests. A rented server must also offer workable remote recovery and provider-compatible networking. [[sources/Proxmox VE Host Requirements and Guest Types Docs]]

Incus provides an alternative instance interface: choose a VM for a different kernel, kernel modules, or relevant PCI passthrough; system containers share the host kernel. Neither interface removes the need to check the actual hardware or a parent VM's nesting support. [[sources/Incus Instance Types Docs]]

Local Mac options and architecture constraints are covered in [[operations/VM isolation architecture]].

## Hosts in Different Homes

**Recommended starting topology — research synthesis:** run independent hosts at each site, join permitted management/workload paths over a private network, and keep recoverable backups in another failure domain. Avoid making a home's availability depend on another home's continuous WAN reachability.

![[assets/vm-hosting-topology.svg]]

Tailscale supports subnet routers between distinct site networks, with approved routes, forwarding, access rules, and return routing. Identical LAN ranges need an explicit overlapping-address solution. Inspect connection paths: restrictive NAT can cause relaying and change throughput or latency. [[sources/Tailscale Multi-Site VM Networking Docs]]

Proxmox's cluster manager requires reliable links below five milliseconds between nodes. Ordinary residential connectivity does not demonstrate that requirement. HA additionally depends on quorum, fencing, compatible storage/device access, and surviving capacity. A network connection, replicated disk, and automatic VM recovery are different capabilities. [[sources/Proxmox VE Cluster HA and Replication Docs]]

## Practical Starting Sequence

This sequence is implementation guidance derived from the researched constraints:

1. Inventory hardware, architecture, remote console/recovery access, and each site's network ranges.
2. Configure the hypervisor and private administration path; separate agent guests from household/management systems.
3. Build a repeatable guest, launch one representative worker, and measure it.
4. Store application progress and protect an offsite copy; retain the required decryption/recovery material separately.
5. Restore to a replacement guest and verify useful application work resumes.
6. Add concurrency or HA only when a measured requirement justifies the additional dependencies.

## Related

- [[operations/agent compute hosting]]
- [[operations/VM security and networking]]
- [[operations/VM lifecycle and recovery]]
- [[sources/Proxmox Backup Remote Sync Docs]]
