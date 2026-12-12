# awslabs/amazon-qldb-driver-go

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-qldb-driver-go
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:21:54+00:00

## Project purpose

This is the Go driver for Amazon Quantum Ledger Database (QLDB), which allows Golang developers to write software that makes use of Amazon QLDB.

## Why this project is used

Golang driver for Amazon Quantum Ledger Database (QLDB), which allows Golang developers to write software that makes use of Amazon QLDB.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/amzn/ion-go, github.com/amzn/ion-hash-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/service/qldb, github.com/aws/aws-sdk-go-v2/service/qldbsession, github.com/aws/smithy-go, github.com/kr/text, github.com/stretchr/testify, golang.org/x/sync, gopkg.in/check.v1
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: qldbdriver/communicator.go, qldbdriver/communicator_test.go, qldbdriver/errors.go, qldbdriver/integration_base_test.go

## Setup and usage

- Getting Started: Please see the Quickstart guide for the Amazon QLDB Driver for Go.
- Getting Started: First, ensure your project is using Go modules to install dependencies in your project.
- Getting Started: In your project directory, install the driver using go get:
- Getting Started: go get github.com/awslabs/amazon-qldb-driver-go/v3/qldbdriver
- Getting Started: For more instructions on working with the golang driver, please refer to the instructions below.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-qldb-driver-go/blob/master/README.md
- README SHA: 0dc94d8869078f3acfd48b408a91a4df728da62d
- Manifests: go.mod
- Sampled source files: qldbdriver/communicator.go, qldbdriver/communicator_test.go, qldbdriver/errors.go, qldbdriver/integration_base_test.go
- Git tree state: captured
- Evidence fingerprint: 802de263d9e54e8b06dfcb775e66fdc39f7d8d92333e59b80923f4563b16ea95

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
