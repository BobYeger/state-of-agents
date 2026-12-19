---
title: "Incus: About Instances"
aliases: []
source_type: "docs"
kind: "vm-operations-docs"
status: "verified"
year: null
publication_date: null
publication_date_basis: "living_documentation_no_visible_publication_date"
source_updated_date: "2026-10-09"
source_updated_date_basis: "visible_last_updated_date"
accessed_date: "2026-10-12"
verified_date: "2026-10-12"
arxiv_id: null
citation_count: null
citation_source: null
citation_snapshot_date: null
citation_lookup: null
authors:
  - "Incus contributors"
venue: "Linux Containers"
url: "https://linuxcontainers.org/incus/docs/main/explanation/instances/"
pdf_url: ""
artifacts: []
created: 2026-10-12
updated: 2026-10-12
---

# Incus: About Instances

## Summary

Incus separates system containers, application containers, and virtual machines. System containers run complete Linux distributions through LXC while sharing the host kernel, which keeps overhead low. Application containers run prebuilt application images from OCI-compatible registries. VMs use QEMU to provide a fully virtualized system and are the documented choice when a workload needs a different kernel, its own kernel modules, or certain device passthrough such as full PCI devices. An Incus guest agent supports commands and file transfers. VM and container feature coverage still differs; inspect the instance option conditions. [About instances](https://linuxcontainers.org/incus/docs/main/explanation/instances/).

## Connections

- [[operations/self-hosted VM hosts]]
- [[operations/VM security and networking]]
- [[operations/VM lifecycle and recovery]]
- [[operations/agent compute hosting]]

## Notes

- This source establishes instance semantics, not a comparative security benchmark or a promise that every cloud VM supports nested virtualization.
- Incus's guest agent is an operating-system integration component; it is distinct from an AI agent workload.
