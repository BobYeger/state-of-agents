---
title: "Manage sensitive data in your configuration"
source_type: "documentation"
kind: "infrastructure-secret-handling"
status: "verified"
publication_date: null
publication_date_basis: "undated living documentation"
authors:
  - "HashiCorp"
venue: "HashiCorp Developer documentation"
url: "https://developer.hashicorp.com/terraform/language/manage-sensitive-data"
accessed: 2026-10-12
created: 2026-10-12
updated: 2026-10-12
---

# Terraform Sensitive State and Ephemeral Values

## Summary

Terraform state and plans can contain credentials and other sensitive resource attributes. Marking a value `sensitive` redacts ordinary output but still stores it; certain output modes reveal it. Ephemeral values and supported write-only arguments avoid persistence in state and plans, subject to version, provider, and reference-context restrictions. State storage therefore needs its own access and encryption controls.

## Limits

Redaction and omission are distinct mechanisms. Ephemeral support is not universal across resources, and neither mechanism prevents a guest or application from persisting a secret after receiving it.

## Connections

- [[operations/VM security and networking]]
- [[operations/VM lifecycle and recovery]]
- [[operations/permissions]]
