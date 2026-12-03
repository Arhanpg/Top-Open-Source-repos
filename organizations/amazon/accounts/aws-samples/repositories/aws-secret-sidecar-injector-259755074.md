# aws-samples/aws-secret-sidecar-injector

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-secret-sidecar-injector](https://github.com/aws-samples/aws-secret-sidecar-injector)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-secret-sidecar-injector/blob/master/README.md)
- README blob SHA: 9d41125292c2da4f990045a3a4d966658db44975
- README bytes captured: 5779
- README truncated at capture limit: False
- Repository ID: 259755074
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Kubernetes mutating webhook to fetch secrets from AWS Secrets Manager

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T12:32:15+00:00

### Short excerpt (up to 300 words)

> This project is now

### README headings

- AWS Secret Sidecar Injector
- Announcing the AWS Secrets and Config Provider (ASCP)
- Prerequsites
- Installation
- Deploying mutating webhook to inject the init container
- Accessing the secret
- Creating Secrets
- Rotating Secrets
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> This project is now

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 45,040 |
| Makefile | 4,794 |
| Starlark | 2,895 |
| Python | 2,571 |
| Dockerfile | 1,694 |
| Smarty | 588 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- go.mod (capture: captured) — dependency clues: github.com/aws/aws-sdk-go, golang.org/x/net
- admission-controller/Dockerfile (capture: captured)
- admission-controller/go.mod (capture: captured) — dependency clues: github.com/google/ko, k8s.io/api, k8s.io/apiextensions-apiserver, k8s.io/apimachinery, k8s.io/klog
- secret-operator/Dockerfile (capture: captured)
- secret-operator/go.mod (capture: captured) — dependency clues: github.com/aws/aws-sdk-go, github.com/go-logr/logr, github.com/onsi/ginkgo, github.com/onsi/gomega, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, sigs.k8s.io/controller-runtime

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 145
- Forks at capture: 34
- Last updated: 2026-09-06T11:16:26Z
- Last pushed: 2022-09-08T20:44:19Z
- Topics: aws-eks, aws-secrets-manager, kubernetes, kubernetes-admission-webhook, kubernetes-secrets

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-secret-sidecar-injector)
- [README](https://github.com/aws-samples/aws-secret-sidecar-injector/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-secret-sidecar-injector/issues)
- [Releases](https://github.com/aws-samples/aws-secret-sidecar-injector/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
