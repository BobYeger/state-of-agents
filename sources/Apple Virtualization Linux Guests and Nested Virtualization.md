---
title: "Apple Virtualization Linux guests and nested virtualization"
aliases:
  - "Linux VMs on Apple silicon"
source_type: "docs"
kind: "virtualization-docs"
status: "verified"
year: null
publication_date: null
publication_date_basis: "living_official_docs_no_visible_publication_date"
source_updated_date: null
source_updated_date_basis: null
authors:
  - "Apple"
venue: "Apple Developer Documentation"
url: "https://developer.apple.com/documentation/virtualization/creating-and-running-a-linux-virtual-machine"
related_urls:
  - "https://developer.apple.com/documentation/virtualization/running-intel-binaries-in-linux-vms"
  - "https://developer.apple.com/documentation/virtualization/vzgenericplatformconfiguration/isnestedvirtualizationsupported"
pdf_url: ""
accessed: 2026-10-12
verified_date: 2026-10-12
created: 2026-10-12
updated: 2026-10-12
---

# Apple Virtualization Linux guests and nested virtualization

## Summary

- Apple's framework expects ARM64 Linux images on Apple silicon and AMD64 images on Intel Macs. CPU, memory, boot assets, and virtual devices form the VM configuration. [Linux guest setup](https://developer.apple.com/documentation/virtualization/creating-and-running-a-linux-virtual-machine).
- Intel binary translation runs x86_64 applications inside ARM Linux; it does not install or boot an Intel Linux distribution on Apple silicon. [Intel binaries](https://developer.apple.com/documentation/virtualization/running-intel-binaries-in-linux-vms).
- The nested virtualization API is available from macOS 15; Apple's documented hardware requirement is M3 or later. Applications must check support and enable it. [Capability API](https://developer.apple.com/documentation/virtualization/vzgenericplatformconfiguration/isnestedvirtualizationsupported).

## Connections

- [[operations/VM isolation architecture]]
- [[operations/agent compute hosting]]
- [[operations/VM security and networking]]

## Notes

- Primary Apple pages read through their official Markdown endpoints because HTML required JavaScript.
- Operator implication (inference): local Mac and cloud images need architecture planning; running a Linux VM alone does not establish nested KVM availability.
