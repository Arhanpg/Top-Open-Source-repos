# aws-samples/sample-graviton-multiarch-build-jenkins

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-graviton-multiarch-build-jenkins](https://github.com/aws-samples/sample-graviton-multiarch-build-jenkins)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-graviton-multiarch-build-jenkins/blob/main/README.md)
- README blob SHA: 49fae7bf989308493e284c11ef582d668eef46b4
- README bytes captured: 12394
- README truncated at capture limit: False
- Repository ID: 1291227445
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Multi-architecture (linux/amd64 + linux/arm64) container image builds on Jenkins using native AWS Graviton agents, decoupled from any specific source-code repository platform.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:13:38+00:00

### Short excerpt (up to 300 words)

> @Library('graviton-multiarch@v1') _ gravitonMultiarchBuild( imageName: ┌─ Orchestration layer (pluggable,

### README headings

- graviton-multiarch-build (Jenkins)
- What this is / is not
- Two core decouplings (where the value comes from)
- Three-layer architecture
- Topology: fan-out → native build → fan-in merge
- Three integration options
- End-user usage (Option A, ~12-line Jenkinsfile)
- Repository layout
- Authentication model: EC2 instance role (no keys, no OIDC)
- Documentation index
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: End-user usage (Option A, ~12-line Jenkinsfile)

> @Library('graviton-multiarch@v1') _ gravitonMultiarchBuild( imageName:

### Architecture and design: Three-layer architecture

> ┌─ Orchestration layer (pluggable,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 17,256 |
| Shell | 7,549 |
| Groovy | 3,662 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-10-13T03:15:05Z
- Last pushed: 2026-07-06T16:15:59Z
- Topics: amazon-ecr, arm64, aws, ci-cd, docker-buildx, graviton, jenkins, multi-arch

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-graviton-multiarch-build-jenkins)
- [README](https://github.com/aws-samples/sample-graviton-multiarch-build-jenkins/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-graviton-multiarch-build-jenkins/issues)
- [Releases](https://github.com/aws-samples/sample-graviton-multiarch-build-jenkins/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
