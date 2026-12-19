---
title: "Codex subagent concepts"
aliases:
  - "OpenAI Codex Subagents"
source_type: "docs"
kind: "harness-docs"
status: "verified"
year: 2026
publication_date: "2026-05-26"
publication_date_basis: "accessed_living_docs_no_visible_publication_date"
source_updated_date: "2026-05-26"
source_updated_date_basis: "snapshot_date"
arxiv_id: null
citation_count: null
citation_source: null
citation_snapshot_date: null
citation_lookup: null
authors:
  - "OpenAI"
venue: "OpenAI Developers"
url: "https://developers.openai.com/codex/concepts/subagents"
pdf_url: ""
artifacts:
  - "raw/docs/openai-codex-subagents.md"
accessed: 2026-12-19
created: 2026-05-26
updated: 2026-12-19
---

# OpenAI Codex Subagents

## Documentation check · December 19, 2026

The [current subagent guide](https://learn.chatgpt.com/docs/agent-configuration/subagents) describes the feature as enabled by default in current Codex releases. Local delegation is triggered by an explicit request or applicable project or skill instructions. The parent collects results and the client exposes the worker threads. Trigger rules differ across clients. Availability does not imply use on every request.

The separate [[sources/HarnessTax]] comparison describes tested configurations and workloads. It cannot establish the cost of every current release. The retained raw capture belongs to the earlier review.

## Summary

- Codex docs explaining subagent workflows for parallel exploration, testing, review, and summarization.
- Useful comparison point: Codex subagents are managed workers that return distilled results, closer to orchestrator-subagent than peer agent teams.
- Important for context pollution, context rot, and parallel read-heavy work.

## Claims

- [[claims/Claim - Agent teams need explicit organization]]

## Connections

- [[concepts/subagent context isolation]]
- [[concepts/agent teams]]
- [[operations/agent harnesses]]
- [[systems/Codex]]
- [[maps/Agent Teams and Workforces Map]]

## Artifacts

- [[raw/docs/openai-codex-subagents.md]]

## Notes

- Canonical URL: https://developers.openai.com/codex/concepts/subagents
