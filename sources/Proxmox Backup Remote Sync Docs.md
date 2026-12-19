---
title: "Proxmox Backup Server: Managing Remotes and Sync"
aliases: []
source_type: "docs"
kind: "vm-recovery-docs"
status: "verified"
year: null
publication_date: null
publication_date_basis: "living_documentation_no_visible_publication_date"
source_updated_date: null
source_updated_date_basis: null
accessed_date: "2026-10-12"
verified_date: "2026-10-12"
arxiv_id: null
citation_count: null
citation_source: null
citation_snapshot_date: null
citation_lookup: null
authors:
  - "Proxmox Server Solutions GmbH"
venue: "Proxmox Backup Server documentation"
url: "https://pbs.proxmox.com/docs/managing-remotes.html"
pdf_url: ""
artifacts: []
created: 2026-10-12
updated: 2026-10-12
---

# Proxmox Backup Server: Managing Remotes and Sync

## Summary

Proxmox Backup Server supports scheduled pull and push synchronization between backup datastores, with filters for groups and namespaces, verified or encrypted snapshots, and bandwidth limits. The remote user's permissions determine what can be synchronized. The remove-vanished option can propagate source deletions to the destination, and remote snapshot protection flags are not copied. Push jobs need separate remote configurations and restricted users to avoid interference between jobs. For recovery across homes, this supplies an offsite backup transport; retention policy, encryption-key recovery, and restoration remain separate operational decisions. [Managing Remotes and Sync](https://pbs.proxmox.com/docs/managing-remotes.html).

## Connections

- [[operations/self-hosted VM hosts]]
- [[operations/VM security and networking]]
- [[operations/VM lifecycle and recovery]]
- [[operations/agent compute hosting]]

## Notes

- A synchronized backup datastore is not automatic VM failover.
- The distinction between transport and recovery planning is an operational inference from the documented sync behavior.
