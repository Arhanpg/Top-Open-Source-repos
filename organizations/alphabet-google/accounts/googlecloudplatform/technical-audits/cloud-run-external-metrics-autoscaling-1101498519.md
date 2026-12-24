# GoogleCloudPlatform/cloud-run-external-metrics-autoscaling

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-run-external-metrics-autoscaling
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:33:48+00:00

## Project purpose

The Cloud Run External Metrics Autoscaling (CREMA) project leverages KEDA to provide autoscaling for Cloud Run services and worker pools. This guide will walk you through the deployment of Cloud Run's pre-built CREMA container image.

## Why this project is used

Cloud Run External Metrics Autoscaling (CREMA) leverages KEDA to provide autoscaling for Cloud Run services and worker pools based on external metrics (such as Kafka lag, Pub/Sub queue depth, or Prometheus)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, HCL, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/logging, cloud.google.com/go/longrunning, cloud.google.com/go/monitoring, cloud.google.com/go/parametermanager, cloud.google.com/go/secretmanager, cloud.google.com/go/spanner, cloud.google.com/go/storage, dario.cat/mergo, filippo.io/edwards25519, github.com/Azure/azure-amqp-common-go/v4, github.com/Azure/azure-kusto-go/azkustodata, github.com/Azure/azure-sdk-for-go/sdk/azcore, github.com/Azure/azure-sdk-for-go/sdk/azidentity, github.com/Azure/azure-sdk-for-go/sdk/internal, github.com/Azure/azure-sdk-for-go/sdk/messaging/azeventhubs/v2, github.com/Azure/azure-sdk-for-go/sdk/messaging/azservicebus, github.com/Azure/azure-sdk-for-go/sdk/monitor/azquery, github.com/Azure/azure-sdk-for-go/sdk/storage/azblob, github.com/Azure/azure-sdk-for-go/sdk/storage/azqueue/v2, github.com/Azure/go-amqp, github.com/AzureAD/microsoft-authentication-library-for-go, github.com/ClickHouse/ch-go, github.com/ClickHouse/clickhouse-go/v2, github.com/DataDog/datadog-api-client-go/v2, github.com/DataDog/zstd, github.com/GoogleCloudPlatform/grpc-gcp-go/grpcgcp, github.com/GoogleCloudPlatform/opentelemetry-operations-go/detectors/gcp, github.com/GoogleCloudPlatform/opentelemetry-operations-go/exporter/metric, github.com/GoogleCloudPlatform/opentelemetry-operations-go/internal/resourcemapping, github.com/Huawei/gophercloud, github.com/IBM/sarama, github.com/InfluxCommunity/influxdb3-go/v2, github.com/Masterminds/semver/v3, github.com/andybalholm/brotli, github.com/apache/arrow-go/v18, github.com/apache/cassandra-gocql-driver/v2, github.com/apapsch/go-jsonmerge/v2, github.com/arangodb/go-driver/v2, github.com/arangodb/go-velocypack, github.com/aws/aws-msk-iam-sasl-signer-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/amp, github.com/aws/aws-sdk-go-v2/service/cloudwatch, github.com/aws/aws-sdk-go-v2/service/dynamodb, github.com/aws/aws-sdk-go-v2/service/dynamodbstreams, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/endpoint-discovery, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/kinesis, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sqs, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/beanstalkd/go-beanstalk, github.com/beorn7/perks, github.com/bradleyfalzon/ghinstallation/v2, github.com/cenkalti/backoff/v5, github.com/cespare/xxhash/v2, github.com/clipperhouse/uax29/v2, github.com/cncf/xds/go, github.com/coreos/go-semver, github.com/coreos/go-systemd/v22, github.com/davecgh/go-spew, github.com/dchest/siphash, github.com/dennwc/varint, github.com/dysnix/predictkube-libs, github.com/dysnix/predictkube-proto, github.com/eapache/go-resiliency, github.com/elastic/elastic-transport-go/v8, github.com/elastic/go-elasticsearch/v9, github.com/emicklei/go-restful/v3, github.com/envoyproxy/go-control-plane/envoy, github.com/envoyproxy/protoc-gen-validate, github.com/evanphx/json-patch/v5, github.com/expr-lang/expr, github.com/facebookgo/clock, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/gabriel-vasile/mimetype, github.com/go-faster/city, github.com/go-faster/errors, github.com/go-jose/go-jose/v4, github.com/go-kivik/kivik/v4, github.com/go-logr/logr
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: metric-provider/main.go, metric-provider/server/server.go, metric-provider/server/server_test.go, metric-provider/api/crema_config.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Compatibility: This project currently depends on **KEDA v2.21**. The included table lists various KEDA scalers and their compatibility for use with Cloud Run.
- Compatibility: | Scalers | Cloud Run Compatible | Notes |
- Compatibility: |:------------------------------------------------------------------------------------------|:---------------------|:------------------------------|
- Compatibility: | Apache Kafka | Verified | |
- Compatibility: | Cron | Verified | |
- Compatibility: | GCP Pub/Sub | Verified | |
- Compatibility: | GCP Stackdriver | Verified | |
- Compatibility: | Github Runner Scaler | Verified | |

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-run-external-metrics-autoscaling/blob/main/README.md
- README SHA: 77cf0265f2765d05085bab8ffaa6afa3741a06ae
- Manifests: Dockerfile, metric-provider/go.mod
- Sampled source files: metric-provider/main.go, metric-provider/server/server.go, metric-provider/server/server_test.go, metric-provider/api/crema_config.go
- Git tree state: captured
- Evidence fingerprint: 9d2de039d9c4ca9c0c10692d6f0a724ed04fc1d07007a8413f27a6c31ba77868

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
