# awslabs/cfn-ecr-aws-soci-index-builder

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/cfn-ecr-aws-soci-index-builder
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T10:01:02+00:00

## Project purpose

This AWS solution automates the generation of Seekable OCI (SOCI) index artifacts and stores them in Amazon ECR. It provides an easy way for customers to try SOCI technology to lazily load container images.

## Why this project is used

This AWS solution automates the generation of Seekable OCI (SOCI) index artifacts and stores them in Amazon ECR. It provides an easy way for customers to try SOCI technology to lazily load container images.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Python, Shell, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cyphar.com/go-pathrs, github.com/AdaLogics/go-fuzz-headers, github.com/AdamKorcz/go-118-fuzz-build, github.com/Microsoft/go-winio, github.com/Microsoft/hcsshim, github.com/aws/aws-lambda-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/ecr, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/awslabs/soci-snapshotter, github.com/cespare/xxhash/v2, github.com/containerd/cgroups, github.com/containerd/containerd, github.com/containerd/containerd/api, github.com/containerd/continuity, github.com/containerd/errdefs, github.com/containerd/fifo, github.com/containerd/log, github.com/containerd/platforms, github.com/containerd/ttrpc, github.com/containerd/typeurl/v2, github.com/cyphar/filepath-securejoin, github.com/distribution/reference, github.com/docker/go-events, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/gogo/protobuf, github.com/golang/groupcache, github.com/google/flatbuffers, github.com/google/go-cmp, github.com/google/uuid, github.com/klauspost/compress, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/moby/locker, github.com/moby/sys/mountinfo, github.com/moby/sys/sequential, github.com/moby/sys/signal, github.com/moby/sys/user, github.com/moby/sys/userns, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/opencontainers/runtime-spec, github.com/opencontainers/selinux, github.com/pelletier/go-toml/v2, github.com/pkg/errors, github.com/rs/xid, github.com/rs/zerolog, github.com/sirupsen/logrus, go.etcd.io/bbolt, go.opencensus.io, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, oras.land/oras-go/v2
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: dependency-licenses.sh, functions/source/ecr-image-action-event-filtering/ecr_image_action_event_filtering_lambda_function.py, functions/source/soci-index-generator-lambda/events/ecr_image_action.go, functions/source/soci-index-generator-lambda/handler.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/cfn-ecr-aws-soci-index-builder/blob/main/README.md
- README SHA: 0601a5f40b1faef240a602865f1e9312549a93f4
- Manifests: functions/source/soci-index-generator-lambda/Dockerfile, functions/source/soci-index-generator-lambda/go.mod, functions/source/soci-index-generator-lambda/Makefile, functions/source/soci-index-generator-lambda/vendor/go.opencensus.io/Makefile, functions/source/soci-index-generator-lambda/vendor/go.etcd.io/bbolt/Makefile, functions/source/soci-index-generator-lambda/vendor/go.opentelemetry.io/otel/Makefile
- Sampled source files: dependency-licenses.sh, functions/source/ecr-image-action-event-filtering/ecr_image_action_event_filtering_lambda_function.py, functions/source/soci-index-generator-lambda/events/ecr_image_action.go, functions/source/soci-index-generator-lambda/handler.go
- Git tree state: captured
- Evidence fingerprint: e68d9400fa4f9985606d3e27296b56af05844a9ee8cc0e9857d520a461b93286

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
