# awslabs/amazon-ecr-containerd-resolver

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-ecr-containerd-resolver
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:06:10+00:00

## Project purpose

The Amazon ECR containerd resolver is an implementation of a containerd Resolver, Fetcher, and Pusher that can pull images from Amazon ECR and push images to Amazon ECR using the Amazon ECR API instead of the Docker Registry API.

## Why this project is used

The Amazon ECR containerd resolver is an implementation of a containerd Resolver and Fetcher that can pull images from and push images to Amazon ECR using the Amazon ECR API instead of the Docker Registry API.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Microsoft/go-winio, github.com/Microsoft/hcsshim, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/ecr, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/containerd/cgroups, github.com/containerd/console, github.com/containerd/containerd, github.com/containerd/continuity, github.com/containerd/fifo, github.com/containerd/log, github.com/containerd/ttrpc, github.com/containerd/typeurl, github.com/davecgh/go-spew, github.com/docker/go-events, github.com/docker/go-units, github.com/gogo/googleapis, github.com/gogo/protobuf, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/uuid, github.com/htcat/htcat, github.com/klauspost/compress, github.com/moby/locker, github.com/moby/sys/mountinfo, github.com/moby/sys/signal, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/opencontainers/runc, github.com/opencontainers/runtime-spec, github.com/opencontainers/selinux, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/sirupsen/logrus, github.com/stretchr/testify, go.opencensus.io, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/yaml.v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: example/ecr-copy/main.go, example/ecr-pull/main.go, example/ecr-push/main.go, ecr/base.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-ecr-containerd-resolver/blob/master/README.md
- README SHA: aadaa06ca159711ba4cbc15267d232d88b3f5bb7
- Manifests: go.mod, Makefile
- Sampled source files: example/ecr-copy/main.go, example/ecr-pull/main.go, example/ecr-push/main.go, ecr/base.go
- Git tree state: captured
- Evidence fingerprint: d369923e5f6a37aa232eb033ad50b97817a456b13fd652f62cb46dcc1cac6ed7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
