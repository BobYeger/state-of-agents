---
title: "AWS EC2 VM hosting: lifecycle, identity, and access"
aliases: []
source_type: "documentation"
status: "verified"
year: null
publication_date: null
publication_date_basis: null
source_updated_date: null
source_updated_date_basis: null
arxiv_id: null
citation_count: null
citation_source: null
citation_snapshot_date: null
citation_lookup: null
authors:
  - "Amazon Web Services"
venue: "AWS Documentation"
url: "https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html"
pdf_url: ""
artifacts: []
verified_date: 2026-10-12
accessed: 2026-10-12
created: 2026-10-12
updated: 2026-10-12
---

# AWS EC2 VM hosting: lifecycle, identity, and access

## Summary

- Stopping an EBS-backed VM preserves EBS disks but clears RAM and instance-store data. Compute usage stops while EBS and some address charges continue. Termination deletes the root disk by default; check `DeleteOnTermination`. [EC2 lifecycle](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html).
- Applications can use temporary credentials from an attached IAM role; scope its permissions to required resources. [EC2 IAM roles](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html).
- Session Manager permits IAM-controlled administration without inbound management ports. Private VPC endpoints are available; SSH and forwarded-port sessions lack Session Manager command logging. [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html).
- This requires SSM Agent, appropriate instance permissions, and outbound HTTPS to the required Systems Manager endpoints or configured interface endpoints. [Prerequisites](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-prerequisites.html).
- KVM and Hyper-V nested guests are supported on listed Intel families, including M7i and C8i. Enable the feature and query regional instance support; latency-sensitive workloads should evaluate bare metal. [Nested virtualization](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/amazon-ec2-nested-virtualization.html).
- Spot interruption warnings are best effort, normally two minutes before stop/termination; hibernation starts immediately. [Spot notices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-instance-termination-notices.html).

## Limitations

Operational documentation, not comparative benchmarks or a total-cost estimate. Instance eligibility and billing rules should be rechecked before deployment. A VM disk is not an application checkpoint or a backup.

## Connections

- [[operations/cloud VM hosting]]
- [[operations/VM lifecycle and recovery]]
- [[operations/VM security and networking]]
- [[operations/agent compute hosting]]

## Notes

- All linked pages were opened and read on 2026-10-12; AWS exposes no publication date on these pages.
- Synthesis implication: use the VM for execution, durable storage for recovery, an explicit workload role for API access, and a separate administration path.
