---
title: "Proxmox VE Host Requirements and Guest Types"
aliases: []
source_type: "docs"
kind: "vm-hosting-docs"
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
venue: "Proxmox VE official product documentation and source repository"
url: "https://www.proxmox.com/en/products/proxmox-virtual-environment/requirements"
supporting_urls:
  - "https://www.proxmox.com/en/products/proxmox-virtual-environment/features"
  - "https://github.com/proxmox/pve-docs/blob/master/pct.adoc"
pdf_url: ""
artifacts: []
created: 2026-10-12
updated: 2026-10-12
---

# Proxmox VE Host Requirements and Guest Types

## Summary

**Physical host.** On x86 hardware, KVM requires an Intel VT or AMD-V capable CPU and motherboard. Recommended production hardware reserves at least 2 GB memory for the host services plus guest allocations, with additional memory for ZFS or Ceph, fast redundant disks, and redundant network interfaces. PCI passthrough additionally requires VT-d or AMD-Vi. ZFS and Ceph should not sit behind hardware RAID. Installing Proxmox inside another virtualizer depends on nested virtualization support. These requirements apply when evaluating both home machines and rented dedicated servers. [System Requirements](https://www.proxmox.com/en/products/proxmox-virtual-environment/requirements).

**Guest types.** Proxmox integrates KVM VMs and LXC containers in one management interface. KVM gives each Linux or Windows guest virtualized hardware. LXC instead runs isolated Linux environments using the host kernel, with lower overhead. A management interface spanning both types should not obscure their different kernel and operating-system boundaries. [Features](https://www.proxmox.com/en/products/proxmox-virtual-environment/features).

**Selection and isolation.** Proxmox containers run Linux, share the host kernel, and restrict host-resource access through namespaces and syscall controls. Unprivileged containers are the default; privileged containers are documented for trusted environments. For application containers needing greater isolation and live migration, the documentation recommends nesting them in a QEMU VM. Bind-mounted and device-mounted data is excluded from container vzdump backups, so those mounts require separate recovery handling. [Proxmox Container Toolkit](https://github.com/proxmox/pve-docs/blob/master/pct.adoc).

## Connections

- [[operations/self-hosted VM hosts]]
- [[operations/VM security and networking]]
- [[operations/VM lifecycle and recovery]]
- [[operations/agent compute hosting]]

## Notes

- Dedicated-server applicability and the management-interface interpretation are research synthesis, not a provider certification.
- Check the installed Proxmox version and the provider's networking and virtualization policy before choosing hardware or guest connectivity.
