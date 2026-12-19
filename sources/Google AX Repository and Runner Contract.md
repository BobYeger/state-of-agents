---
title: "Google AX repository and runner contract"
source_type: "repository"
kind: "agent-task-orchestrator"
status: "verified"
publication_date: null
publication_date_basis: "repository snapshot rather than publication"
authors:
  - "Google AX maintainers"
venue: "Official google/ax repository"
url: "https://github.com/google/ax"
repository_commit: "ac2332829f22360ff97b0ba34d94dd0dd782f17e"
repository_commit_date: "2026-09-27"
release_snapshot: "v0.3.1, published 2026-09-25; precedes inspected main commit"
accessed: 2026-10-12
created: 2026-10-12
updated: 2026-10-12
---

# Google AX Repository and Runner Contract

## Evidence at the Pinned Commit

- [README](https://github.com/google/ax/blob/ac2332829f22360ff97b0ba34d94dd0dd782f17e/README.md): declarative orchestration above Agent Substrate, requiring Kubernetes, Substrate, build tooling, and a registry. Heavy development and breaking-change warning; Apache-2.0 license. Billion-task language is ambition, not demonstrated capacity.
- [Design](https://github.com/google/ax/blob/ac2332829f22360ff97b0ba34d94dd0dd782f17e/DESIGN.md): AX owns APIs, Redis-backed records/locks, and lifecycle reconciliation; Substrate supplies actors and worker assignment.
- [Concepts](https://github.com/google/ax/blob/ac2332829f22360ff97b0ba34d94dd0dd782f17e/docs/concepts.md): `Task` specifies execution and resources; `Workspace` describes reusable environment preparation; `Model` references provider configuration/credentials. Each task materializes its workspace. Readiness includes setup, not business completion.
- [Runner contract](https://github.com/google/ax/blob/ac2332829f22360ff97b0ba34d94dd0dd782f17e/docs/runner.md): custom runners implement the fixed executable and HTTP endpoints. Suspension snapshots `/workspace`; on resume, Substrate restores it into a fresh container and the runner starts new processes. PID 1 remains alive after command exit; the control plane does not read that exit status. Local runner testing is supported.
- [Setup implementation](https://github.com/google/ax/blob/ac2332829f22360ff97b0ba34d94dd0dd782f17e/internal/workspace/setup.go): Git/files and skills-directory creation are present; declared MCP configuration and skill-registry fetching are not implemented in this path. Missing credentials and bootstrap failures can be logged without aborting command startup.
- [Substrate client](https://github.com/google/ax/blob/ac2332829f22360ff97b0ba34d94dd0dd782f17e/internal/substrate/client.go): requests DATA snapshots and defaults to a developer GCS bucket unless overridden. [Redis example](https://github.com/google/ax/blob/ac2332829f22360ff97b0ba34d94dd0dd782f17e/deploy/redis.yaml): one replica, without a persistent volume.

## Limits

Static review, not a tested AX/Substrate version pair. [v0.3.1](https://github.com/google/ax/releases/tag/v0.3.1) predates the inspected main snapshot. [Roadmap](https://github.com/google/ax/blob/ac2332829f22360ff97b0ba34d94dd0dd782f17e/docs/roadmap.md) contains unshipped work. Schema, documented intent, and default-runner implementation must be assessed separately.

## Connections

- [[systems/Google AX]]
- [[systems/Agent Substrate]]
- [[operations/agent execution substrates]]
- [[operations/durable sessions]]
