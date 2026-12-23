# GoogleCloudPlatform/cloud-foundation-toolkit

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-foundation-toolkit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:01:15+00:00

## Project purpose

The Cloud Foundation toolkit (henceforth, CFT) includes the following parts:

## Why this project is used

The Cloud Foundation toolkit provides GCP best practices as code.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, HCL, Shell, Python, Open Policy Agent, Makefile, Dockerfile, Go Template, Ruby
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, cloud.google.com/go, cloud.google.com/go/accesscontextmanager, cloud.google.com/go/asset, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/longrunning, cloud.google.com/go/monitoring, cloud.google.com/go/orgpolicy, cloud.google.com/go/osconfig, cloud.google.com/go/storage, dario.cat/mergo, filippo.io/edwards25519, github.com/GoogleCloudPlatform/cloud-foundation-toolkit/infra/blueprint-test, github.com/GoogleCloudPlatform/config-validator, github.com/GoogleCloudPlatform/opentelemetry-operations-go/detectors/gcp, github.com/GoogleCloudPlatform/opentelemetry-operations-go/exporter/metric, github.com/GoogleCloudPlatform/opentelemetry-operations-go/internal/resourcemapping, github.com/GoogleContainerTools/kpt-functions-sdk/go/api, github.com/Microsoft/go-winio, github.com/ProtonMail/go-crypto, github.com/agext/levenshtein, github.com/agnivade/levenshtein, github.com/alexflint/go-filemutex, github.com/antlr/antlr4/runtime/Go/antlr, github.com/apparentlymart/go-textseg/v15, github.com/apparentlymart/go-textseg/v17, github.com/asaskevich/govalidator, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/feature/s3/transfermanager, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/acm, github.com/aws/aws-sdk-go-v2/service/autoscaling, github.com/aws/aws-sdk-go-v2/service/cloudwatchlogs, github.com/aws/aws-sdk-go-v2/service/dynamodb, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/ecr, github.com/aws/aws-sdk-go-v2/service/ecrpublic, github.com/aws/aws-sdk-go-v2/service/ecs, github.com/aws/aws-sdk-go-v2/service/iam, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/endpoint-discovery, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/kms, github.com/aws/aws-sdk-go-v2/service/lambda, github.com/aws/aws-sdk-go-v2/service/rds, github.com/aws/aws-sdk-go-v2/service/route53, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/secretsmanager, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sns, github.com/aws/aws-sdk-go-v2/service/sqs, github.com/aws/aws-sdk-go-v2/service/ssm, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/bahlo/generic-list-go, github.com/beorn7/perks, github.com/bgentry/go-netrc, github.com/blang/semver/v4, github.com/boombuler/barcode, github.com/briandowns/spinner, github.com/buger/jsonparser, github.com/cenkalti/backoff/v5, github.com/cespare/xxhash/v2, github.com/chzyer/readline, github.com/cloudflare/circl, github.com/cncf/xds/go, github.com/cpuguy83/go-md2man/v2, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/decred/dcrd/dcrec/secp256k1/v4, github.com/emicklei/go-restful/v3, github.com/emirpasic/gods, github.com/envoyproxy/go-control-plane/envoy, github.com/envoyproxy/protoc-gen-validate, github.com/evanphx/json-patch/v5, github.com/fatih/color, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/gammazero/deque, github.com/gammazero/workerpool, github.com/go-errors/errors, github.com/go-git/gcfg, github.com/go-git/go-billy/v5, github.com/go-git/go-git/v5, github.com/go-ini/ini, github.com/go-jose/go-jose/v4, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-openapi/analysis, github.com/go-openapi/errors, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/loads, github.com/go-openapi/spec, github.com/go-openapi/strfmt, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cli/bpbuild/main.go, cli/bpcatalog/main.go, cli/bpmetadata/main.go, cli/bpmetadata/schema/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-foundation-toolkit/blob/main/README.md
- README SHA: 1480791cecbf63475d4638826f685117837e099a
- Manifests: cli/go.mod, cli/Makefile, tflint-ruleset-blueprint/go.mod, tflint-ruleset-blueprint/Makefile, infra/blueprint-test/go.mod, infra/blueprint-test/Makefile
- Sampled source files: cli/bpbuild/main.go, cli/bpcatalog/main.go, cli/bpmetadata/main.go, cli/bpmetadata/schema/main.go
- Git tree state: captured
- Evidence fingerprint: f91d8c099b004699e8c4733ef00a6b39f864dee658a9e1ff8f7ded9647d6b510

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
