---
title: "VM Isolation Architecture"
created: 2026-10-12
updated: 2026-10-12
tags:
  - infrastructure
  - virtualization
---

# VM Isolation Architecture

Choose the boundary around the agent's executable tools, then choose a compatible host. Isolation includes resources and communication as well as the guest boundary; NIST's server-hypervisor scope separates these responsibilities. [[sources/NIST Hypervisor and Virtual Network Security]]

## Runtime Boundaries

| Mechanism | What the primary documentation establishes | Hosting consequence |
|---|---|---|
| Full VM through KVM/QEMU | Virtual hardware and a guest kernel, unlike LXC's host-kernel sharing | Suitable when tools need their own OS/kernel; budget guest overhead. [[sources/Proxmox VE Host Requirements and Guest Types Docs]], [[sources/Incus Instance Types Docs]] |
| Firecracker microVM | Linux guest on Linux/KVM; one microVM per process; host disk files and TAP networking | A small VMM substrate still needs a surrounding lifecycle and policy service. [[sources/Firecracker Architecture and Production Host Setup]] |
| Kata Containers | OCI/container integration with a guest VM; several Pod containers may share one VM | Check the Pod's actual sharing boundary and bare-metal/nesting requirements. [[sources/Kata Containers Architecture]] |
| gVisor | Independent application syscall implementation through the Sentry and a restricted host interface | Test tool compatibility and performance; host resource and network policy still matter. [[sources/gVisor Security Model]] |
| Ordinary Docker containers | Namespaces/cgroups; daemon control can request access to host files | Treat privileged daemon access as a separate authority. Rootless mode reduces daemon privileges. [[sources/Docker Engine Security and Rootless Mode]] |

These descriptions do not establish a universal security ranking. A VM can still receive dangerous host mounts, credentials, reachable internal services, or broad management authority. A repository worktree separates changes without supplying any of the runtime boundaries above. See [[operations/worktree isolation]] and [[operations/sandboxes]].

## Nesting and Portability

Running a VM inside a cloud VM requires documented nested virtualization support for that precise machine type. Container image compatibility alone is insufficient. Follow [[operations/cloud VM hosting]] for provider eligibility; Kata's own requirements explicitly call for bare metal or nesting. [[sources/Kata Containers Architecture]]

Apple's Virtualization framework uses ARM64 Linux guests on Apple silicon and AMD64 on Intel Macs. Intel application translation inside ARM Linux does not boot an Intel Linux distribution. Nested virtualization additionally has a macOS 15 API and documented M3-or-later requirement, with runtime support checking and explicit enablement. [[sources/Apple Virtualization Linux Guests and Nested Virtualization]]

**Synthesis:** keep separate images for supported architectures, make VM ownership follow trust boundaries, and verify the actual toolchain inside the intended runtime before scaling. VM membership, account membership, and AI-agent identity need not coincide.

## Related

- [[operations/agent compute hosting]]
- [[operations/VM security and networking]]
- [[operations/self-hosted VM hosts]]
- [[operations/VM lifecycle and recovery]]
