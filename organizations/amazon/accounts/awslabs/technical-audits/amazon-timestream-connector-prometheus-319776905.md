# awslabs/amazon-timestream-connector-prometheus

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-timestream-connector-prometheus
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:31:18+00:00

## Project purpose

The Prometheus Connector receives and sends time series data between Prometheus and Amazon Timestream through Prometheus' remote write and remote read protocols.

## Why this project is used

The Prometheus Connector receives and sends time series data between Prometheus and Amazon Timestream through Prometheus' remote write and remote read protocols.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Microsoft/go-winio, github.com/alecthomas/kingpin/v2, github.com/alecthomas/units, github.com/aws/aws-lambda-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/endpoint-discovery, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/aws-sdk-go-v2/service/timestreamquery, github.com/aws/aws-sdk-go-v2/service/timestreamwrite, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/containerd/errdefs, github.com/containerd/errdefs/pkg, github.com/containerd/log, github.com/davecgh/go-spew, github.com/dennwc/varint, github.com/distribution/reference, github.com/docker/docker, github.com/docker/go-connections, github.com/docker/go-units, github.com/felixge/httpsnoop, github.com/go-kit/log, github.com/go-logfmt/logfmt, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/gogo/protobuf, github.com/golang/protobuf, github.com/golang/snappy, github.com/google/go-cmp, github.com/grafana/regexp, github.com/grpc-ecosystem/grpc-gateway, github.com/klauspost/compress, github.com/moby/docker-image-spec, github.com/moby/sys/atomicwriter, github.com/moby/term, github.com/morikuni/aec, github.com/munnerz/goautoneg, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/prometheus/prometheus, github.com/stretchr/objx, github.com/stretchr/testify, github.com/xhit/go-str2duration/v2, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, go.uber.org/atomic, go.yaml.in/yaml/v2, golang.org/x/net, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/yaml.v3, gotest.tools/v3
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, configuration.go, correctness/correctness_test.go, correctness/mockmetheus.go

## Setup and usage

- Quick Start: The following steps use one-click deployment to deploy the connector as a Lambda function along
- Quick Start: 1. Prerequisites are met.
- Quick Start: 2. Prometheus is configured, minimum version 2.0.0.
- Quick Start: 3. Deploy with one click deployment: serverless/DEVELOPER_README.md#deployment.
- Quick Start: 4. Update remote_read and remote_write values in prometheus.yml to the resources created by the deployment: serverless/DEVELOPER_README.md#configure-prometheus.
- Quick Start: 5. Verify the Prometheus connector is working.

## Limitations and caveats

- Unsupported Temporary Security Credentials: All Prometheus requests sent to the Prometheus Connector will be authorized through the AWS SDK for Go. The Prometheus Connector only supports passing the IAM user access key and the IAM user secret access key through the basic authentication header.
- Unsupported Temporary Security Credentials: It is recommended to regularly rotate IAM user access keys.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-timestream-connector-prometheus/blob/main/README.md
- README SHA: 78392ce2262effead3491cd62571d59ae8be9b3c
- Manifests: Dockerfile, go.mod, correctness/go.mod
- Sampled source files: main.go, configuration.go, correctness/correctness_test.go, correctness/mockmetheus.go
- Git tree state: captured
- Evidence fingerprint: 362b4728103f2d27bb35f2e5963a889af3212cd946d0943b54ae160c30d23d0f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
