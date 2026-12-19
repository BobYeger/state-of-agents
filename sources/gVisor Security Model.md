---
title: "gVisor security model"
aliases:
  - "gVisor Sentry isolation"
source_type: "docs"
kind: "sandbox-security-docs"
status: "verified"
year: null
publication_date: null
publication_date_basis: "living_official_docs_no_visible_publication_date"
source_updated_date: null
source_updated_date_basis: null
authors:
  - "gVisor maintainers"
venue: "gVisor official documentation"
url: "https://gvisor.dev/docs/architecture_guide/security/"
pdf_url: ""
accessed: 2026-10-12
verified_date: 2026-10-12
created: 2026-10-12
updated: 2026-10-12
---

# gVisor security model

## Summary

- The Sentry implements application system calls independently and exposes a restricted host interface. This differs from a guest OS plus virtual hardware, with compatibility and performance tradeoffs.
- Resource limits, network policy, and hardware mitigations remain host responsibilities. Permitted files and network services still need appropriate access controls.
- The project warns against ranking security from hardware virtualization alone: exposed interfaces and supporting code matter. [Security model](https://gvisor.dev/docs/architecture_guide/security/).

## Connections

- [[operations/VM isolation architecture]]
- [[operations/agent compute hosting]]
- [[operations/VM security and networking]]
- [[sources/Kubernetes Agent Sandbox]]

## Notes

- Primary project threat model; living documentation verified on the access date.
- Operator implication (inference): test the agent's actual tools before selecting this boundary.
