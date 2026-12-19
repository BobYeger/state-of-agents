---
title: "Cloud VM Hosting"
created: 2026-10-12
updated: 2026-10-12
tags:
  - infrastructure
  - cloud
---

# Cloud VM Hosting

Provider selection depends on the exact instance, disk, identity, access, and recovery design. The documented distinctions below were checked on **2026-10-12**; recheck eligibility and current costs for the chosen region before deployment.

## Constraints That Change the Design

| Provider | Idle lifecycle and persistence | Administration and workload identity | Nested guests |
|---|---|---|---|
| AWS EC2 | Stopping EBS-backed instances retains EBS; RAM and instance-store data are lost. Attached resources can keep charging; root EBS deletion on termination is configurable. | Session Manager avoids inbound management ports; attach a scoped IAM role for temporary workload credentials. | Supported on specifically listed Intel families, with explicit enablement. |
| Google Compute Engine | Stopped Spot VMs retain billed persistent disks; auto-delete flags govern disk removal on deletion. | IAP tunnels reach VMs without external IPs; service-account authorization depends on both IAM and access scopes. | Linux KVM on eligible types; excludes Arm, E2, memory-optimized, and most AMD types, with N4D an exception. |
| Azure | A stopped but allocated VM is still compute-billed. Deallocation ends compute billing while supporting resources can remain billed. | Bastion uses the VM's private IP; managed identities still need resource authorization. Fully private Bastion has additional tier/connectivity requirements. | Verify the series; Dsv5 supports it, Arm Dpsv5 does not. |
| Hetzner Cloud | Powering off does not end server billing; deletion does. Other storage/address/traffic charges have their own rules. | Private-network-only servers are possible; plan the remote administration and secret mechanism explicitly. | Cloud servers do not support nested virtualization; dedicated vCPU is not bare metal. |

Evidence and precise URLs: [[sources/AWS EC2 VM Hosting Lifecycle Identity and Access]], [[sources/Google Compute Engine VM Hosting and Nested Virtualization]], [[sources/Azure VM Hosting Billing Private Access and Identity]], [[sources/Hetzner Cloud VM Billing Architecture and Hosting Constraints]].

## Interruptible Workers

AWS Spot notices are best effort, normally two minutes before stop/termination, with immediate hibernation. Google's current Spot documentation distinguishes configurable preemption notice from its best-effort shutdown period and offers no SLA. Design checkpoints continuously rather than depending on a final warning. [[sources/AWS EC2 VM Hosting Lifecycle Identity and Access]], [[sources/Google Compute Engine VM Hosting and Nested Virtualization]]

**Synthesis:** start persistent, interactive workloads on capacity whose interruption behavior meets the requirement. Use interruptible workers for work that can resume or retry from durable state. Separate worker replacement from task ownership so an old and replacement worker cannot independently perform the same irreversible action.

## Deployment Questions

Record the selected region/type and CPU architecture; eligible virtualization features; disk deletion flags; administration path and its prerequisites; workload role; explicit outbound access; backup location; idle billing behavior; and measured tool compatibility. Compare complete quotes rather than unrelated headline instance prices. This research establishes constraints, not a performance or price winner.

## Related

- [[operations/agent compute hosting]]
- [[operations/VM isolation architecture]]
- [[operations/VM security and networking]]
- [[operations/VM lifecycle and recovery]]
