# aws/aws-encryption-sdk

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-encryption-sdk
- Default branch: mainline
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:50:40+00:00

## Project purpose

The AWS Encryption SDK enables secure client-side encryption. It uses cryptography best practices to protect your data and protect the encryption keys that protect your data. Each data object is protected with a unique data encryption key, and the data encryption key is protected with a key encryption key called a wrapping key. The encryption method returns a single, portable encrypted message that contains the encrypted data and the encrypted data key, so you don't need to keep track of the data encryption keys for your data. You can use KMS keys in AWS Key Management Service (AWS KMS) as wrapping keys. The AWS Encryption SDK also provides APIs to define and use encryption keys from other key providers.

## Why this project is used

AWS Encryption SDK

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Go, Dafny, C#, Java, Python, C, Makefile, JavaScript, Shell, Smithy, CMake, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-cryptographic-material-providers-library/releases/go/dynamodb, github.com/aws/aws-cryptographic-material-providers-library/releases/go/kms, github.com/aws/aws-cryptographic-material-providers-library/releases/go/mpl, github.com/aws/aws-cryptographic-material-providers-library/releases/go/primitives, github.com/aws/aws-cryptographic-material-providers-library/releases/go/smithy-dafny-standard-library, github.com/aws/aws-encryption-sdk/releases/go/encryption-sdk, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/dynamodb, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/endpoint-discovery, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/kms, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/dafny-lang/DafnyRuntimeGo/v4, github.com/google/uuid
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: AwsEncryptionSDK/runtimes/rust/src/lib.rs, esdk-performance-testing/benchmarks/c/src/main.c, esdk-performance-testing/benchmarks/rust/src/main.rs, esdk-test-servers/rust/src/lib.rs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-encryption-sdk/blob/mainline/README.md
- README SHA: 180243fa50f92a3225dd14a6ec465036612aa461
- Manifests: Makefile, AwsEncryptionSDK/Makefile, TestVectors/Makefile, esdk-test-servers/go/go.mod, esdk-test-servers/go/Makefile, esdk-test-servers/net/Makefile
- Sampled source files: AwsEncryptionSDK/runtimes/rust/src/lib.rs, esdk-performance-testing/benchmarks/c/src/main.c, esdk-performance-testing/benchmarks/rust/src/main.rs, esdk-test-servers/rust/src/lib.rs
- Git tree state: captured
- Evidence fingerprint: b33f46003b6bd5d8ee791a0ad95accf5a4cc22c013d8bf8a8104910776fb1f00

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
