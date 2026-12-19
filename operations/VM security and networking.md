---
title: "VM Security and Networking"
created: 2026-10-12
updated: 2026-10-12
tags:
  - infrastructure
  - security
---

# VM Security and Networking

Design separate paths for machine administration, agent tool traffic, and state/backup transfer. NIST's virtual-network scope includes segmentation, redundancy, firewall controls, and traffic monitoring. A private address alone does not establish all four. [[sources/NIST Hypervisor and Virtual Network Security]]

## Boundaries to Enforce

The following is **agent-hosting synthesis** based on the linked mechanisms:

| Boundary | Concrete design |
|---|---|
| Administration | Restrict hypervisor, console, SSH, and runtime-control access to named administrators; choose a recoverable remote access path. |
| Agent egress | Permit required model/tool destinations and explicitly decide access to host management, metadata, internal services, and other homes. |
| Files and identities | Give each trust domain only its required workspace, service identity, and secret access. |
| Backup | Restrict source and repository permissions independently; preserve recovery credentials outside the failed host. |
| Resource use | Set CPU, memory, storage, and concurrency limits; monitor exhaustion and guest/host health. |

Firecracker's production guidance places filtering, jailer constraints, patching, and resource controls on the host operator. gVisor likewise leaves resource limits and network policy to the host. A sandbox product name does not configure those controls. [[sources/Firecracker Architecture and Production Host Setup]], [[sources/gVisor Security Model]]

Allowing agent control of a Docker daemon can expose host files through requested mounts. Avoid equating container membership with a restricted tool authority. [[sources/Docker Engine Security and Rootless Mode]]

## Credentials and Bootstrap

Private administration and outbound internet connectivity are independent. Provision the required path for model APIs, package updates, and management services. Session Manager needs agent/permission setup plus endpoint connectivity; newer Azure private-subnet defaults require explicit outbound access. Account for those networking dependencies and costs. [[sources/AWS EC2 VM Hosting Lifecycle Identity and Access]], [[sources/Azure VM Hosting Billing Private Access and Identity]]

Use the provider's workload identity mechanisms where supported, with narrowly scoped permissions; see [[operations/cloud VM hosting]] for the three major clouds. Being inside a VM should not automatically authorize every reachable account or service.

Cloud-init warns against plaintext passwords and credentials in launch configuration. Terraform's `sensitive` flag hides ordinary output while persisting values in state/plans; omission mechanisms have separate restrictions. Protect bootstrap material, image contents, infrastructure state, and application logs as distinct secret surfaces. [[sources/Cloud-init VM Bootstrap and Image Hygiene]], [[sources/Terraform Sensitive State and Ephemeral Values]]

## Cross-site Access

Use policy-controlled routes, distinct network ranges, and measured direct/relay paths across homes. Extend only the needed routes: connecting private networks increases reachability and requires an explicit access policy. Network-router failover neither synchronizes disks nor recovers a VM host. [[sources/Tailscale Multi-Site VM Networking Docs]]

## Related

- [[operations/agent compute hosting]]
- [[operations/VM isolation architecture]]
- [[operations/permissions]]
- [[operations/agent identity]]
- [[safety/sandbox escape and credential exposure]]
