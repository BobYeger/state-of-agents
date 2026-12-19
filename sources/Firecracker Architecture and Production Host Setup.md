---
title: "Firecracker architecture and production host setup"
aliases:
  - "Firecracker microVMs"
source_type: "docs"
kind: "virtualization-docs"
status: "verified"
year: null
publication_date: null
publication_date_basis: "living_official_docs_no_visible_publication_date"
source_updated_date: null
source_updated_date_basis: null
authors:
  - "Firecracker maintainers"
venue: "Firecracker official repository"
url: "https://github.com/firecracker-microvm/firecracker/blob/main/docs/design.md"
related_urls:
  - "https://github.com/firecracker-microvm/firecracker/blob/main/docs/prod-host-setup.md"
pdf_url: ""
accessed: 2026-10-12
verified_date: 2026-10-12
created: 2026-10-12
updated: 2026-10-12
---

# Firecracker architecture and production host setup

## Summary

- Firecracker runs Linux guests on Linux hosts using KVM. Each process contains one microVM; disks are host files and networking uses host TAP devices. It provides a configuration API, rather than a complete hosting platform. [Design](https://github.com/firecracker-microvm/firecracker/blob/main/docs/design.md).
- Guest egress requires host filtering; Firecracker does not supply traffic policy. [Design](https://github.com/firecracker-microvm/firecracker/blob/main/docs/design.md).
- Production guidance calls for the jailer or equivalent constraints, restrictive seccomp, resource limits, dedicated unprivileged identities, and patched kernels/microcode. It recommends one tenant per process and separately addresses metadata access and hardware vulnerabilities. [Production host setup](https://github.com/firecracker-microvm/firecracker/blob/main/docs/prod-host-setup.md).

## Connections

- [[operations/VM isolation architecture]]
- [[operations/agent compute hosting]]
- [[operations/VM security and networking]]
- [[operations/sandboxes]]

## Notes

- Primary maintainer documentation; living `main` pages, verified on the access date.
- Operator implication (inference): a reusable agent service also needs scheduling, images, persistence, lifecycle management, and policy enforcement.
