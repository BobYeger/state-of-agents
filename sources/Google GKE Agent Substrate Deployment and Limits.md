---
title: "GKE Agent Substrate deployment, support, and current limits"
source_type: "docs"
kind: "agent-substrate-deployment"
status: "verified"
publication_date: null
publication_date_basis: "living documentation"
source_updated_date: "2026-10-09"
source_updated_date_basis: "documentation last-updated date"
authors:
  - "Google Cloud"
venue: "Google Cloud documentation"
url: "https://docs.cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate"
related_urls:
  - "https://docs.cloud.google.com/kubernetes-engine/ai-ml/install-overview-substrate"
  - "https://cloud.google.com/blog/products/containers-kubernetes/agent-substrate-available-on-gke"
accessed: 2026-10-12
created: 2026-10-12
updated: 2026-10-12
---

# Google GKE Agent Substrate Deployment and Limits

## Evidence

- [Overview](https://docs.cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate): open evaluation/non-production use; production support uses a private-GA allowlist. Supported deployment needs GKE Standard 1.36 with required beta APIs or 1.37+, Workload Identity, Cloud Storage, and uniform machine types per actor template. E2 and GPU passthrough are unsupported. Open connections need reconnection after suspension. Current limits exclude `EgressPolicy` default-deny/hostname rules and credential injection.
- [Installation](https://docs.cloud.google.com/kubernetes-engine/ai-ml/install-overview-substrate): user-installed cluster software; Autopilot unsupported. Default workers use gVisor; microVMs need manual deployment and nesting-capable nodes. Provisioning includes PostgreSQL, storage, identity, and monitoring dependencies. Autoscaling is optional. There is no extra Substrate fee, but ordinary GKE resource charges apply.
- [Announcement, 2026-09-15](https://cloud.google.com/blog/products/containers-kubernetes/agent-substrate-available-on-gke): advertises portability, higher density, fast resume, network policy, and credential injection. Those capability statements conflict with some current documented deployment limits; performance numbers are provider-reported.

## Interpretation

Prefer current, deployment-specific documentation over broad launch copy when planning controls. Dormant-actor multiplexing is distinct from simultaneous active capacity. Retained workers and supporting services need their own cost plan. Installation outside GKE is a separate compatibility assessment, not established by the supported-GKE guide.

## Connections

- [[systems/Agent Substrate]]
- [[operations/agent execution substrates]]
- [[operations/cloud VM hosting]]
- [[operations/VM security and networking]]
