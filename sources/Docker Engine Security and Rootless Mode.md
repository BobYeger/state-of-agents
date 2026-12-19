---
title: "Docker Engine security and rootless mode"
aliases:
  - "Docker daemon security"
source_type: "docs"
kind: "container-security-docs"
status: "verified"
year: null
publication_date: null
publication_date_basis: "living_official_docs_no_visible_publication_date"
source_updated_date: null
source_updated_date_basis: null
authors:
  - "Docker"
venue: "Docker official documentation"
url: "https://docs.docker.com/engine/security/"
related_urls:
  - "https://docs.docker.com/engine/security/rootless/"
pdf_url: ""
accessed: 2026-10-12
verified_date: 2026-10-12
created: 2026-10-12
updated: 2026-10-12
---

# Docker Engine security and rootless mode

## Summary

- Docker restricts process visibility with namespaces and accounts/limits resources with cgroups. Daemon control is a privileged boundary: a caller can request host directory mounts, including writable access to the host filesystem. Docker advises restricting control to trusted users. [Engine security](https://docs.docker.com/engine/security/).
- Rootless mode runs both daemon and containers without host root privileges inside a user namespace. This differs from `userns-remap`, which retains a root daemon. Host prerequisites include subordinate UID/GID ranges and mapping helpers. [Rootless mode](https://docs.docker.com/engine/security/rootless/).

## Connections

- [[operations/VM isolation architecture]]
- [[operations/agent compute hosting]]
- [[operations/VM security and networking]]
- [[operations/permissions]]

## Notes

- Primary Docker documentation; publication dates are not inferred from crawl dates.
- Operator implication (inference): agent access to a daemon socket or broad host mount needs separate authorization from ordinary container execution.
