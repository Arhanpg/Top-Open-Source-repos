# GoogleCloudPlatform/confidential-space

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/confidential-space
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:22:48+00:00

## Project purpose

This directory contains the scripts for managing resources required for Confidential Space codelabs. There will be multiple codelabs under codelabs directory and each of these codelabs will have some scripts under scripts directory and sample workload code of that codelab under src folder.

## Why this project is used

This directory contains the scripts for managing resources required for Confidential Space codelabs. There will be multiple codelabs under codelabs directory and each of these codelabs will have some scripts under scripts directory and sample workload code of that codelab under src folder.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Python, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, github.com/GoogleCloudPlatform/functions-framework-go, github.com/cespare/xxhash/v2, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/golang-jwt/jwt/v5, github.com/golang/glog, github.com/google/go-cmp, github.com/google/go-configfs-tsm, github.com/google/go-eventlog, github.com/google/go-sev-guest, github.com/google/go-tdx-guest, github.com/google/go-tpm, github.com/google/go-tpm-tools, github.com/google/logger, github.com/google/platform-attestation/titan, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/tink-crypto/tink-go/v2, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, go.uber.org/multierr, golang.org/x/crypto, golang.org/x/exp, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/text, google.golang.org/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: codelabs/digital_asset_transaction_codelab/src/index.js, codelabs/digital_asset_transaction_codelab/src/credential-config.js, codelabs/digital_asset_transaction_codelab/src/kms-decrypt.js, codelabs/digital_asset_transaction_codelab/src/mpc.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/confidential-space/blob/main/README.md
- README SHA: 2b8b0d3f0c4b8e19f25dbc52ac86a63cee014c1f
- Manifests: deprecationchecker/go.mod, server/go.mod, codelabs/mig_cs_codelab/Dockerfile, ovmf_extraction_tool/simulate_mrtd/go.mod, codelabs/bank_data_analysis_codelab/src/Dockerfile, codelabs/digital_asset_transaction_codelab/src/Dockerfile
- Sampled source files: codelabs/digital_asset_transaction_codelab/src/index.js, codelabs/digital_asset_transaction_codelab/src/credential-config.js, codelabs/digital_asset_transaction_codelab/src/kms-decrypt.js, codelabs/digital_asset_transaction_codelab/src/mpc.js
- Git tree state: captured
- Evidence fingerprint: 72a7a8e8091043df269bc5ef19d1f59eee513e8051b969888b8c6c357d1543c1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
