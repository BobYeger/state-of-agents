---
title: "Introduction to Packer"
source_type: "documentation"
kind: "vm-image-building"
status: "verified"
publication_date: null
publication_date_basis: "undated living documentation"
authors:
  - "HashiCorp"
venue: "HashiCorp Developer documentation"
url: "https://developer.hashicorp.com/packer/docs/intro"
accessed: 2026-10-12
created: 2026-10-12
updated: 2026-10-12
---

# Packer Reproducible Machine Images

## Summary

Packer builds preconfigured machine images for multiple platforms from a common configuration. An image contains an operating system and installed software; output formats remain platform-specific. Provisioners can use configuration-management tools during image construction.

## Limits

Shared build definitions do not make disk formats, CPU architectures, hypervisors, or attached services interchangeable. This introduction establishes the image-building role; it does not establish secret isolation, unattended deployment, or recovery guarantees.

## Connections

- [[operations/VM lifecycle and recovery]]
- [[operations/cloud VM hosting]]
- [[operations/self-hosted VM hosts]]
