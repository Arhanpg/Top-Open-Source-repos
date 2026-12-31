# Azure/aad-auth-proxy

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/aad-auth-proxy
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T10:03:13+00:00

## Project purpose

Azure Active Directory authentication proxy is an http proxy that is design to add authentication information required to talk to Microsoft Azure services. The proxy adds Authorization header to http requests based on its configuration. It can be used to add authentication information to the requests made by scripts, tools, applications not designed to work directly with Azure Active Directory.

## Why this project is used

Azure Active Directory authentication proxy is an http proxy that is design to add authentication information required to talk to Microsoft Azure services.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Bicep, Go Template, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Azure/azure-sdk-for-go/sdk/azcore, github.com/Azure/azure-sdk-for-go/sdk/azidentity, github.com/Azure/azure-sdk-for-go/sdk/internal, github.com/AzureAD/microsoft-authentication-library-for-go, github.com/cenkalti/backoff/v5, github.com/cespare/xxhash/v2, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/golang-jwt/jwt/v5, github.com/google/uuid, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/kylelemons/godebug, github.com/pkg/browser, github.com/sirupsen/logrus, github.com/t-tomalak/logrus-easy-formatter, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetricgrpc, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/sdk/metric, go.opentelemetry.io/otel/trace, go.opentelemetry.io/proto/otlp, golang.org/x/crypto, golang.org/x/net, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, software.sslmate.com/src/go-pkcs12
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.go, src/certificate/certificate_manager.go, src/constants/constants.go, src/contracts/encoder_decoder_contract.go

## Setup and usage

- Getting Started: This can be deployed in custom templates using release image as a side car or a service. This can be deployed using helm chart as well, which will be deployed as a service. Detailed instructions on how to deploy can be found here.

## Limitations and caveats

- Limitations: Only helm v3 is supported.

## Evidence and provenance

- README: https://github.com/Azure/aad-auth-proxy/blob/main/README.md
- README SHA: a53ad17f679d98c099dfa716779056d71342b06c
- Manifests: src/Dockerfile, src/go.mod
- Sampled source files: src/main.go, src/certificate/certificate_manager.go, src/constants/constants.go, src/contracts/encoder_decoder_contract.go
- Git tree state: captured
- Evidence fingerprint: 6880086d3e261bae0b3144ac275a1e48ed98e21f8d9dd772c10e1c0330ef1f7c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
