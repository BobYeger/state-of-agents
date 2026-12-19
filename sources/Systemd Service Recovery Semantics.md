---
title: "systemd.service restart and watchdog semantics"
source_type: "documentation"
kind: "process-supervision"
status: "verified"
publication_date: null
publication_date_basis: "undated upstream manual source"
authors:
  - "systemd maintainers"
venue: "Official systemd repository"
url: "https://github.com/systemd/systemd/blob/main/man/systemd.service.xml"
verification_urls:
  - "https://raw.githubusercontent.com/systemd/systemd/main/man/systemd.service.xml"
accessed: 2026-10-12
created: 2026-10-12
updated: 2026-10-12
---

# Systemd Service Recovery Semantics

## Summary

The service manual recommends `Restart=on-failure` for long-running services. Restart behavior depends on exit status, signals, operation timeouts, watchdog behavior, and configured exceptions. Explicitly stopping a service does not trigger automatic restart. Start-rate limits can stop repeated recovery attempts. A configured watchdog requires the service to send watchdog notifications.

## Limits

Restarting a process does not itself restore application state or prevent repeated external effects; that is an architectural inference. Read the manual for the installed systemd version before relying on newer options. The upstream manual source was used because the rendered manual could not be retrieved.

## Connections

- [[operations/VM lifecycle and recovery]]
- [[operations/harness fault tolerance]]
- [[operations/durable sessions]]
