# aws-samples/sample-agentic-s3files-s3vectors

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-s3files-s3vectors](https://github.com/aws-samples/sample-agentic-s3files-s3vectors)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-s3files-s3vectors/blob/main/README.md)
- README blob SHA: 8967b3e9ce7673de68c4a726d1323fb918c28c33
- README bytes captured: 25324
- README truncated at capture limit: False
- Repository ID: 1453129476
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:31:47+00:00

### Short excerpt (up to 300 words)

> envsubst < config_files/eksctl_cluster.yaml | S3 Files mounts on An AWS account and The dashboard and its

### README headings

- InvoiceIQ: an agentic invoice pipeline on Amazon S3 Files and Amazon S3 Vectors
- Prerequisites
- Module 1 — Set up
- 1.1 Clone and configure
- 1.2 Deploy the supporting infrastructure
- 1.3 Create the EKS cluster (about 15–20 minutes)
- 1.4 Build the container images (about 10 minutes)
- 1.5 Seed the vector memory and stage the sample invoices
- Module 2 — Amazon S3 Files on Amazon EKS
- 2.1 Create the file system and mount targets
- 2.2 Install the EFS CSI driver
- 2.3 Mount with dynamic provisioning
- 2.4 Deploy the dashboard and four agents
- 2.5 Create the pipeline directories and verify the mount
- 2.6 Open the dashboard
- Module 3 — Build the pipeline
- 3.1 See the pipeline
- 3.2 Build the validator agent
- 3.3 Upload invoices and watch
- 3.4 Trace the handoffs, then prove the agents are disposable
- Module 4 — Vector memory
- 4.1 Explore the memory
- 4.2 Catch the anomalies
- 4.3 Going further
- Cleanup
- Troubleshooting
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: 1.3 Create the EKS cluster (about 15–20 minutes)

> envsubst < config_files/eksctl_cluster.yaml |

### Getting started and usage: 2.2 Install the EFS CSI driver

> S3 Files mounts on

### Technology and requirements: Prerequisites

> An AWS account and

### Limitations and security: Security

> The dashboard and its

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 71,026 |
| TypeScript | 38,951 |
| CSS | 15,430 |
| Shell | 10,786 |
| JavaScript | 5,580 |
| Dockerfile | 1,776 |
| HTML | 296 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- containers/classifier/Dockerfile (capture: captured)
- containers/classifier/requirements.txt (capture: captured) — dependency clues: strands-agents
- containers/embedder/Dockerfile (capture: captured)
- containers/embedder/requirements.txt (capture: captured) — dependency clues: boto3
- containers/extractor/Dockerfile (capture: captured)
- containers/extractor/requirements.txt (capture: captured) — dependency clues: strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-12-05T12:28:55Z
- Last pushed: 2026-11-17T19:30:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-s3files-s3vectors)
- [README](https://github.com/aws-samples/sample-agentic-s3files-s3vectors/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-s3files-s3vectors/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-s3files-s3vectors/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
