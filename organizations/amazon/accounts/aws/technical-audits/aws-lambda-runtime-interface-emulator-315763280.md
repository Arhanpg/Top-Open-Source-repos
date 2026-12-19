# aws/aws-lambda-runtime-interface-emulator

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-lambda-runtime-interface-emulator
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:55:25+00:00

## Project purpose

The Lambda Runtime Interface Emulator is a proxy for Lambda’s Runtime and Extensions APIs, which allows customers to locally test their Lambda function packaged as a container image. It is a lightweight web-server that converts HTTP requests to JSON events and maintains functional parity with the Lambda Runtime API in the cloud. It allows you to locally test your functions using familiar tools such as cURL and the Docker CLI (when testing functions packaged as container images). It also simplifies running your application on additional computes. You can include the Lambda Runtime Interface Emulator in your container image to have it accept HTTP requests instead of the JSON events required for deployment to Lambda. This component does not emulate Lambda’s orchestrator, or security and authentication configurations. You can get started by downloading and installing it on your local machine

## Why this project is used

The Lambda Runtime Interface Emulator is a proxy for Lambda’s Runtime and Extensions APIs, which allows customers to locally test their Lambda function packaged as a container image. It is a lightweight web-server that converts HTTP requests to JSON events and maintains functional parity with the Lambda Runtime API in the cloud. It allows you to locally test your functions using familiar tools such as cURL and the Docker CLI (when testing functions packaged as container images). It also simplifies running your application on additional computes. You can include the Lambda Runtime Interface Emulator in your container image to have it accept HTTP requests instead of the JSON events required for deployment to Lambda. This component does not emulate Lambda’s orchestrator, or security and authentication configurations. You can get started by downloading and installing it on your local machine

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Python, Makefile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-lambda-go, github.com/davecgh/go-spew, github.com/go-chi/chi, github.com/go-chi/chi/v5, github.com/google/uuid, github.com/jessevdk/go-flags, github.com/orcaman/concurrent-map, github.com/pmezard/go-difflib, github.com/santhosh-tekuri/jsonschema/v5, github.com/sirupsen/logrus, github.com/stretchr/objx, github.com/stretchr/testify, golang.org/x/sync, golang.org/x/sys, gopkg.in/yaml.v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/aws-lambda-rie/main.go, internal/lambda-managed-instances/core/agent_state_names.go, internal/lambda-managed-instances/core/agentsmap.go, internal/lambda-managed-instances/core/agentsmap_test.go

## Setup and usage

- Getting started: There are a few ways you use the Runtime Interface Emulator (RIE) to locally test your function depending on the base image used.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/aws-lambda-runtime-interface-emulator/blob/develop/README.md
- README SHA: f39e227b1f46001b13432b8ac3e2842a0a05fcf4
- Manifests: go.mod, Makefile
- Sampled source files: cmd/aws-lambda-rie/main.go, internal/lambda-managed-instances/core/agent_state_names.go, internal/lambda-managed-instances/core/agentsmap.go, internal/lambda-managed-instances/core/agentsmap_test.go
- Git tree state: captured
- Evidence fingerprint: e255028eeffcdbba195291444732b864a7f3e25c5abe163ebd3f7654ff9eb5e1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
