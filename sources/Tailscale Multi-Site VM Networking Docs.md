---
title: "Tailscale Site-to-Site Networking and Device Connectivity"
aliases: []
source_type: "docs"
kind: "vm-networking-docs"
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
  - "Tailscale"
venue: "Tailscale Docs"
url: "https://tailscale.com/docs/features/site-to-site"
supporting_urls:
  - "https://tailscale.com/docs/reference/device-connectivity"
pdf_url: ""
artifacts: []
created: 2026-10-12
updated: 2026-10-12
---

# Tailscale Site-to-Site Networking and Device Connectivity

## Summary

**Site routing.** Tailscale links separate LANs or cloud networks through Linux subnet routers, allowing machines without their own Tailscale installation to communicate across sites. The documented setup requires distinct subnet ranges, IP forwarding, advertised and approved routes, access policies, and return routing on LAN devices. Bidirectional site routing disables subnet SNAT and accepts the other site's routes. Overlapping identical home subnets require a different design, such as 4via6. Router failover concerns the network path; it does not restart a failed VM host or synchronize guest disks. [Site-to-site networking](https://tailscale.com/docs/features/site-to-site).

**Connection paths.** Tailscale attempts direct device connectivity, with a peer relay or DERP relay fallback when network conditions prevent it. Both endpoints' NAT and firewall behavior determine the outcome; hard NAT combinations can require relaying. A successfully connected VM may therefore have a different latency and throughput profile from another pair of devices on the same tailnet. The documentation recommends inspecting connection state and using netcheck to investigate relaying. This supports remote access behind restrictive residential networking, but supplies no guarantee of LAN-like performance for distributed storage or hypervisor quorum. [Device connectivity](https://tailscale.com/docs/reference/device-connectivity).

## Connections

- [[operations/self-hosted VM hosts]]
- [[operations/VM security and networking]]
- [[operations/VM lifecycle and recovery]]
- [[operations/agent compute hosting]]

## Notes

- Site-to-site documentation was last validated by Tailscale on 2026-09-29; device-connectivity documentation on 2026-01-07. These are validation dates, not stated publication dates.
- Router/VM HA distinction and the performance implication are architectural interpretations, not vendor HA guarantees.
