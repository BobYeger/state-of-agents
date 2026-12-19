---
title: "Agent Substrate repository and runtime semantics"
source_type: "repository"
kind: "agent-execution-substrate"
status: "verified"
publication_date: null
publication_date_basis: "repository snapshot rather than publication"
authors:
  - "Agent Substrate maintainers"
venue: "Official Agent Substrate repository"
url: "https://github.com/agent-substrate/substrate"
repository_commit: "c4129c94bca0b66462d79d3a398af4ce77548f79"
repository_commit_date: "2026-10-12"
accessed: 2026-10-12
created: 2026-10-12
updated: 2026-10-12
---

# Agent Substrate Repository and Runtime Semantics

## Evidence at the Pinned Commit

- [README](https://github.com/agent-substrate/substrate/blob/c4129c94bca0b66462d79d3a398af4ce77548f79/README.md): multiplexes actors over reusable Kubernetes workers and routes traffic. Pre-1.0, without backward-compatibility guarantees. Density and latency figures are maintainer claims, not independently reproduced results.
- [Glossary](https://github.com/agent-substrate/substrate/blob/c4129c94bca0b66462d79d3a398af4ce77548f79/docs/glossary.md): snapshot fidelities are `VOLUMES`, `ROOTFS`, and `MEMORY`; `preferredFidelity` is a best-effort ceiling. Pause retains local state; Suspend uploads state externally. `ROOTFS` is microVM-only.
- [API guide](https://github.com/agent-substrate/substrate/blob/c4129c94bca0b66462d79d3a398af4ce77548f79/docs/api-guide.md): external volumes are outside snapshots/rollback. Eviction requires a harness Suspend call; progress since the last successful snapshot can be lost. Removing borrowed snapshot tags can break clone restoration.
- [Security status](https://github.com/agent-substrate/substrate/blob/c4129c94bca0b66462d79d3a398af4ce77548f79/docs/security.md): sandboxing, isolated networking, and component mTLS are implemented. Restore/actor authorization, per-actor encryption, comprehensive quotas, and node blast-radius controls remain incomplete. Human authorization belongs to the application.
- Implemented backends include [gVisor runsc](https://github.com/agent-substrate/substrate/blob/c4129c94bca0b66462d79d3a398af4ce77548f79/cmd/ateom-gvisor/runsc.go) and [Cloud Hypervisor with a Kata guest](https://github.com/agent-substrate/substrate/blob/c4129c94bca0b66462d79d3a398af4ce77548f79/cmd/ateom-microvm/main.go), including [microVM restoration](https://github.com/agent-substrate/substrate/blob/c4129c94bca0b66462d79d3a398af4ce77548f79/cmd/ateom-microvm/restore.go).
- [Local microVM setup](https://github.com/agent-substrate/substrate/blob/c4129c94bca0b66462d79d3a398af4ce77548f79/docs/dev/microvm-local.md): requires usable Linux KVM through physical or nested virtualization; its Mac development path uses Lima and M3-or-newer hardware.

## Limits

Static documentation/code review, not a deployment test or security audit. [Architecture](https://github.com/agent-substrate/substrate/blob/c4129c94bca0b66462d79d3a398af4ce77548f79/docs/architecture.md) explicitly contains aspirational material. These semantics must not be substituted for a consumer's configured snapshot policy or another project's older API.

## Connections

- [[systems/Agent Substrate]]
- [[systems/Google AX]]
- [[operations/agent execution substrates]]
- [[operations/VM lifecycle and recovery]]
- [[operations/VM security and networking]]
