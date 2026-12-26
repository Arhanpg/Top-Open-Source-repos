# aws/device-connect-devicefarm

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/device-connect-devicefarm
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:09:24+00:00

## Project purpose

text .-----. .----------. .--( )--. .-----. / :::::::::: \ | ___ | '--------------' '-----'

## Why this project is used

Device Connect makes AWS Device Farm devices available locally as though they were plugged in over USB.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, PowerShell, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/devicefarm, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/davecgh/go-spew, github.com/inconshreveable/mousetrap, github.com/pmezard/go-difflib, github.com/santhosh-tekuri/jsonschema/v6, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/testify, golang.org/x/net, golang.org/x/sys, golang.org/x/term, golang.org/x/text, gopkg.in/yaml.v3
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/devicefarm-connect/main.go, install/install.sh, internal/adbwire/doc.go, internal/adbwire/forward.go

## Setup and usage

- Quick start: You need the following:
- Quick start: - adb from Android SDK Platform-Tools 29.0.0 or later. adb version must print version 1.0.41.
- Quick start: Alternatively, you can use Device Connect fully from within Android Studio using any modern version of
- Quick start: - AWS credentials that allow devicefarm:GetRemoteAccessSession on the session. Device Connect finds your
- Quick start: credentials the same way that the AWS Command Line Interface (AWS CLI) does. In most cases, if aws
- Quick start: commands work in your terminal, Device Connect works there too. For all of the ways to provide
- Quick start: AWS SDKs and Tools standardized credential providers.
- Quick start: - The AWS CLI or the Device Farm console, to create and stop the session.

## Limitations and caveats

- Security notes: Like a normal adb server, the bridge does not authenticate adb clients. Any program that any user runs on your
- Security notes: computer can use the attached device if the program reaches the bridge's port. Only your user can attach or
- Security notes: detach a device or stop the bridge. By default, the bridge listens on 127.0.0.1, a loopback address. Forward
- Security notes: rules always listen on 127.0.0.1. For more information, see
- Security notes: Infrastructure security for Device Connect.
- Security notes: The bridge needs one AWS permission, devicefarm:GetRemoteAccessSession, and stores no credentials. The
- Security notes: program sends no telemetry. Its outbound traffic is the Device Farm API call, the traffic of your credential
- Security notes: source, and WebSocket connections to the session endpoint over TLS. The API call respects any local

## Evidence and provenance

- README: https://github.com/aws/device-connect-devicefarm/blob/main/README.md
- README SHA: 7bc14e943ba90015b7a227ac16de0d107a7b243d
- Manifests: Dockerfile, go.mod
- Sampled source files: cmd/devicefarm-connect/main.go, install/install.sh, internal/adbwire/doc.go, internal/adbwire/forward.go
- Git tree state: captured
- Evidence fingerprint: 667828e1f6025a15b6b1d7b34d193c6f39b799837f58dde1c2bc1c8e47ad6926

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
