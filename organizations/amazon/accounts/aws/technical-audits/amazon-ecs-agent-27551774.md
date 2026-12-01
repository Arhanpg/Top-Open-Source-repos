# aws/amazon-ecs-agent

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-ecs-agent
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T08:58:23+00:00

## Project purpose

The Amazon ECS Container Agent is a component of Amazon Elastic Container Service (Amazon ECS) and is responsible for managing containers on behalf of Amazon ECS.

## Why this project is used

Amazon Elastic Container Service Agent

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, PowerShell, Makefile, Dockerfile, Roff, C, Python, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Azure/go-ansiterm, github.com/Microsoft/go-winio, github.com/Microsoft/hcsshim, github.com/NVIDIA/go-nvml, github.com/aws/amazon-ecs-agent/ecs-agent, github.com/aws/amazon-ecs-agent/ecs-agent/daemonimages/csidriver, github.com/aws/aws-sdk-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/feature/s3/manager, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/cloudwatchlogs, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/ecr, github.com/aws/aws-sdk-go-v2/service/ecs, github.com/aws/aws-sdk-go-v2/service/fsx, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/secretsmanager, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/ssm, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/awslabs/go-config-generator-for-fluentd-and-fluentbit, github.com/cespare/xxhash/v2, github.com/cihub/seelog, github.com/cilium/ebpf, github.com/container-storage-interface/spec, github.com/containerd/cgroups/v3, github.com/containerd/containerd, github.com/containerd/errdefs, github.com/containerd/log, github.com/containernetworking/cni, github.com/containernetworking/plugins, github.com/coreos/go-systemd, github.com/coreos/go-systemd/v22, github.com/deniswernert/udev, github.com/didip/tollbooth, github.com/distribution/reference, github.com/docker/docker, github.com/docker/go-connections, github.com/docker/go-plugins-helpers, github.com/docker/go-units, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/fsouza/go-dockerclient, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/godbus/dbus/v5, github.com/gogo/protobuf, github.com/golang/groupcache, github.com/golang/mock, github.com/golang/protobuf, github.com/google/go-cmp, github.com/google/gofuzz, github.com/google/uuid, github.com/gorilla/mux, github.com/gorilla/websocket, github.com/hashicorp/errwrap, github.com/hashicorp/go-multierror, github.com/hectane/go-acl, github.com/jmespath/go-jmespath, github.com/json-iterator/go, github.com/klauspost/compress, github.com/moby/patternmatcher, github.com/moby/sys/sequential, github.com/moby/sys/user, github.com/moby/sys/userns, github.com/moby/term, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/morikuni/aec, github.com/munnerz/goautoneg, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/opencontainers/runtime-spec, github.com/pandatix/go-abnf, github.com/patrickmn/go-cache, github.com/pborman/uuid, github.com/pkg/errors, github.com/prometheus/client_model, github.com/prometheus/common, github.com/sirupsen/logrus, github.com/stretchr/testify, github.com/vishvananda/netlink, github.com/vishvananda/netns, github.com/x448/float16, go.etcd.io/bbolt, go.opencensus.io, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/sdk/metric, go.opentelemetry.io/otel/trace, go.uber.org/goleak, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/exp, golang.org/x/mod, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time, golang.org/x/tools, google.golang.org/genproto/googleapis/rpc
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ecs-agent/daemonimages/csidriver/main.go, misc/exec-command-agent-test/kill/main.go, misc/exec-command-agent-test/sleep/main.go, agent/app/agent.go

## Setup and usage

- Usage: The best source of information on running this software is the
- Usage: Amazon ECS documentation.
- Advanced Usage: The Amazon ECS Container Agent supports a number of configuration options, most of which should be set through
- Advanced Usage: environment variables.

## Limitations and caveats

- Security disclosures: If you think you’ve found a potential security issue, please do not post it in the Issues. Instead, please follow the instructions here or email AWS security directly.

## Evidence and provenance

- README: https://github.com/aws/amazon-ecs-agent/blob/master/README.md
- README SHA: 3e8cc2084c00762c16a0c6988533210bf43b60e2
- Manifests: Makefile, agent/go.mod, aws-sdk-go-v2/Dockerfile, ecs-agent/go.mod, ecs-init/go.mod, misc/certs/Dockerfile
- Sampled source files: ecs-agent/daemonimages/csidriver/main.go, misc/exec-command-agent-test/kill/main.go, misc/exec-command-agent-test/sleep/main.go, agent/app/agent.go
- Git tree state: captured
- Evidence fingerprint: 0f7891aab38078770c89b142f3783871dcb3472f58926ec7a67784ab5a5db4d1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
