---
title: "Azure VM hosting: billing, private access, and identity"
aliases: []
source_type: "documentation"
status: "verified"
year: null
publication_date: null
publication_date_basis: null
source_updated_date: "2024-08-22"
source_updated_date_basis: "page_last_updated"
arxiv_id: null
citation_count: null
citation_source: null
citation_snapshot_date: null
citation_lookup: null
authors:
  - "Microsoft"
venue: "Microsoft Learn"
url: "https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing"
pdf_url: ""
artifacts: []
verified_date: 2026-10-12
accessed: 2026-10-12
created: 2026-10-12
updated: 2026-10-12
---

# Azure VM hosting: billing, private access, and identity

## Summary

- A guest shutdown can leave a VM stopped but allocated and still billed. Deallocation stops VM compute billing, while disk and networking resources can continue charging. [States and billing](https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing).
- Azure Bastion connects to a VM's private IP. Removing the VM's public IP does not make the entire administration path private: private-only Bastion requires Premium, deployment-time configuration, and private client connectivity such as VPN or ExpressRoute. [Bastion architecture](https://learn.microsoft.com/en-us/azure/bastion/design-architecture).
- New virtual networks using APIs released after 2026-03-31 default to private subnets and require explicit outbound connectivity. Existing networks and earlier API defaults are unaffected; the portal already defaults to private subnets. [Outbound access](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access).
- Managed identities let VM applications authenticate to supported Entra-authenticated services without credentials in application code. Resource access requires separate authorization. [VM managed identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/how-to-configure-managed-identities).
- Verify the exact VM series: x86 Dsv5 supports nested virtualization, while Arm Dpsv5 does not. [Dsv5](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dsv5-series), [Dpsv5](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dpsv5-series).

## Limitations

These pages establish feature and billing semantics, not recovery guarantees, a complete price quote, or comparative performance. The two size examples are not an exhaustive Azure eligibility list.

## Connections

- [[operations/cloud VM hosting]]
- [[operations/VM lifecycle and recovery]]
- [[operations/VM security and networking]]
- [[operations/agent compute hosting]]

## Notes

- All linked pages were opened and read on 2026-10-12. Update timestamps are not treated as publication dates.
- Synthesis implication: budget for supporting resources and use deallocation deliberately for idle periods.
