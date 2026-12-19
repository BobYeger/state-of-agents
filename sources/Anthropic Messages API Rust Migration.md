---
title: "Migrating our Messages API to Rust"
aliases: ["Anthropic Messages API Rust Migration"]
tags: ["sources","differential-testing"]
source_type: "article"
kind: "differential-testing"
status: "verified"
year: 2026
publication_date: "2026-11-25"
publication_date_basis: "visible_publication_date"
authors: ["Anthropic Engineering"]
venue: "Anthropic"
url: "https://www.anthropic.com/research/migrating-api-to-rust"
evidence_class: "vendor-production-case-study"
metrics_status: "publisher-reported"
review_status: "primary-article-reviewed"
accessed: 2026-12-19
created: 2026-12-19
updated: 2026-12-19
---

# Anthropic Messages API Rust Migration

Anthropic compared an existing Python implementation with a Rust replacement on real request paths. Comparing intermediate inputs and outputs exposed differences even when both services returned plausible answers. The system assigned discrepancies to agents for investigation.

## Evidence

In April about 98% of tests passed while only about one quarter of production inputs matched. A small serialization difference could change prompt bytes. The team reports about 70% lower CPU per request and about 20% lower median time to first token after the migration.

## Limits

Test pass rate and traffic-weighted parity have different denominators. The performance figures describe the resulting service. They cannot isolate the effect of using agents or establish that all old behavior deserved preservation.

## Reading

[Original article](https://www.anthropic.com/research/migrating-api-to-rust)

Figure 6 and the production parity check.

## Connections

- [[concepts/code factories]]
- [[operations/release engineering]]
- [[sources/Claude Code Verification Practice]]
