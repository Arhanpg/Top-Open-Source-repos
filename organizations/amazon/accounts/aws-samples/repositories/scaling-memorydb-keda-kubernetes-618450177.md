# aws-samples/scaling-memorydb-keda-kubernetes

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/scaling-memorydb-keda-kubernetes](https://github.com/aws-samples/scaling-memorydb-keda-kubernetes)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/scaling-memorydb-keda-kubernetes/blob/main/README.md)
- README blob SHA: 763b9f28bda0ca6efd9d33d3828940d399d5f607
- README bytes captured: 3392
- README truncated at capture limit: False
- Repository ID: 618450177
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T09:02:49+00:00

### Short excerpt (up to 300 words)

> See scripts/keda.sh kubectl apply See CONTRIBUTING for more

### README headings

- Auto-scale Redis based data processing applications using Amazon EKS, Amazon MemoryDB and KEDA
- Installation and Configuration
- Install KEDA in your K8s cluster
- Create environment variables
- Build Proucer and Consumer apps and push them to ECR
- if you're on Mac M1, use: export DOCKER_DEFAULT_PLATFORM=linux/amd64
- for producer
- for consumer
- Deploy the application to Amazon EKS
- check logs
- Auto scaling in action
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install KEDA in your K8s cluster

> See scripts/keda.sh kubectl apply

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 3,990 |
| Dockerfile | 738 |
| Shell | 266 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- consumer/Dockerfile (capture: captured)
- consumer/go.mod (capture: captured) — dependency clues: github.com/go-redis/redis/v8
- producer/Dockerfile (capture: captured)
- producer/go.mod (capture: captured) — dependency clues: github.com/go-redis/redis/v8

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-02-04T23:07:11Z
- Last pushed: 2023-09-29T19:31:22Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/scaling-memorydb-keda-kubernetes)
- [README](https://github.com/aws-samples/scaling-memorydb-keda-kubernetes/blob/main/README.md)
- [Issues](https://github.com/aws-samples/scaling-memorydb-keda-kubernetes/issues)
- [Releases](https://github.com/aws-samples/scaling-memorydb-keda-kubernetes/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
