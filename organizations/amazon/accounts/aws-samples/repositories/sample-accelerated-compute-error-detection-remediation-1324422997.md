# aws-samples/sample-accelerated-compute-error-detection-remediation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-accelerated-compute-error-detection-remediation](https://github.com/aws-samples/sample-accelerated-compute-error-detection-remediation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-accelerated-compute-error-detection-remediation/blob/main/README.md)
- README blob SHA: e7e9508e4f411fd6b53e205935d95eaee175f346
- README bytes captured: 10958
- README truncated at capture limit: False
- Repository ID: 1324422997
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:19:33+00:00

### Short excerpt (up to 300 words)

> **Node Problem Detector (NPD)** Amazon EKS cluster with

### README headings

- Accelerated Compute Error Detection & Remediation
- How It Works
- Architecture
- Remediation flow per tier
- Prerequisites
- Deployment
- 1. Create namespaces
- 2. Deploy Node Problem Detector
- 3. Build and push the controller image
- 4. Create the controller RBAC (ServiceAccount, roles, bindings)
- 5. Configure IRSA
- 6. Configure and deploy the controller
- Configuration Reference
- Gating replacement behind human approval
- Observability
- Repository Structure
- Development
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How It Works

> **Node Problem Detector (NPD)**

### Technology and requirements: Prerequisites

> Amazon EKS cluster with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 27,365 |
| Shell | 7,677 |
| Dockerfile | 812 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- node-condition-controller/Dockerfile (capture: captured)
- node-condition-controller/go.mod (capture: captured) — dependency clues: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/autoscaling, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/ssm, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-08-10T20:16:27Z
- Last pushed: 2026-08-10T20:18:51Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-accelerated-compute-error-detection-remediation)
- [README](https://github.com/aws-samples/sample-accelerated-compute-error-detection-remediation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-accelerated-compute-error-detection-remediation/issues)
- [Releases](https://github.com/aws-samples/sample-accelerated-compute-error-detection-remediation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
