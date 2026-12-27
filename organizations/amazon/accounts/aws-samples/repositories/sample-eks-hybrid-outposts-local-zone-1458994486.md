# aws-samples/sample-eks-hybrid-outposts-local-zone

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-hybrid-outposts-local-zone](https://github.com/aws-samples/sample-eks-hybrid-outposts-local-zone)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-hybrid-outposts-local-zone/blob/main/README.md)
- README blob SHA: 5b518d95549e31cdf0f125f5005195c1e10ecc15
- README bytes captured: 22483
- README truncated at capture limit: False
- Repository ID: 1458994486
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Run workloads across AWS Outposts and AWS Local Zones as one Amazon EKS service mesh, with direct connectivity between the two locations through the Outposts local gateway and AWS Direct Connect

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-27T21:50:39+00:00

### Short excerpt (up to 300 words)

> **hostPort east-west gateway, no An AWS Outposts rack Defaults: KMS encryption for

### README headings

- Multi-cluster Amazon EKS service mesh across AWS Outposts and AWS Local Zones
- What gets deployed
- Prerequisites
- Quick start
- 1. Discover your Outposts and Local Zone, and write starter tfvars files
- 2. Add the instance types to stacks/20-clusters/terraform.tfvars (see step 2 below), then deploy all three stacks
- 3. Prove cross-cluster traffic, mTLS, and discovery
- 4. Remove everything
- Step by step
- 1. Network (`stacks/10-network`)
- 2. Clusters (`stacks/20-clusters`)
- stacks/20-clusters/terraform.tfvars
- 3. Mesh (`stacks/30-mesh`)
- 4. Validate
- 5. Direct connectivity between the Outposts and the Local Zone
- Explore the sample workloads
- Repository layout
- Quality checks
- Design decisions
- Security
- Cost
- Versions
- Cleaning up
- Troubleshooting
- Security issues
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Design decisions

> **hostPort east-west gateway, no

### Technology and requirements: Prerequisites

> An AWS Outposts rack

### Limitations and security: Security

> Defaults: KMS encryption for

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 155,529 |
| Shell | 43,610 |
| Makefile | 5,430 |
| Smarty | 2,631 |
| Go Template | 539 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- modules/istio-primary/charts/eastwest-gateway/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-12-20T16:58:56Z
- Last pushed: 2026-12-22T20:28:02Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-hybrid-outposts-local-zone)
- [README](https://github.com/aws-samples/sample-eks-hybrid-outposts-local-zone/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-hybrid-outposts-local-zone/issues)
- [Releases](https://github.com/aws-samples/sample-eks-hybrid-outposts-local-zone/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
