# awslabs/aws-sigv4-proxy

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-sigv4-proxy
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T23:54:20+00:00

## Project purpose

The AWS SigV4 Proxy will sign incoming HTTP requests and forward them to the host specified in the Host header.

## Why this project is used

This project signs and proxies HTTP requests with Sigv4

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/alecthomas/template, github.com/alecthomas/units, github.com/aws/aws-sdk-go, github.com/jmespath/go-jmespath, github.com/sirupsen/logrus, github.com/stretchr/testify, go.yaml.in/yaml/v3, golang.org/x/sys, gopkg.in/alecthomas/kingpin.v2
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/aws-sigv4-proxy/main.go, .github/scripts/integ-tests.sh, handler/aws.go, handler/aws_test.go

## Setup and usage

- Getting Started: Build and run the Proxy
- Getting Started: The proxy uses the default AWS SDK for Go credential search path:
- Getting Started: * Environment variables.
- Getting Started: * Shared credentials file.
- Getting Started: * IAM role for Amazon EC2 or ECS task role
- Getting Started: More information can be found in the developer guide
- Getting Started: docker build -t aws-sigv4-proxy .

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-sigv4-proxy/blob/master/README.md
- README SHA: d8ac316dc6a7b6eff1de23407a32ac34020d5197
- Manifests: Dockerfile, go.mod, vendor/github.com/jmespath/go-jmespath/Makefile
- Sampled source files: cmd/aws-sigv4-proxy/main.go, .github/scripts/integ-tests.sh, handler/aws.go, handler/aws_test.go
- Git tree state: captured
- Evidence fingerprint: f88b7b2be881df8aeac376b93a5d4ea3caba0f055a8983d574195c2cdaec666b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
