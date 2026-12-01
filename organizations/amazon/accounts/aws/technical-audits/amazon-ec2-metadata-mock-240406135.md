# aws/amazon-ec2-metadata-mock

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-ec2-metadata-mock
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T08:48:54+00:00

## Project purpose

**Amazon EC2 Metadata Mock (AEMM)** is a tool to simulate Amazon EC2 instance metadata service for local testing.

## Why this project is used

A tool to simulate Amazon EC2 instance metadata

## Core features

- Simulate Spot Instance Interruption (ITN) & EC2 Rebalance Recommendation events for Spot instances: Simulate Spot Instance Interruption (ITN) & EC2 Rebalance Recommendation events for Spot instances
  - Evidence: README.md#Major Features
- Delay mock response from the mock serve start time: Delay mock response from the mock serve start time
  - Evidence: README.md#Major Features
- Configure metadata in mock responses via CLI flags, config file, env variables: Configure metadata in mock responses via CLI flags, config file, env variables
  - Evidence: README.md#Major Features
- IMDSv1 and v2 support (configurable for IMDSv2 support only): IMDSv1 and v2 support (configurable for IMDSv2 support only)
  - Evidence: README.md#Major Features
- Save processed configuration to a local file: Save processed configuration to a local file
  - Evidence: README.md#Major Features

## Technology stack

- Languages: Go, Shell, Makefile, Mustache, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/fsnotify/fsnotify, github.com/gorilla/mux, github.com/hashicorp/hcl, github.com/inconshreveable/mousetrap, github.com/magiconair/properties, github.com/mitchellh/mapstructure, github.com/pelletier/go-toml/v2, github.com/sagikazarmark/locafero, github.com/sagikazarmark/slog-shim, github.com/sourcegraph/conc, github.com/spf13/afero, github.com/spf13/cast, github.com/spf13/cobra, github.com/spf13/pflag, github.com/spf13/viper, github.com/subosito/gotenv, go.uber.org/multierr, golang.org/x/exp, golang.org/x/sys, golang.org/x/text, gopkg.in/ini.v1, gopkg.in/yaml.v3
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/ec2-metadata-mock/main.go, pkg/cmd/asglifecycle/asglifecycle.go, pkg/cmd/asglifecycle/asglifecycle_test.go, pkg/cmd/cmdutil/cmdutil.go

## Setup and usage

- Getting Started: AEMM is simple to get up and running.
- Usage: AEMM is primarily used as a developer tool to help test behavior related to Metadata Service. Popular use cases include: emulating spot instance interrupts after a designated delay, mocking scheduled maintenance events, IMDSv2 migrations,
- Usage: and requesting static metadata. This section outlines the common use cases of AEMM; advanced usage and behavior are documented here.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-ec2-metadata-mock/blob/main/README.md
- README SHA: d3792b78c866f61c359c7b5fbc61df7b889d6c49
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: cmd/ec2-metadata-mock/main.go, pkg/cmd/asglifecycle/asglifecycle.go, pkg/cmd/asglifecycle/asglifecycle_test.go, pkg/cmd/cmdutil/cmdutil.go
- Git tree state: captured
- Evidence fingerprint: 882677994006c504191350ca65f5ee3191b3db7ca31c528d4ab641361b793bb1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
