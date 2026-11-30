# baidu/cluster-api-provider-baiducloud

- Company: Baidu
- Account: baidu
- Repository: https://github.com/baidu/cluster-api-provider-baiducloud
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:07:38+00:00

## Project purpose

We can dockerize the binaries and use helm/charts to deploy these three controllers into the cluster later.

## Why this project is used

Kubernetes cluster-api for Baidu Cloud

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/clusterctl/main.go, cmd/manager/main.go, pkg/apis/addtoscheme_cceproviderconfig_v1alpha1.go, pkg/apis/apis.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/baidu/cluster-api-provider-baiducloud/blob/master/README.md
- README SHA: f659363f22b20595b4965636c64fe82ac9e8ea48
- Manifests: Dockerfile, Makefile
- Sampled source files: cmd/clusterctl/main.go, cmd/manager/main.go, pkg/apis/addtoscheme_cceproviderconfig_v1alpha1.go, pkg/apis/apis.go
- Git tree state: captured
- Evidence fingerprint: 4546e23c29f71b68352cb02b64726cecc575de390b80d125469eca5159a56d9b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
