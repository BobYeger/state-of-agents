---
title: "Google AX"
aliases:
  - "AX agent orchestrator"
created: 2026-10-12
updated: 2026-10-12
tags:
  - infrastructure
  - orchestration
---

# Google AX

AX declares agent execution tasks and prepared environments above [[systems/Agent Substrate]]. It owns task orchestration while Substrate owns the sandbox actors and worker pool. It requires the surrounding Kubernetes/Substrate deployment; it does not provision a home hypervisor or act as a standalone VPS. [[sources/Google AX Repository and Runner Contract]]

## Interface

`Task` describes image, command, resources, environment, and workspace bindings. `Workspace` expresses reusable preparation that each task materializes; `Model` holds provider configuration and credential references. A replaceable runner bridges those definitions to the actual agent process and readiness endpoints. [[sources/Google AX Repository and Runner Contract]]

## What Resume and Readiness Mean

For the inspected AX path, Substrate restores workspace files into a fresh container and the runner starts a **new process tree**. The agent therefore needs file-backed resumable state. The runner remains alive after its command exits, and the control plane does not read the exit status: a running/ready sandbox is not evidence of successful task completion. Add explicit outcome reporting and verification. [[sources/Google AX Repository and Runner Contract]]

## Implementation and Deployment Gaps

At the pinned snapshot, setup creates the skills directory but does not fetch skill registries or materialize declared MCP configuration. Optional environment bootstrap can fail or skip while the task command continues. Validate the resulting environment rather than assuming all declared capabilities were installed. [[sources/Google AX Repository and Runner Contract]]

The example Redis deployment has no persistent volume, and the snapshot bucket default requires replacement with operator-owned storage. These defaults need an explicit recovery/configuration plan. Main and the latest release are different snapshots; no compatible AX/Substrate pair was runtime-tested in this research. [[sources/Google AX Repository and Runner Contract]]

**Assessment — synthesis:** useful research for declarative agent fleets, runner contracts, and separation of scheduling from sandbox execution. For a few agents on a home server or VM, compare its cluster/dependency burden with a simpler host first. The repository warns of major breaking changes; its capacity language is not a validated production benchmark.

## Related

- [[operations/agent execution substrates]]
- [[operations/agent compute hosting]]
- [[operations/durable sessions]]
- [[operations/agent evals]]
- [[maps/Harness Tracker]]
