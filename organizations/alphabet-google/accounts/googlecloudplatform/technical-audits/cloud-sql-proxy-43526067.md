# GoogleCloudPlatform/cloud-sql-proxy

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-sql-proxy
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:24:50+00:00

## Project purpose

> [!WARNING] > **Go versions 1.25.2 and 1.24.8 are NOT compatible with Cloud Auth Proxy.** > > An update to the Go version 1.25.2 and Go 1.24.8 breaks SAN verificaton. This is because Cloud SQL includes a trailing dot in the DNS name within the certificate's Subject Alternative Name (SAN), which the above Go versions reject as a malformed DNS name. > > For more details, please see the related Go issue: crypto/x509: quadratic complexity when checking name constraints .

## Why this project is used

A utility for connecting securely to your Cloud SQL instances

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Dockerfile, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/cloudsqlconn, cloud.google.com/go/compute/metadata, cloud.google.com/go/monitoring, cloud.google.com/go/sql, cloud.google.com/go/trace, contrib.go.opencensus.io/exporter/prometheus, contrib.go.opencensus.io/exporter/stackdriver, filippo.io/edwards25519, github.com/GoogleCloudPlatform/opentelemetry-operations-go/exporter/metric, github.com/GoogleCloudPlatform/opentelemetry-operations-go/internal/resourcemapping, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/census-instrumentation/opencensus-proto, github.com/cespare/xxhash/v2, github.com/coreos/go-systemd/v22, github.com/cpuguy83/go-md2man/v2, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-sql-driver/mysql, github.com/go-viper/mapstructure/v2, github.com/golang-sql/civil, github.com/golang-sql/sqlexp, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/go-cmp, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/hanwen/go-fuse/v2, github.com/inconshreveable/mousetrap, github.com/jackc/pgpassfile, github.com/jackc/pgservicefile, github.com/jackc/pgx/v5, github.com/jackc/puddle/v2, github.com/microsoft/go-mssqldb, github.com/munnerz/goautoneg, github.com/pandatix/go-abnf, github.com/pelletier/go-toml/v2, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/prometheus/statsd_exporter, github.com/russross/blackfriday/v2, github.com/sagikazarmark/locafero, github.com/shopspring/decimal, github.com/spf13/afero, github.com/spf13/cast, github.com/spf13/cobra, github.com/spf13/pflag, github.com/spf13/viper, github.com/subosito/gotenv, go.opencensus.io, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/sdk/metric, go.opentelemetry.io/otel/trace, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/api, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/natefinch/lumberjack.v2
- Build/package tools: Docker build configuration, Bundler manifest, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, cmd/config_test.go, cmd/errors.go, cmd/gendocs/gen_cloud-sql-proxy_docs.go

## Setup and usage

- Installation: Check for the latest version on the [releases page][releases] and use the
- Installation: following instructions for your OS and CPU architecture.
- Installation: > Starting with version v2.17.1, Windows binaries provided on the
- Installation: > [releases page][releases] are signed with Google LLC certificates.
- Usage: The following examples all reference an INSTANCE_CONNECTION_NAME, which takes
- Usage: the form: myproject:myregion:myinstance.
- Usage: To find your Cloud SQL instance's INSTANCE_CONNECTION_NAME, visit the detail
- Usage: page of your Cloud SQL instance in the console, or use gcloud with:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-sql-proxy/blob/main/README.md
- README SHA: b44db5b9c5bd22bc77ede14a74d8188819eae31e
- Manifests: Dockerfile, go.mod, examples/multi-container/ruby/Dockerfile, examples/multi-container/ruby/Gemfile
- Sampled source files: main.go, cmd/config_test.go, cmd/errors.go, cmd/gendocs/gen_cloud-sql-proxy_docs.go
- Git tree state: captured
- Evidence fingerprint: 5c0973839069031355ac148e94eb9ccafb72e12eb13f73ea5dfb90da9db58657

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
