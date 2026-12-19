---
title: "Google Compute Engine VM hosting and nested virtualization"
aliases: []
source_type: "documentation"
status: "verified"
year: null
publication_date: null
publication_date_basis: null
source_updated_date: "2026-10-09"
source_updated_date_basis: "page_last_updated"
arxiv_id: null
citation_count: null
citation_source: null
citation_snapshot_date: null
citation_lookup: null
authors:
  - "Google Cloud"
venue: "Google Cloud Documentation"
url: "https://docs.cloud.google.com/compute/docs/instances/nested-virtualization/overview"
pdf_url: ""
artifacts: []
verified_date: 2026-10-12
accessed: 2026-10-12
created: 2026-10-12
updated: 2026-10-12
---

# Google Compute Engine VM hosting and nested virtualization

## Summary

- Nested virtualization supports Linux KVM. E2, memory-optimized, Arm, and most AMD VMs are excluded; N4D is an AMD exception. Google warns that nested CPU-bound workloads can lose at least 10% performance. [Nested virtualization](https://docs.cloud.google.com/compute/docs/instances/nested-virtualization/overview).
- Spot VMs can be interrupted at any time and have no SLA. The configurable notice is 120 seconds or default zero, followed by a best-effort shutdown of up to 30 seconds. Stopped Spot VMs retain persistent disks and their charges; deleting a VM deletes disks marked for auto-delete. [Spot VMs](https://docs.cloud.google.com/compute/docs/instances/spot).
- An attached service account supplies workload credentials without embedding keys. API authorization must pass both IAM permissions and VM access scopes; Google recommends the `cloud-platform` scope with IAM restricting access. [Service accounts](https://docs.cloud.google.com/compute/docs/access/service-accounts).
- IAP tunnels SSH/RDP to VMs without external IP addresses. Configure tunnel permissions and firewall access from IAP; broad default SSH/RDP rules can still permit direct access. [IAP TCP forwarding](https://docs.cloud.google.com/iap/docs/using-tcp-forwarding).

## Limitations

Provider documentation does not establish application throughput, cost superiority, or guaranteed Spot replacement capacity. Nested virtualization is a separate eligibility decision from ordinary VM hosting.

## Connections

- [[operations/cloud VM hosting]]
- [[operations/VM lifecycle and recovery]]
- [[operations/VM security and networking]]
- [[operations/agent compute hosting]]

## Notes

- All linked pages were opened and read on 2026-10-12. The main page's 2026-10-09 timestamp is an update date, not a publication date.
- Synthesis implication: put interruption-tolerant workers on Spot only after implementing durable progress and retries.
