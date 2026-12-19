---
title: "Cloud-init VM bootstrap and image hygiene"
source_type: "documentation"
kind: "vm-provisioning"
status: "verified"
publication_date: null
publication_date_basis: "undated living documentation"
authors:
  - "Canonical cloud-init maintainers"
venue: "Official cloud-init documentation and upstream documentation source"
url: "https://docs.cloud-init.io/en/latest/explanation/boot.html"
related_urls:
  - "https://docs.cloud-init.io/en/latest/explanation/first_boot.html"
  - "https://docs.cloud-init.io/en/latest/explanation/hardening.html"
verification_urls:
  - "https://raw.githubusercontent.com/canonical/cloud-init/main/doc/rtd/explanation/first_boot.rst"
  - "https://raw.githubusercontent.com/canonical/cloud-init/main/doc/rtd/explanation/hardening.rst"
accessed: 2026-10-12
created: 2026-10-12
updated: 2026-10-12
---

# Cloud-init VM Bootstrap and Image Hygiene

## Evidence

- [Boot stages](https://docs.cloud-init.io/en/latest/explanation/boot.html): initialization proceeds through detection, local networking, network, configuration, and final stages. Final-stage work includes package installation and user scripts. An external launcher can wait with `cloud-init status --wait`; an accessible SSH port alone does not establish completion.
- [First boot determination](https://docs.cloud-init.io/en/latest/explanation/first_boot.html): cached instance identity distinguishes first boot from reboot. Images captured with `manual_cache_clean: true` require cache cleaning before cloning; otherwise per-instance configuration and SSH host-key rotation can be skipped.
- [Hardening](https://docs.cloud-init.io/en/latest/explanation/hardening.html): use SSH keys and current packages; avoid plaintext credentials in user-data, command modules, or credential-bearing URLs. Retrieve service credentials through a protected mechanism.

## Limits

The documentation describes initialization, not an agent supervisor or durable task engine. First-boot and hardening claims were checked against the upstream text linked in `verification_urls` because rendered-page retrieval was inconsistent. No version number is inferred from the access date.

## Connections

- [[operations/VM lifecycle and recovery]]
- [[operations/VM security and networking]]
- [[operations/agent compute hosting]]
