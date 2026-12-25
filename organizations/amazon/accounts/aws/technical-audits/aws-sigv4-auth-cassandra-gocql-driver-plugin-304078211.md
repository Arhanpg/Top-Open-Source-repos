# aws/aws-sigv4-auth-cassandra-gocql-driver-plugin

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-sigv4-auth-cassandra-gocql-driver-plugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:28:05+00:00

## Project purpose

The current version is 1.0.0. Please see the changelog for details on version history.

## Why this project is used

A SigV4 authentication plugin for the open-source Gocql Driver for Apache Cassandra. Allows use of IAM users and roles

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go, github.com/gocql/gocql, github.com/stretchr/testify
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: sigv4/internal/crypt.go, sigv4/internal/crypt_test.go, sigv4/sigv4.go, sigv4/sigv4_test.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-sigv4-auth-cassandra-gocql-driver-plugin/blob/main/README.md
- README SHA: 131e6b441c4fb30ea316e66beaee17552f452904
- Manifests: go.mod
- Sampled source files: sigv4/internal/crypt.go, sigv4/internal/crypt_test.go, sigv4/sigv4.go, sigv4/sigv4_test.go
- Git tree state: captured
- Evidence fingerprint: 8f3b697b0a7b2c60a31688c94ad7d3b45ed1b85a19c2263fbd4db33a41c037ea

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
