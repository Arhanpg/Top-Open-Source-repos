# aws/amazon-ecs-cni-plugins

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-ecs-cni-plugins
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:38:28+00:00

## Project purpose

Amazon ECS CNI Plugins is a collection of Container Network Interface(CNI) Plugins used by the Amazon ECS Agent to configure network namespace of containers with Elastic Network Interfaces (ENIs)

## Why this project is used

Networking Plugins repository for ECS Task Networking

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/cihub/seelog, github.com/containernetworking/cni, github.com/coreos/go-iptables, github.com/davecgh/go-spew, github.com/docker/libkv, github.com/golang/mock, github.com/onsi/ginkgo, github.com/onsi/gomega, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/stretchr/testify, github.com/vishvananda/netlink, github.com/vishvananda/netns, go.etcd.io/bbolt, golang.org/x/mod, golang.org/x/sync, golang.org/x/sys, golang.org/x/tools, gopkg.in/yaml.v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: plugins/ecs-bridge/main.go, plugins/eni/main.go, plugins/ipam/main.go, pkg/capabilities/capabilities.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Security disclosures: If you think you’ve found a potential security issue, please do not post it in the Issues. Instead, please follow the instructions here or email AWS security directly.

## Evidence and provenance

- README: https://github.com/aws/amazon-ecs-cni-plugins/blob/master/README.md
- README SHA: 0b954440746a1621840e9824e0f4b60cb077c2f0
- Manifests: go.mod, Makefile, vendor/go.etcd.io/bbolt/Makefile, vendor/github.com/aws/smithy-go/Makefile, vendor/github.com/pkg/errors/Makefile, vendor/github.com/vishvananda/netlink/Makefile
- Sampled source files: plugins/ecs-bridge/main.go, plugins/eni/main.go, plugins/ipam/main.go, pkg/capabilities/capabilities.go
- Git tree state: captured
- Evidence fingerprint: e10fb358f580948faa08f8abbe9b4fe537408cc6edd85f11c804a9686997265c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
