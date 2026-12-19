---
title: "Hetzner Cloud VM billing, architecture, and hosting constraints"
aliases: []
source_type: "documentation"
status: "verified"
year: 2020
publication_date: "2020-07-02"
publication_date_basis: "page_created_date"
source_updated_date: "2020-07-07"
source_updated_date_basis: "page_last_change"
arxiv_id: null
citation_count: null
citation_source: null
citation_snapshot_date: null
citation_lookup: null
authors:
  - "Hetzner"
venue: "Hetzner Docs"
url: "https://docs.hetzner.com/cloud/billing/faq/"
pdf_url: ""
artifacts: []
verified_date: 2026-10-12
accessed: 2026-10-12
created: 2026-10-12
updated: 2026-10-12
---

# Hetzner Cloud VM billing, architecture, and hosting constraints

## Summary

- Cloud servers accrue hourly charges, bounded by a monthly cap, until deleted—even when powered off. Snapshots, backups, public IPv4 addresses, and excess outbound traffic have separate billing rules. Hetzner suggests snapshot/delete/recreate for long idle periods. [Billing FAQ](https://docs.hetzner.com/cloud/billing/faq/).
- Shared-resource and dedicated-vCPU plans differ in CPU predictability. Snapshot restores and rescaling must preserve architecture. VMs can have only private networking, but cloud servers do not support nested virtualization. [Server FAQ](https://docs.hetzner.com/cloud/servers/faq/).

## Limitations

Dedicated vCPUs do not imply a bare-metal host. The FAQs do not supply a complete backup design, availability assessment, or total-cost comparison. Their displayed historical update dates should not substitute for deployment-time verification.

## Connections

- [[operations/cloud VM hosting]]
- [[operations/VM lifecycle and recovery]]
- [[operations/VM security and networking]]
- [[operations/agent compute hosting]]

## Notes

- Both linked pages were opened and read on 2026-10-12. The server FAQ displays a 2024-09-12 last-change date.
- Synthesis implication: this is a useful VPS baseline for a persistent agent process; a design requiring KVM microVMs needs a different eligible host.
