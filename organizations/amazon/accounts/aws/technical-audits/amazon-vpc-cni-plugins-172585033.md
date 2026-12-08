# aws/amazon-vpc-cni-plugins

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-vpc-cni-plugins
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:53:12+00:00

## Project purpose

VPC CNI plugins for Amazon ECS and Amazon EKS.

## Why this project is used

VPC CNI plugins for Amazon ECS and EKS.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Microsoft/go-winio, github.com/Microsoft/hcsshim, github.com/cihub/seelog, github.com/containerd/cgroups/v3, github.com/containerd/errdefs, github.com/containernetworking/cni, github.com/coreos/go-iptables, github.com/davecgh/go-spew, github.com/golang/groupcache, github.com/golang/protobuf, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/sirupsen/logrus, github.com/stretchr/testify, github.com/vishvananda/netlink, github.com/vishvananda/netns, go.opencensus.io, golang.org/x/mod, golang.org/x/sys, golang.org/x/tools, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/yaml.v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: plugins/aws-appmesh/main.go, plugins/ecs-serviceconnect/main.go, plugins/vpc-branch-eni/main.go, plugins/vpc-bridge/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Security disclosures: If you think you’ve found a potential security issue, please do not post it in the Issues. Instead, please follow the instructions here or email AWS security directly.

## Evidence and provenance

- README: https://github.com/aws/amazon-vpc-cni-plugins/blob/master/README.md
- README SHA: f029f716664d2723a681eb4942b224d5ef845733
- Manifests: go.mod, Makefile, vendor/go.opencensus.io/Makefile, vendor/github.com/Microsoft/hcsshim/Makefile, vendor/github.com/pkg/errors/Makefile, vendor/github.com/vishvananda/netlink/Makefile
- Sampled source files: plugins/aws-appmesh/main.go, plugins/ecs-serviceconnect/main.go, plugins/vpc-branch-eni/main.go, plugins/vpc-bridge/main.go
- Git tree state: captured
- Evidence fingerprint: b7b14d285b947df8ebf6e49b2cbb45ec33975ac45713bab271509a3e95d35a1a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
