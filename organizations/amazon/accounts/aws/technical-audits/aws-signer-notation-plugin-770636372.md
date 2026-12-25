# aws/aws-signer-notation-plugin

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-signer-notation-plugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:26:37+00:00

## Project purpose

Notation is an open source tool developed by the Notary Project, which supports signing and verifying container images and other artifacts. The AWS Signer Notation plugin, allows users of Notation (notation CLI and notation-go) to sign and verify artifacts (such as container images) using AWS Signer. AWS Signer is a fully managed code-signing service to ensure the trust and integrity of your code. AWS Signer manages the code-signing certificates, secures private keys, and manages key rotation without requiring users to take any action.

## Why this project is used

AWS Signer Plugin for Notation

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Azure/go-ntlmssp, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/ecr, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/signer, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/aws-signer-notation-plugin, github.com/aws/smithy-go, github.com/davecgh/go-spew, github.com/fxamacker/cbor/v2, github.com/go-asn1-ber/asn1-ber, github.com/go-ldap/ldap/v3, github.com/golang-jwt/jwt/v4, github.com/golang/mock, github.com/google/uuid, github.com/notaryproject/notation-core-go, github.com/notaryproject/notation-go, github.com/notaryproject/notation-plugin-framework-go, github.com/notaryproject/tspclient-go, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/pmezard/go-difflib, github.com/stretchr/testify, github.com/veraison/go-cose, github.com/x448/float16, golang.org/x/crypto, golang.org/x/mod, golang.org/x/sync, gopkg.in/yaml.v3, oras.land/oras-go/v2
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, internal/client/client.go, internal/client/client_test.go, internal/client/interface.go

## Setup and usage

- Getting Started: To use AWS Signer Notation plugin:
- Getting Started: * Notation CLI - Please refer AWS Signer documentation for guidance on signing and verifying OCI artifacts.
- Getting Started: * notation-go library - You can use this plugin as library with notation-go, eliminating the need for invoking plugin executable. Please refer the provided examples on how to use plugin as library with notation-go.

## Limitations and caveats

- Security disclosures: To report a potential security issue, please do not create a new Issue in the repository. Instead, please report using the instructions here or email AWS security directly.

## Evidence and provenance

- README: https://github.com/aws/aws-signer-notation-plugin/blob/main/README.md
- README SHA: c25be50af9e29cc09e2eca3fc300184ef5096d71
- Manifests: go.mod, Makefile, examples/go.mod
- Sampled source files: cmd/main.go, internal/client/client.go, internal/client/client_test.go, internal/client/interface.go
- Git tree state: captured
- Evidence fingerprint: 839a250a8b6aff0b6b9417cf2b8621277615fba5f750e0661077f0befc47725f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
