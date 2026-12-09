# aws/aws-advanced-go-wrapper

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-advanced-go-wrapper
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:13:45+00:00

## Project purpose

The wrapper is complementary to existing Go drivers and aims to extend the functionality of those drivers to enable applications to take full advantage of the features of clustered databases such as Amazon Aurora. In other words, the AWS Advanced Go Wrapper does not connect directly to any database, but enables support of AWS and Aurora functionalities on top of an underlying Go driver of the user's choice. The AWS Advanced Go Wrapper has been validated to support the pgx - PostgreSQL Driver and Toolkit, the Go-MySQL-Driver and the Bun pgdriver.

## Why this project is used

The AWS Advanced Go Wrapper is complementary to existing Go drivers and aims to extend the functionality of the driver to enable applications to take full advantage of the features of clustered databases such as Amazon Aurora.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Java, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: filippo.io/edwards25519, github.com/PuerkitoBio/goquery, github.com/Shopify/toxiproxy, github.com/andybalholm/brotli, github.com/andybalholm/cascadia, github.com/aws/aws-advanced-go-wrapper/auth-helpers, github.com/aws/aws-advanced-go-wrapper/aws-secrets-manager, github.com/aws/aws-advanced-go-wrapper/awssql/v2, github.com/aws/aws-advanced-go-wrapper/bun-pg-driver, github.com/aws/aws-advanced-go-wrapper/custom-endpoint, github.com/aws/aws-advanced-go-wrapper/federated-auth, github.com/aws/aws-advanced-go-wrapper/iam, github.com/aws/aws-advanced-go-wrapper/mysql-driver, github.com/aws/aws-advanced-go-wrapper/okta, github.com/aws/aws-advanced-go-wrapper/otlp, github.com/aws/aws-advanced-go-wrapper/pgx-driver, github.com/aws/aws-advanced-go-wrapper/xray, github.com/aws/aws-sdk-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/feature/rds/auth, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/rds, github.com/aws/aws-sdk-go-v2/service/secretsmanager, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/aws-xray-sdk-go, github.com/aws/smithy-go, github.com/cenkalti/backoff/v5, github.com/cespare/xxhash/v2, github.com/clipperhouse/displaywidth, github.com/clipperhouse/uax29/v2, github.com/fatih/color, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-sql-driver/mysql, github.com/golang/mock, github.com/google/uuid, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/jackc/pgpassfile, github.com/jackc/pgservicefile, github.com/jackc/pgx/v5, github.com/jackc/puddle/v2, github.com/jinzhu/inflection, github.com/jmespath/go-jmespath, github.com/klauspost/compress, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/nicksnyder/go-i18n/v2, github.com/olekukonko/cat, github.com/olekukonko/errors, github.com/olekukonko/ll, github.com/olekukonko/tablewriter, github.com/pkg/errors, github.com/puzpuzpuz/xsync/v3, github.com/richardlehane/mscfb, github.com/richardlehane/msoleps, github.com/stretchr/testify, github.com/tiendc/go-deepcopy, github.com/tmthrgd/go-hex, github.com/uptrace/bun, github.com/uptrace/bun/driver/pgdriver, github.com/valyala/bytebufferpool, github.com/valyala/fasthttp, github.com/vmihailenco/msgpack/v5, github.com/vmihailenco/tagparser/v2, github.com/xuri/efp, github.com/xuri/excelize/v2, github.com/xuri/nfp, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/propagators/aws, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetricgrpc, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/sdk/metric, go.opentelemetry.io/otel/trace, go.opentelemetry.io/proto/otlp, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, mellium.im/sasl
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .test/test_framework/container/test_utils/aurora_test_utility.go, .test/test_framework/container/test_utils/driver_helper.go, .test/test_framework/container/test_utils/fixed_value_types.go, .test/test_framework/container/test_utils/perf_stat.go

## Setup and usage

- Getting Started: For more information on how to download the AWS Advanced Go Wrapper, minimum requirements to use it,
- Getting Started: and how to integrate it within your project and with your Go driver of choice, please visit the
- Getting Started: Getting Started page.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-advanced-go-wrapper/blob/main/README.md
- README SHA: 1a374b6059d08eb500a00bbfbb286a3fd0f68894
- Manifests: .test/go.mod, auth-helpers/go.mod, aws-secrets-manager/go.mod, awssql/go.mod, bun-pg-driver/go.mod, custom-endpoint/go.mod
- Sampled source files: .test/test_framework/container/test_utils/aurora_test_utility.go, .test/test_framework/container/test_utils/driver_helper.go, .test/test_framework/container/test_utils/fixed_value_types.go, .test/test_framework/container/test_utils/perf_stat.go
- Git tree state: captured
- Evidence fingerprint: 0ccf3959dfbcc5a97e09efb9f3b1c435a0802933257a4fe11e8a5646907509cb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
