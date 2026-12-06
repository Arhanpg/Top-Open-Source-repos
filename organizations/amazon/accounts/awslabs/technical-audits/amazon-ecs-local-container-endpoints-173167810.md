# awslabs/amazon-ecs-local-container-endpoints

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-ecs-local-container-endpoints
- Default branch: mainline
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:01:37+00:00

## Project purpose

Amazon ECS Local Container Endpoints ====================================

## Why this project is used

A container that provides local versions of the ECS Task Metadata Endpoint and ECS Task IAM Roles Endpoint.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, JavaScript, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/aws-codebuild, @aws-cdk/aws-codepipeline, @aws-cdk/aws-codepipeline-actions, @aws-cdk/aws-ec2, @aws-cdk/aws-ecr, @aws-cdk/aws-ecs, @aws-cdk/aws-iam, @aws-cdk/core, @types/node, github.com/Microsoft/go-winio, github.com/aws/amazon-ecs-agent/agent, github.com/aws/aws-sdk-go, github.com/awslabs/go-config-generator-for-fluentd-and-fluentbit, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/cihub/seelog, github.com/cilium/ebpf, github.com/containerd/cgroups, github.com/containerd/log, github.com/containernetworking/cni, github.com/containernetworking/plugins, github.com/coreos/go-systemd/v22, github.com/davecgh/go-spew, github.com/distribution/reference, github.com/docker/docker, github.com/docker/go-connections, github.com/docker/go-units, github.com/fatih/structs, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/godbus/dbus/v5, github.com/gogo/protobuf, github.com/golang/mock, github.com/golang/protobuf, github.com/google/uuid, github.com/gorilla/mux, github.com/hectane/go-acl, github.com/jmespath/go-jmespath, github.com/matttproud/golang_protobuf_extensions, github.com/moby/term, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/opencontainers/runtime-spec, github.com/pborman/uuid, github.com/peterbourgon/mergemap, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/sirupsen/logrus, github.com/stretchr/testify, github.com/vishvananda/netlink, github.com/vishvananda/netns, go.etcd.io/bbolt, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/trace, golang.org/x/net, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/protobuf, gopkg.in/yaml.v2, gopkg.in/yaml.v3, gotest.tools/v3, typescript
- Build/package tools: Docker build configuration, Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, infra/pipeline.ts, integ/credentials/credentials_test.go, integ/metadata/v2_test.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Security disclosures: If you think you’ve found a potential security issue, please do not post it in the Issues. Instead, please follow the instructions here or email AWS security directly at aws-security@amazon.com.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-ecs-local-container-endpoints/blob/mainline/README.md
- README SHA: ee29d0483c832442579973c2262f6a7842374931
- Manifests: Dockerfile, go.mod, Makefile, infra/package.json, integ/Dockerfile
- Sampled source files: main.go, infra/pipeline.ts, integ/credentials/credentials_test.go, integ/metadata/v2_test.go
- Git tree state: captured
- Evidence fingerprint: 8a9ad5cc2fd207a01a4f7a011b132d33684604cb7cb855068d66e5f896bd4c5d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
