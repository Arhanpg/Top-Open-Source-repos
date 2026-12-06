# microsoft/poolprovider-for-k8s

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/poolprovider-for-k8s](https://github.com/microsoft/poolprovider-for-k8s)
- Default branch: master
- README: [Open upstream README](https://github.com/microsoft/poolprovider-for-k8s/blob/master/README.md)
- README blob SHA: 205aebb093a0b7d7dd5df010f56c01808dacb44f
- README bytes captured: 6989
- README truncated at capture limit: False
- Repository ID: 206719877
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Kubernetes based pool provider implementation for Azure DevOps pipelines

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T00:17:41+00:00

### Short excerpt (up to 300 words)

> When using multi-tenant hosted

### README headings

- k8s-poolprovider
- Introduction
- 1. k8s-poolprovidercrd :
- 2. k8s-certmanager :
- 1. Configure the poolprovider on Kubernetes cluster
- User can configure Azure Kubernetes Cluster using existing setup script -
- Approach 1 - User provides the existing certificates and Key
- Approach 2 - Use Let's Encrypt to create a valid certificate and Key
- Description of option arguments passed in the script
- 2. Add Agent pool configured as Kubernetes poolprovider

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> When using multi-tenant hosted

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 59,790 |
| Shell | 8,880 |
| PowerShell | 3,399 |
| Smarty | 2,938 |
| Dockerfile | 2,710 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- go.mod (capture: captured) — dependency clues: github.com/ghodss/yaml, github.com/golang/glog, github.com/operator-framework/operator-sdk, github.com/spf13/pflag, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, sigs.k8s.io/controller-runtime, stathat.com/c/consistent
- agent-custom/Dockerfile (capture: captured)
- build/Dockerfile (capture: captured)
- agent-custom/win/Dockerfile (capture: captured)
- helm/k8s-certmanager/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 16
- Forks at capture: 6
- Last updated: 2026-10-03T21:19:24Z
- Last pushed: 2025-03-18T10:56:19Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/poolprovider-for-k8s)
- [README](https://github.com/microsoft/poolprovider-for-k8s/blob/master/README.md)
- [Issues](https://github.com/microsoft/poolprovider-for-k8s/issues)
- [Releases](https://github.com/microsoft/poolprovider-for-k8s/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
