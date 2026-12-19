---
title: "Kata Containers architecture and host requirements"
aliases:
  - "Kata Containers Architecture"
source_type: "docs"
kind: "virtualization-docs"
status: "verified"
year: null
publication_date: null
publication_date_basis: "living_official_docs_no_visible_publication_date"
source_updated_date: null
source_updated_date_basis: null
authors:
  - "Kata Containers community"
venue: "Kata Containers official documentation"
url: "https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/README.md"
related_urls:
  - "https://katacontainers.io/software/"
pdf_url: ""
accessed: 2026-10-12
verified_date: 2026-10-12
created: 2026-10-12
updated: 2026-10-12
---

# Kata Containers architecture and host requirements

## Summary

- Kata combines containers with a guest VM and integrates with OCI, containerd, and Kubernetes CRI. A guest supervisor manages workloads; the shim architecture can run several containers within one VM for a Pod. [Architecture](https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/README.md).
- The host must provide bare metal or nested virtualization; `kata-check` checks host capability. Supported hypervisors include QEMU, Cloud Hypervisor, and Firecracker. [Official software requirements](https://katacontainers.io/software/).

## Connections

- [[operations/VM isolation architecture]]
- [[operations/agent compute hosting]]
- [[operations/VM security and networking]]
- [[sources/Kubernetes Agent Sandbox]]

## Notes

- Primary community architecture and requirements pages; no stable publication date shown.
- Operator implication (inference): container packaging can stay familiar while isolation changes, but VM sharing and nested virtualization support need explicit deployment decisions.
