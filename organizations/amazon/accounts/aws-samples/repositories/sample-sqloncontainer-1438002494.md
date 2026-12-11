# aws-samples/sample-SQLonContainer

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-SQLonContainer](https://github.com/aws-samples/sample-SQLonContainer)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-SQLonContainer/blob/main/README.md)
- README blob SHA: 7cc451f7bbc3a30645ee5ea6688c213cf6548511
- README bytes captured: 11488
- README truncated at capture limit: False
- Repository ID: 1438002494
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:21:22+00:00

### Short excerpt (up to 300 words)

> If you don't already Install these locally and The SA password is

### README headings

- SQLonContainer
- Repository layout
- What gets deployed
- Prerequisites
- Before you deploy: update values for your environment
- Quick start
- 1. Install Helm
- Stable Helm 3 (recommended):
- Verify
- 2. Create the EKS cluster
- 3. Create the SA credentials secret manually (one-time)
- 4. Run the AWS/EKS setup script
- 5. Deploy SQL Server with Helm
- 6. Connect
- Get the NLB DNS name
- Connect as sa (password comes from the secret you created)
- IRSA role (manual alternative)
- Policy: allow reading the mssql/* secrets
- Role with OIDC trust scoped to the mssql-sa service account
- Troubleshooting
- Configuration
- Network access
- sql-server-k8s/helm/mssql/values.yaml
- Security notes
- Disclaimer

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install Helm

> If you don't already

### Technology and requirements: Prerequisites

> Install these locally and

### Limitations and security: Security notes

> The SA password is

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 7,146 |
| Go Template | 434 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- sql-server-k8s/helm/mssql/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-05T16:38:57Z
- Last pushed: 2026-10-29T06:37:00Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-SQLonContainer)
- [README](https://github.com/aws-samples/sample-SQLonContainer/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-SQLonContainer/issues)
- [Releases](https://github.com/aws-samples/sample-SQLonContainer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
