# aws/amazon-s3-encryption-client-go

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-s3-encryption-client-go
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:12:22+00:00

## Project purpose

This library provides an S3 client that supports client-side encryption. amazon-s3-encryption-client-go is the v4 of the Amazon S3 Encryption Client for the Go programming language.

## Why this project is used

The Amazon S3 Encryption Client is a client-side encryption library that enables you to encrypt an object locally to ensure its security before passing it to Amazon Simple Storage Service (Amazon S3).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/node, aws-cdk, aws-cdk-lib, constructs, github.com/aws/amazon-s3-encryption-client-go/v3, github.com/aws/amazon-s3-encryption-client-go/v4, github.com/aws/aws-sdk-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/kms, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/jmespath/go-jmespath, golang.org/x/crypto, source-map-support, ts-node, typescript
- Build/package tools: Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cdk/lib/cdk-stack.ts, v3/algorithms/algorithm_suite.go, v3/client/decrypt_middleware.go, v3/client/decrypt_middleware_matdesc_test.go

## Setup and usage

- Getting started: To get started working with the S3 Encryption Client set up your project for Go modules, and retrieve the client's dependencies with go get.
- Getting started: This example shows how you can use the v4 encryption client to make a PutItem request using a KmsKeyring.

## Limitations and caveats

- Go version support policy: The v4 Encryption Client follows the upstream release policy
- Go version support policy: with an additional six months of support for the most recently deprecated
- Go version support policy: **AWS reserves the right to drop support for unsupported Go versions earlier to
- Go version support policy: address critical security issues.**
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/amazon-s3-encryption-client-go/blob/main/README.md
- README SHA: 7297935c7ae49338e38f3940e912e95c55cba5fe
- Manifests: cdk/package.json, v3/go.mod, v4/go.mod, v3/testvectors/go.mod, v4/testvectors/go.mod, examples/migration/v3-to-v4/go.mod
- Sampled source files: cdk/lib/cdk-stack.ts, v3/algorithms/algorithm_suite.go, v3/client/decrypt_middleware.go, v3/client/decrypt_middleware_matdesc_test.go
- Git tree state: captured
- Evidence fingerprint: fc94de86d18d009bd1feedc585c9c8a5b76e7ca530ffc25877a6b86d6abec290

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
