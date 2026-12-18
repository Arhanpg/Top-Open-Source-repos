# aws/aws-ebpf-sdk-go

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-ebpf-sdk-go
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:45:00+00:00

## Project purpose

Golang based SDK for kernel eBPF operations i.e, load/attach/detach eBPF programs and create/delete/update maps. SDK relies on Unix bpf() system calls.

## Why this project is used

Golang based SDK for kernel eBPF operations i.e, load/attach/detach eBPF programs and create/delete/update maps. SDK relies on Unix bpf() system calls.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, C, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-ebpf-sdk-go, github.com/fatih/color, github.com/golang/mock, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/stretchr/testify, github.com/vishvananda/netlink, github.com/vishvananda/netns, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v3, golang.org/x/sys, gopkg.in/natefinch/lumberjack.v2
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: pkg/btf/btf.go, pkg/cache/cache.go, pkg/cache/cache_test.go, pkg/constants/constants.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.
- Security: If you think you’ve found a potential security issue, please do not post it in the Issues. Instead, please follow the
- Security: instructions here or email AWS security directly.

## Evidence and provenance

- README: https://github.com/aws/aws-ebpf-sdk-go/blob/main/README.md
- README SHA: d44a73cbe098989f65206c408bc18f8c37e19d37
- Manifests: go.mod, Makefile, test/go.mod, test/Makefile
- Sampled source files: pkg/btf/btf.go, pkg/cache/cache.go, pkg/cache/cache_test.go, pkg/constants/constants.go
- Git tree state: captured
- Evidence fingerprint: d9ea2f5ab6a09e87378a885419565d2e1102a014dc72c1d23a7496d483cfbbb3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
